---
title: MongoDB
description: Step by step guide for using MongoDB in PHP Framework through the official mongodb/mongodb library, with migrations and rollback.
context: mongodb
---

# MongoDB

- [Introduction](#introduction)
- [Step 1: Install the Extension and the Library](#step-1)
- [Step 2: Configure the Connection](#step-2)
- [Step 3: Register the Client and the Database](#step-3)
- [Step 4: Query a Collection](#step-4)
- [Step 5: Add the Migration Commands](#step-5)
- [Step 6: Write Migrations](#step-6)
- [Step 7: Register the Commands](#step-7)
- [Step 8: When MongoDB Is Your Only Database](#step-8)
- [Step 9: Deploy](#step-9)

<a name="introduction"></a>
## Introduction

MongoDB is not a driver of the [query builder](/queries) or of the [Obvious ORM](/obvious): it has no SQL, no joins, no schema and no relations. Instead of emulating them, PHP Framework uses MongoDB through the official [mongodb/mongodb](https://www.mongodb.com/docs/php-library/current/) library, explicitly:

<div class="content-list" markdown="1">

- two container singletons: the `MongoDB\Client` and the `MongoDB\Database`
- your own classes that query collections and return arrays
- migrations that manage the only thing MongoDB has instead of a schema: indexes

</div>

Nothing is loaded unless a class asks for the database. The guide below adds about 250 lines to your application, all of them yours to read and change.

<a name="step-1"></a>
## Step 1: Install the Extension and the Library

Install the `mongodb` PHP extension. For example, in a Docker image:

```dockerfile
RUN apk add --no-cache autoconf g++ make pkgconf openssl-dev \
    && pecl install mongodb-2.5.10 \
    && docker-php-ext-enable mongodb
```

Then require the library and declare the extension in `composer.json`:

```shell
composer require mongodb/mongodb:^2.5
```

```json
"require": {
    "ext-mongodb": "^2.5",
    "mongodb/mongodb": "^2.5"
}
```

> [!NOTE]
> `mongodb/mongodb` 2.x requires PHP 8.1+ and `ext-mongodb` 2.5+. Keep the extension and the library on the same major version.

<a name="step-2"></a>
## Step 2: Configure the Connection

Add a `mongodb` connection to `config/database.php`. If your application has no `config/database.php` yet, copy the default one from `vendor/macropay-solutions/php-kernel/config/database.php` first:

```php
'connections' => [
    // ...

    'mongodb' => [
        'dsn' => env('MONGODB_DSN'), // optional: a full mongodb:// connection string wins over host/port
        'host' => env('MONGODB_HOST', '127.0.0.1'),
        'port' => env('MONGODB_PORT', 27017),
        'database' => env('MONGODB_DATABASE', 'app'),
        'username' => env('MONGODB_USERNAME'),
        'password' => env('MONGODB_PASSWORD'),
        'options' => [
            // the authentication database, put in the path of the connection string
            'database' => env('MONGODB_AUTHENTICATION_DATABASE', 'admin'),
            // any other driver URI option: https://www.php.net/manual/en/mongodb-driver-manager.construct.php
        ],
    ],
],
```

`host` may also be an array of hosts for a replica set.

<a name="step-3"></a>
## Step 3: Register the Client and the Database

Add two factory methods to `App\Factories\ContainerBindingsFactory`:

```php
<?php

namespace App\Factories;

use MongoDB\Client;
use MongoDB\Database;

class ContainerBindingsFactory
{
    // ...

    public static function createMongoClient($app): Client
    {
        // loaded only if the configuration is not cached
        $app->configure('database');
        $config = $app['config']['database.connections.mongodb'];
        $options = $config['options'] ?? [];
        $authDatabase = $options['database'] ?? null;
        unset($options['database']);

        return new Client(
            $config['dsn'] ?? self::mongoDsn($config, $authDatabase),
            $options + \array_filter([
                'username' => $config['username'] ?? null,
                'password' => $config['password'] ?? null,
            ]),
            // documents come back as plain PHP arrays
            ['typeMap' => ['root' => 'array', 'document' => 'array', 'array' => 'array']]
        );
    }

    public static function createMongoDatabase($app): Database
    {
        return $app->make(Client::class)
            ->selectDatabase($app['config']['database.connections.mongodb.database']);
    }

    private static function mongoDsn(array $config, ?string $authDatabase): string
    {
        $hosts = \array_map(
            static fn (string $host): string => match (true) {
                false !== \filter_var($host, \FILTER_VALIDATE_IP, \FILTER_FLAG_IPV6) => '[' . $host . ']'
                    . (empty($config['port']) ? '' : ':' . $config['port']),
                \str_contains($host, ':') || empty($config['port']) => $host,
                default => $host . ':' . $config['port'],
            },
            (array)$config['host']
        );

        return 'mongodb://' . \implode(',', $hosts) . (empty($authDatabase) ? '' : '/' . $authDatabase);
    }
}
```

Then register them in the `$bindings` array of `App\Application`:

```php
protected array $bindings = [
    // ...

    \MongoDB\Client::class => [
        'concrete' => [\App\Factories\ContainerBindingsFactory::class, 'createMongoClient'],
        'shared' => true,
    ],
    \MongoDB\Database::class => [
        'concrete' => [\App\Factories\ContainerBindingsFactory::class, 'createMongoDatabase'],
        'shared' => true,
    ],
];
```

Both are singletons: the connection is opened once per request, and only when a class asks for `MongoDB\Database` or `MongoDB\Client`.

<a name="step-4"></a>
## Step 4: Query a Collection

Inject `MongoDB\Database` wherever you need it. A small service storing and listing documents:

```php
<?php

namespace App\Services;

use Carbon\Carbon;
use MacropaySolutions\Kernel\Contracts\Pagination\Paginator as PaginatorContract;
use MacropaySolutions\Kernel\Pagination\Paginator;
use MongoDB\BSON\ObjectId;
use MongoDB\Collection;
use MongoDB\Database;

class AuditLogService
{
    private const FILLABLE = ['action', 'user_id', 'details'];

    public function __construct(private Database $database)
    {
    }

    public function create(array $data): array
    {
        // only the known fields are stored: a collection accepts any field
        $document = \array_intersect_key($data, \array_flip(self::FILLABLE));
        $document['created_at'] = Carbon::now()->format('Y-m-d H:i:s');

        return $document + ['_id' => (string)$this->collection()->insertOne($document)->getInsertedId()];
    }

    public function list(array $request): PaginatorContract
    {
        $filter = [];

        foreach (['action', 'user_id'] as $field) {
            if (isset($request[$field])) {
                $filter[$field] = $this->scalar($request[$field]);
            }
        }

        $perPage = \max((int)($request['limit'] ?? 10), 1);
        $page = \max((int)($request['page'] ?? 1), 1);
        $documents = $this->collection()->find($filter, [
            // _id last: documents with equal dates keep one order, so pages do not overlap
            'sort' => ['created_at' => -1, '_id' => -1],
            'skip' => ($page - 1) * $perPage,
            // one more than the page: the paginator knows if there is a next page without counting
            'limit' => $perPage + 1,
        ])->toArray();

        return new Paginator(\array_map($this->present(...), $documents), $perPage, $page, [
            'path' => Paginator::resolveCurrentPath(),
            'pageName' => 'page',
        ]);
    }

    private function collection(): Collection
    {
        return $this->database->selectCollection('audit_log');
    }

    private function present(array $document): array
    {
        return \array_map(
            static fn (mixed $value): mixed => $value instanceof ObjectId ? (string)$value : $value,
            $document
        );
    }

    private function scalar(mixed $value): string|int|float|bool|null
    {
        if (null === $value || \is_scalar($value)) {
            return $value;
        }

        // ?user_id[$ne]=1 would otherwise reach the filter as a query operator
        throw new \InvalidArgumentException('Filter values must be scalars.');
    }
}
```

> [!WARNING]
> Never pass request arrays into a filter. In MongoDB a value like `{"$ne": null}` is an operator, so an unchecked array from the query string can change what the query matches. Validate filters as scalars (`string`, `integer`) or cast them, as `scalar()` does above.

Things that do not exist in MongoDB, by design:

<div class="content-list" markdown="1">

- **Relations:** related data is either embedded in the document or read with a second, explicit query. Use an `aggregate()` pipeline with `$lookup` when a join is really needed.
- **Column types, lengths and defaults:** a document stores whatever was written. Your validation rules and your list of stored fields (`FILLABLE`) are the schema.
- **Transactions on a single server:** they need a replica set.

</div>

<a name="step-5"></a>
## Step 5: Add the Migration Commands

The `migrate` commands of PHP Framework work on SQL connections. For MongoDB, add two small commands that run migrations from `database/mongo-migrations`, record them in a `migrations` collection as `{migration, batch}`, and roll them back by batch or by steps.

The shared base class, `app/Console/Commands/MongoMigrationCommand.php`:

```php
<?php

namespace App\Console\Commands;

use MacropaySolutions\Kernel\Console\Command;
use MacropaySolutions\Kernel\Support\Str;
use MongoDB\Collection;
use MongoDB\Database;

/**
 * A migration file in database/mongo-migrations declares the class named after it
 * (2026_01_01_000000_create_audit_log_indexes => CreateAuditLogIndexes) with up() and an optional down(),
 * or returns an instance. Ran migrations are recorded as {migration, batch}.
 */
abstract class MongoMigrationCommand extends Command
{
    protected const PATH = 'database/mongo-migrations';

    /** @var array<string, object> path => migration, as a file declaring a class can be required only once */
    private static array $migrations = [];

    protected function repository(Database $database): Collection
    {
        return $database->selectCollection((string)\config('database.migrations', 'migrations'));
    }

    /**
     * @return array<string, string> name => path, in name order
     */
    protected function files(): array
    {
        $files = [];

        foreach (\glob(\base_path(static::PATH . '/*.php')) ?: [] as $path) {
            $files[\basename($path, '.php')] = $path;
        }

        \ksort($files);

        return $files;
    }

    protected function load(string $name, string $path): object
    {
        return self::$migrations[$path] ??= (static function (string $name, string $path): object {
            $migration = require_once $path;

            if (\is_object($migration)) {
                return $migration;
            }

            $class = Str::studly(\implode('_', \array_slice(\explode('_', $name), 4)));

            return new $class();
        })($name, $path);
    }
}
```

`app/Console/Commands/MongoMigrateCommand.php` runs the pending migrations as one new batch:

```php
<?php

namespace App\Console\Commands;

use MongoDB\Database;

class MongoMigrateCommand extends MongoMigrationCommand
{
    protected $signature = 'mongo:migrate {--pretend : Only list the pending migrations}';
    protected $description = 'Runs the pending MongoDB migrations';

    public function handle(Database $database): int
    {
        $repository = $this->repository($database);
        $ran = \array_column($repository->find([], ['projection' => ['migration' => 1]])->toArray(), 'migration');
        $pending = \array_diff_key($this->files(), \array_flip($ran));

        if ([] === $pending) {
            $this->info('Nothing to migrate.');

            return self::SUCCESS;
        }

        $batch = 1 + (int)($repository->findOne([], ['sort' => ['batch' => -1]])['batch'] ?? 0);

        foreach ($pending as $name => $path) {
            if ($this->option('pretend')) {
                $this->line($name);

                continue;
            }

            $this->load($name, $path)->up();
            // recorded only after it ran: a failed migration runs again next time
            $repository->insertOne(['migration' => $name, 'batch' => $batch]);
            $this->info('Migrated: ' . $name);
        }

        return self::SUCCESS;
    }
}
```

`app/Console/Commands/MongoMigrateRollbackCommand.php` undoes the last batch, or the last N migrations with `--step`:

```php
<?php

namespace App\Console\Commands;

use MongoDB\Database;

class MongoMigrateRollbackCommand extends MongoMigrationCommand
{
    protected $signature = 'mongo:migrate:rollback
        {--step=0 : Roll back this many migrations instead of the last batch}
        {--pretend : Only list the migrations that would be rolled back}';
    protected $description = 'Rolls back the last batch of MongoDB migrations';

    public function handle(Database $database): int
    {
        $repository = $this->repository($database);
        $step = \max((int)$this->option('step'), 0);
        $records = $repository->find(
            0 === $step ? ['batch' => $repository->findOne([], ['sort' => ['batch' => -1]])['batch'] ?? null] : [],
            ['sort' => ['batch' => -1, 'migration' => -1]] + (0 === $step ? [] : ['limit' => $step])
        )->toArray();

        if ([] === $records) {
            $this->info('Nothing to roll back.');

            return self::SUCCESS;
        }

        $files = $this->files();

        foreach ($records as $record) {
            $name = $record['migration'];

            if (!isset($files[$name])) {
                // the record stays: without its file there is nothing to undo
                $this->warn('Migration not found: ' . $name);

                continue;
            }

            if ($this->option('pretend')) {
                $this->line($name);

                continue;
            }

            $migration = $this->load($name, $files[$name]);

            if (\method_exists($migration, 'down')) {
                $migration->down();
            }

            $repository->deleteOne(['_id' => $record['_id']]);
            $this->info('Rolled back: ' . $name);
        }

        return self::SUCCESS;
    }
}
```

> [!NOTE]
> The migrations live in `database/mongo-migrations`, apart from the SQL migrations in `database/migrations`, so both kinds can exist in one application. When you move an existing MongoDB application whose migrations were recorded in a `migrations` collection, set `PATH` to the folder of those files and keep their names: the commands read the same `{migration, batch}` records, so they are not run again.

<a name="step-6"></a>
## Step 6: Write Migrations

A MongoDB migration has the same structure as an SQL one: a class extending `Migration`, named after its file, with `up()` and `down()`. Get the database with `\app(Database::class)`.

`database/mongo-migrations/2026_01_01_000000_create_audit_log_indexes.php`:

```php
<?php

use MacropaySolutions\Kernel\Database\Migrations\Migration;
use MongoDB\Database;

class CreateAuditLogIndexes extends Migration
{
    public function up(): void
    {
        $collection = \app(Database::class)->selectCollection('audit_log');
        $collection->createIndex(['user_id' => 1, 'created_at' => -1]);
        $collection->createIndex(['action' => 1, 'created_at' => -1], ['name' => 'action_created']);
    }

    // only the indexes: the collection and its data stay
    public function down(): void
    {
        $collection = \app(Database::class)->selectCollection('audit_log');
        $collection->dropIndex('user_id_1_created_at_-1');
        $collection->dropIndex('action_created');
    }
}
```

A few rules worth keeping:

<div class="content-list" markdown="1">

- A collection is created by its first insert or index: there is no "create table" to write.
- An index without a name gets one from its keys (`user_id_1_created_at_-1`); `down()` drops it by that name.
- Make `down()` drop only what `up()` created. Never drop a collection in `down()`: a rollback would delete its data.
- An index build scans the whole collection and `mongo:migrate` waits for it: on tens of millions of documents that takes minutes. Create such an index beforehand in `mongosh`; the migration's `createIndex()` then returns at once.
- Do not add an index a query does not need: a filter that already narrows the result to a few documents sorts them in memory for free.

</div>

<a name="step-7"></a>
## Step 7: Register the Commands

Add the two commands to `App\Console\Kernel`:

```php
protected $commands = [
    \App\Console\Commands\MongoMigrateCommand::class,
    \App\Console\Commands\MongoMigrateRollbackCommand::class,
];
```

If your deployment caches the commands, cache them again:

```shell
php run commands:cache
```

Then:

```shell
php run mongo:migrate --pretend       # lists the pending migrations
php run mongo:migrate                 # runs them as one batch
php run mongo:migrate:rollback        # undoes the last batch
php run mongo:migrate:rollback --step=2
```

<a name="step-8"></a>
## Step 8: When MongoDB Is Your Only Database

The SQL `migrate` commands stay registered and work for your SQL connections. When MongoDB is the only database, they have nothing to migrate, and running `php run migrate` by habit fails on the missing SQL connection. You may hide them so that only `mongo:migrate` is left.

Extend the console service provider in `app/Console/ConsoleServiceProvider.php`:

```php
<?php

namespace App\Console;

class ConsoleServiceProvider extends \MacropaySolutions\Framework\Console\ConsoleServiceProvider
{
    public function __construct($app)
    {
        parent::__construct($app);

        // MongoDB migrations run through mongo:migrate: these need an SQL connection
        unset(
            $this->commands['Migrate'],
            $this->commands['MigrateInstall'],
            $this->commands['MigrateRollback'],
            $this->commands['MigrateStatus'],
            $this->devCommands['MigrateFresh'],
            $this->devCommands['MigrateRefresh'],
            $this->devCommands['MigrateReset'],
        );
    }
}
```

And use it in `App\Application`:

```php
public function prepareForConsoleCommand()
{
    $this->consoleProvider = new \App\Console\ConsoleServiceProvider($this);

    if ($this->commandsAreCached()) {
        $this->registerLazyAvailableBindings();

        return;
    }

    $this->make('cache');
    $this->make('queue');
    $this->configure('database');

    // still needed: make:migration resolves migration.creator from it
    $this->register(\MacropaySolutions\Kernel\Database\MigrationServiceProvider::class);
    $this->register($this->consoleProvider);

    if (static::$isDevEnv) {
        $this->registerDevConsoleProviders();
    }
}
```

Run `php run commands:cache` again afterwards. `php run migrate` then answers that the command is not defined and suggests `mongo:migrate`.

> [!NOTE]
> `make:migration` still generates SQL migrations. For MongoDB, copy an existing file from `database/mongo-migrations` and change its name, class and indexes.

<a name="step-9"></a>
## Step 9: Deploy

Run the MongoDB migrations in your deployment script, where `php run migrate` would run for SQL:

```shell
php run mongo:migrate --no-interaction --no-ansi
```

To check the connection in a health endpoint:

```php
\app(\MongoDB\Client::class)->listDatabases();
```
