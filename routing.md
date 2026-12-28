---
title: HTTP Routing
description: Core HTTP routing definitions, parameters, groups, and domain restrictions for PHP Framework.
context: routing
---

# HTTP Routing

- [Basic Routing](#basic-routing)
- [Cache Routing](#cache-routing)
- [Domain Routing](#domain-routing)
- [Route Parameters](#route-parameters)
  - [Required Parameters](#required-parameters)
  - [Optional Parameters](#optional-parameters)
  - [Regular Expression Constraints](#parameters-regular-expression-constraints)
- [Named Routes](#named-routes)
- [Route Groups](#route-groups)
  - [Middleware](#route-group-middleware)
  - [Namespaces](#route-group-namespaces)
  - [Route Prefixes](#route-group-prefixes)
- [Cross-Origin Resource Sharing (CORS)](#cross-origin-resource-sharing-cors)

<a name="basic-routing"></a>
## Basic Routing

You will define All the routes for your application in the `routes/web.php` file. The most basic PHP-Framework routes simply accept a URI and a controller mapping string:

    $router->get('foo', 'HomeController@index');
    $router->post('foo', 'HomeController@store');

    <?php

    namespace App\Http\Controllers;

    use MacropaySolutions\Kernel\Http\Request;
    use MacropaySolutions\Kernel\Http\Response;

    class HomeController extends \MacropaySolutions\Framework\Routing\Controller
    {
        public function store(Request $request): Response
        {
            //
        }
    }

## Cache Routing

These commands are available in PHP-Framework template. Routes are auto-cached on `--no-dev` composer environments via an Ahead-of-Time (AOT) compiler.

    php run route:cache

    php run route:clear

> [!WARNING]
> `route:cache` builds a new router and runs only `App\Router::registerRoutes()`. Routes added anywhere else, such as from a service provider with `loadRoutesFrom()`, are not stored in the cache, so `loadRoutesFrom()` throws a `RuntimeException` once routes are cached. Use it only in local development and tests, where routes are not cached, and require every routes file from `App\Router::registerRoutes()`. Because every `php run` command boots the providers, `php run route:clear` throws too while such a provider is registered: delete the route cache files from `bootstrap/cache` instead.

## Domain Routing

PHP-Framework enables restricting routes to specific `domain` and generating **absolute URLs** for named routes via `route` function.

To enable domain enforcement and absolute URL generation, the domain parameter must include valid URLs without trailing slash or port.
- Correct:

  'domain' => 'https://api.example.com'
  'domain' => ['https://api.example.com', 'https://api-custom.example.com']

- Incorrect:

  'domain' => 'api.example.com'
  'domain' => 'https://api.example.com/'
  'domain' => 'https://api.example.com:80'

If a `domain` is provided without a scheme (e.g., `api.example.com`) or app.url has no scheme:
- named routes will fall back to paths relative to the current request root (e.g., `/users`) because the system cannot safely assume the intended protocol.
- for a `domain` without a scheme, the domain check will never match the request's `scheme://host`, and the route will return 404 on any host hitting the application.

When a valid URL is provided in the route group OR app.url config, all named routes (`route('name')`) will automatically return the full absolute URL.  Example: `https://api.example.com/v1/profile`

The matching logic is port-agnostic. A configuration for `http://localhost` will correctly match a request to `http://localhost:8000`, making it safe for local microservice development.

> **Note:**
>
> All aliases and URIs must be unique despite having multiple domains! Use prefixes for route uri to accomplish that.
>
> When domains is a list of urls, `route('alias')` will use/return the last url from the list.
>
> When same uri is registered multiple times `route('alias')` will use/return the last url from the last registration.
>
> In debug mode same alias used multiple times will be logged.
>
> The `domain` key can be used in route groups.
>
> Create and use/uncomment the GLOBAL (mandatory GLOBAL) middleware \App\Http\Middleware\TrustProxies::class, in \App\Application::$middleware or in bootstrap/app.php:

    $app->middleware([
        \App\Http\Middleware\TrustProxies::class,
    ]);

This is needed for proper domain check from current request. See [requests](/requests#configuring-trusted-proxies) for more details. Failing to do this will silently result in 404 responses!

#### Available Router Methods

The router allows you to register routes that respond to any HTTP verb using target controller mapping actions:

    $router->query($uri, $action);
    $router->get($uri, $action);
    $router->post($uri, $action);
    $router->put($uri, $action);
    $router->patch($uri, $action);
    $router->delete($uri, $action);
    $router->options($uri, $action);
    $router->match(['GET', 'POST'], $uri, $action);

### The Action Parameter

The `$action` parameter can be a simple controller mapping string, or an array containing the target controller and additional route attributes (like route names, middleware, or specific domains):

    // String Action
    $router->get('users', 'UserController@index');

    // Array Action
    $router->get('users', [
        'uses' => 'UserController@index',
        'as' => 'users.index',
        'middleware' => 'auth',
        'domain' => 'https://api.example.com'
    ]);

    // Array Callable Action
    $router->get('users', [UserController::class, 'index']);

    // Array Callable As "uses"
    $router->get('users', [
        'uses' => [UserController::class, 'index'],
        'as' => 'users.index',
    ]);

The array callable must be `[Controller::class, 'method']`: a two-item list or a `uses` array of another shape (empty class, invalid method name, string keys) throws an `InvalidArgumentException` when the route is added. It is stored as the `Controller@method` string, so route caching works the same for both forms.

<a name="static-actions"></a>
#### Static Actions

A stateless action may be flagged `static` to call it without instantiating the controller, skipping the constructor and the controller's per-method middleware (route and group middleware still run):

    $router->get('version', ['uses' => 'VersionController@show', 'static' => true]);
    $router->get('version', ['uses' => [VersionController::class, 'show'], 'static' => true]);

The target method must be a public `static` method (so it cannot use `$this`); a non-static, missing or non-public method throws an `InvalidArgumentException` when the route is added, and so does a method binding on the same `Controller@method`. Autowiring still applies — typed parameters (the `Request`, route parameters) are injected exactly as for an instance action, from the precompiled map once `autowiring:cache` has run. Use it only for hot, stateless endpoints.

<a name="route-parameters"></a>
## Route Parameters

<a name="required-parameters"></a>
### Required Parameters

Of course, sometimes you will need to capture segments of the URI within your route. For example, you may need to capture a user's ID from the URL. You may do so by defining route parameters:

    $router->get('user/{id}', 'UserController@show');

You may define as many route parameters as required by your route:

    $router->get('posts/{postId}/comments/{commentId}', 'CommentController@show');

Route parameters are always encased within "curly" braces. The parameters will be passed into your controller's method when the route is executed.

> **Note:** Route parameters cannot contain the `-` character. Use an underscore (`_`) instead.

> [!WARNING]  
> Parameter values are URL-decoded (`rawurldecode`) before they reach the controller: a request to `user/a%20b` passes `a b`, and `docs/{path:.+}` with `docs/a%2Fb` passes `a/b`. Do not decode them again. The `route` helper encodes parameter values; see [URLs for Named Routes](/urls#urls-for-named-routes).

> [!NOTE]
> Routes without parameters are matched first, by their exact path. Routes with parameters are matched segment by segment, and a fixed segment is preferred to a parameter at the same position, without going back: with `users/me/{tab:\d+}` and `users/{name}/edit`, a request to `users/me/edit` follows `me` and returns 404. Give such routes distinct prefixes, or register the conflicting path explicitly.

<a name="optional-parameters"></a>
### Optional Parameters

You may define optional route parameters by enclosing part of the route URI definition in `[...]`. So, for example, `/foo[bar]` will match both `/foo` and `/foobar`. Optional parameters are only supported in a trailing position of the URI. In other words, you may not place an optional parameter in the middle of a route definition:

    $router->get('user[/{name}]', 'UserController@index');

<a name="parameters-regular-expression-constraints"></a>
### Regular Expression Constraints

You may constrain the format of your route parameters by defining a regular expression in your route definition. Standard dynamic regex filters do not impact the high-speed routing tier:

    $router->get('user/{name:[A-Za-z]+}', 'UserController@showByName');

Route parameters are URL-decoded after matching. A parameter never contains `/` or `\` (an encoded `%2F` or `%5C` in the URL responds with `404`; `\` is a path separator on Windows), unless its regular expression explicitly allows it, for example `{path:.*}`:

    $router->get('docs/{path:.*}', ['DocsController', 'show']);

<a name="named-routes"></a>
## Named Routes

Named routes allow the convenient generation of URLs for specific routes. You may specify a name for a route using the `as` array key when defining the route:

    $router->get('profile', ['as' => 'profile', 'uses' => 'UserController@showProfile']);

You may also specify route names for controller actions:

    $router->get('profile', [
        'as' => 'profile', 'uses' => 'UserController@showProfile'
    ]);

#### Generating URLs To Named Routes

Once you have assigned a name to a given route, you may use the route's name when generating URLs via the global `route` function:

    $url = route('profile');
    $url = route('profile', ['id' => 3]);

If the named route defines parameters, you may pass the parameters as the second argument to the `route` function. The given parameters will automatically be inserted into the URL in their correct positions:

    $router->get('user/{id}/profile', ['as' => 'profile', 'uses' => 'UserController@showProfile']);

    $url = route('profile', ['id' => 1]);

<a name="route-groups"></a>
## Route Groups

Route groups allow you to share route attributes, such as middleware or namespaces, across a large number of routes without needing to define those attributes on each individual route. Shared attributes are specified in an array format as the first parameter to the `$router->group` method.

To learn more about route groups, we'll walk through several common use-cases for the feature.

<a name="route-group-middleware"></a>
### Middleware

To assign middleware to all routes within a group, you may use the `middleware` key in the group attribute array. Middleware will be executed in the order you define this array:

    $router->group(['middleware' => 'auth'], function () use ($router) {
        $router->get('/', 'DashboardController@index');
        $router->get('user/profile', 'UserController@profile');
    });

<a name="route-group-namespaces"></a>
### Namespaces

Another common use-case for route groups is assigning the same PHP namespace to a group of controllers. You may use the `namespace` parameter in your group attribute array to specify the namespace for all controllers within the group:

    $router->group(['namespace' => 'Admin'], function() use ($router)
    {
        // Using The "App\Http\Controllers\Admin" Namespace...

        $router->group(['namespace' => 'User'], function() use ($router) {
            // Using The "App\Http\Controllers\Admin\User" Namespace...
        });
    });

> **NOTE:** The group namespace is prepended to controller mapping strings only. An array callable such as `[UserController::class, 'index']` already holds the fully qualified class name, so the namespace is not prepended to it.

<a name="route-group-prefixes"></a>
### Route Prefixes

The `prefix` group attribute may be used to prefix each route in the group with a given URI. For example, you may want to prefix all route URIs within the group with `admin`:

    $router->group(['prefix' => 'admin'], function () use ($router) {
        $router->get('users', 'AdminUserController@index');
    });

You may also use the `prefix` parameter to specify common parameters for your grouped routes:

    $router->group(['prefix' => 'accounts/{accountId}'], function () use ($router) {
        $router->get('detail', 'AccountController@detail');
    });

> **Note: The PHP-Kernel Hybrid Trie Engine**
>
> PHP-Kernel features a zero-regex tiered routing design architecture. Requests are resolved via an instant O(1) Hash Shield for static routes, and an O(K) Native Prefix Tree matching paths token-by-token.
>
> **1. Trailing Slash Normalization**
> Because the Trie walking mechanism evaluates string delimiters natively, endpoints like `/users/1` and `/users/1/` map to the identical execution leaf automatically without triggering extra middleware overhead.
> Repeated slashes are collapsed the same way: `/users//1` matches `/users/{id}`.
>
> **Case Sensitivity and Path Normalization**
> Matching is case-sensitive: `/Users/1` does not match `/users/{id}` (unlike ASP.NET Core, where routing is case-insensitive).
> Static segments are compared as received: they are not URL-decoded (`/%75sers/1` does not match `users`) and `.`/`..` segments are not resolved. Only parameter values are URL-decoded.
> Middleware that makes security decisions from the raw path (e.g. blocking a prefix) must normalize it the same way or stricter (lowercase, decode, drop empty and `.` segments, resolve `..`), because a parameter route at that position would capture variants such as `/ADMIN`.
>
> **2. The 404 Firewall & 405 Behavior**
> To maximize network scanning defense and eliminate lookup leaks, basic and dynamic routes handled by the native Trie engine will return a `404 Not Found` instead of `405 Method Not Allowed`.
>
> **3. Understanding Complex Route Fallbacks**
> During the `route:cache` AOT compilation phase, the builder separates standard hot-paths from "Complex Routes." Pure dynamic paths (even those utilizing inline validation parameters like `/user/{id:\d+}`) are **not** complex and run on the raw Trie.
>
> True Complex Routes are isolated into an independent queue and delegated to a highly scoped instance of `FastRoute` only if the initial Trie walk misses:
> * **Complex Path Rules:** Greedy wildcards (`/{any:.*}`), multi-variable inline formats (`/export-{date}.csv`), or adjacent variables without explicit separation (`/{code}{number}`).
>
> For maximum throughput and immunity to resource-draining malicious routing requests, keep your routing file entirely clean of the Complex Queue.

> **CRITICAL ARCHITECTURAL WARNING**
>
> **This framework is strictly designed for a stateless, isolated PHP-FPM execution architecture**, where nothing survives the end of a request.
>
> Do **NOT** run PHP-Framework with long-running, multithreaded, or coroutine-based application servers (such as **Swoole, OpenSwoole, or RoadRunner**).
>
> For speed, PHP-Framework keeps state in static properties and in the container for the whole request: the cached files loaded into memory, the resolved singletons, the current request and the authenticated user bound in the container, and others. A server that keeps the process alive between requests would carry that state into the next request, resulting in critical security vulnerabilities, including cross-user data leaks and authentication bypasses.
>
> The router's `strtok()` loop adds to it: coroutines of the same worker share its single internal pointer, so a coroutine switched out mid-walk (for example by a preemptive scheduler) lets another request overwrite it.

<a name="cross-origin-resource-sharing-cors"></a>
## Cross-Origin Resource Sharing (CORS)

By default, PHP-Framework executes with **zero global CORS overhead**.

Unmatched preflight requests that produce a routing MethodNotAllowedHttpException or NotFoundHttpException for `OPTIONS` method/verb and have an `Origin` header are intercepted universally at the Exception layer (`Handler::render`) without path-matching loops or redundant configuration arrays. For actual data responses (`GET`, `POST`, streams), you can choose between two operational strategies:

---

### Option A: Scoped Route Middleware (Recommended for Hybrid Apps)

If your application serves both same-origin web traffic (e.g., View templates) and cross-origin endpoints, assign `RouteAppendCorsHeaders` strictly to the relevant route groups.

    use MacropaySolutions\Kernel\Http\Middleware\RouteAppendCorsHeaders;

    $router->group([
        'prefix' => 'api',
        'middleware' => RouteAppendCorsHeaders::class,
    ], function () use ($router) {
        // All routes inside this group will attach CORS headers to responses
        $router->get('users', 'UserController@index');
        $router->post('export', 'ExportController@download');
    });

- **Pros:** Standard web routes pay zero CORS overhead.
- **How it works:** The router evaluates path matching. The middleware strictly attaches response headers to responses returned normally for matching requests that contain an `Origin` request header.

---

### Option B: Global Middleware or Reverse Proxy

If your application operates as a full API backend, or you prefer global/infrastructure handling, choose one of the following setups:

1. **Framework Global Middleware (`HandleCors`)**
   If you want the framework to manage CORS globally across all routes, register `HandleCors` in `\App\Application::$middleware`:

        $middleware = [
            // ...
            \MacropaySolutions\Kernel\Http\Middleware\HandleCors::class,
        ];

   - **Note:** Global `HandleCors` requires defining the `paths` array in `config/cors.php` to perform path-matching checks before running.
2. **Infrastructure Layer (Nginx / CDN)**
   For maximum throughput, let your reverse proxy (Nginx, Apache, or Cloudflare) inject `Access-Control-Allow-Origin` headers on successful responses.

   - **Config:** Do not register any CORS middleware in PHP.
   - **Behavior:** The framework's `Handler.php` continues to safely intercept unmatched preflight requests that produce a routing MethodNotAllowedHttpException or NotFoundHttpException for `OPTIONS` method/verb and have an `Origin` header, while Nginx handles header injection for all intended responses without PHP-side CORS middleware or header processing.

---

### Configuration (`config/cors.php`)

CORS handling requires `fruitcake/php-cors`, whether you use route middleware, global middleware, or exception-layer preflight handling.

Ensure `cors` configuration is loaded in `bootstrap/app.php`:

    if (!$app->configurationIsCached()) {
        // ...
        $app->configure('cors');
    }

`config/cors.php` in your application configuration directory:

    <?php

    return [
        /*
        | Define paths only if you use global HandleCors middleware.
        | RouteAppendCorsHeaders ignores this array (route groups define scope).
        */
        // 'paths' => ['api/*', 'webhook/*'],

        'allowed_methods' => ['*'],
        'allowed_origins' => ['*'],
        'allowed_origins_patterns' => [],
        'allowed_headers' => ['*'],
        'exposed_headers' => [],
        'max_age' => 0,
        'supports_credentials' => false,
    ];

> **WARNING:** Do not add `HandleCors` to your global middleware if your application only serves same-origin traffic. Running CORS path-matching checks on same-origin requests wastes container resolutions and configuration lookups.
> If you register an OPTIONS route and rely on the exception-layer fallback, that route must handle preflight headers itself.