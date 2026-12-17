---
title: Hashing
description: Secure Bcrypt and Argon2 hashing for storing user passwords in PHP Framework.
context: hashing
---
# Hashing

- [Introduction](#introduction)
- [Configuration](#configuration)
- [Basic Usage](#basic-usage)
    - [Hashing Passwords](#hashing-passwords)
    - [Verifying That a Password Matches a Hash](#verifying-that-a-password-matches-a-hash)
    - [Determining if a Password Needs to be Rehashed](#determining-if-a-password-needs-to-be-rehashed)

<a name="introduction"></a>
## Introduction

The Framework `hash` service provides secure Bcrypt and Argon2 hashing for storing user passwords. By default, Bcrypt will be used for registration and authentication.

Bcrypt is a great choice for hashing passwords because its "work factor" is adjustable, which means that the time it takes to generate a hash can be increased as hardware power increases. When hashing passwords, slow is good. The longer an algorithm takes to hash a password, the longer it takes malicious users to generate "rainbow tables" of all possible string hash values that may be used in brute force attacks against applications.

<a name="configuration"></a>
## Configuration

The default hashing driver for your application is configured in your application's `config/hashing.php` configuration file. There are currently several supported drivers: [Bcrypt](https://en.wikipedia.org/wiki/Bcrypt) and [Argon2](https://en.wikipedia.org/wiki/Argon2) (Argon2i and Argon2id variants).

<a name="basic-usage"></a>
## Basic Usage

<a name="hashing-passwords"></a>
### Hashing Passwords

You may hash a password by calling the `make` method via the `hash` service:

    <?php

    namespace App\Http\Controllers;

    use MacropaySolutions\Kernel\Http\RedirectResponse;
    use MacropaySolutions\Kernel\Http\Request;

    class PasswordController extends Controller
    {
        /**
         * Update the password for the user.
         */
        public function update(Request $request): RedirectResponse
        {
            // Validate the new password length...

            $request->user()->fill([
                'password' => app('hash')->make($request->newPassword)
            ])->save();

            return redirect('/profile');
        }
    }

<a name="adjusting-the-bcrypt-work-factor"></a>
#### Adjusting The Bcrypt Work Factor

If you are using the Bcrypt algorithm, the `make` method allows you to manage the work factor of the algorithm using the `rounds` option; however, the default work factor managed by Framework is acceptable for most applications:

    $hashed = app('hash')->make('password', [
        'rounds' => 12,
    ]);

> [!WARNING]
> Bcrypt only uses the first 72 bytes of a password: anything after them is ignored, so two passwords that share the first 72 bytes produce matching hashes. Limit new passwords in your validation rules (multibyte characters count as several bytes), or use Argon2id when long passwords must be supported.

To refuse longer passwords when hashing, set the opt-in `limit` option (in bytes) in `config/hashing.php`. `make()` then throws an `InvalidArgumentException` for longer values, while `check()` is unchanged, so existing hashes keep working:

    'bcrypt' => [
        'rounds' => env('BCRYPT_ROUNDS', 12),
        'limit' => 72,
    ],

<a name="adjusting-the-argon2-work-factor"></a>
#### Adjusting The Argon2 Work Factor

If you are using the Argon2 algorithm, the `make` method allows you to manage the work factor of the algorithm using the `memory`, `time`, and `threads` options; however, the default values managed by Framework are acceptable for most applications:

    $hashed = app('hash')->make('password', [
        'memory' => 1024,
        'time' => 2,
        'threads' => 2,
    ]);

> [!NOTE]  
> For more information on these options, please refer to the [official PHP documentation regarding Argon hashing](https://secure.php.net/manual/en/function.password-hash.php).

<a name="verifying-that-a-password-matches-a-hash"></a>
### Verifying That a Password Matches a Hash

The `check` method provided by the `hash` service allows you to verify that a given plain-text string corresponds to a given hash:

    if (app('hash')->check('plain-text', $hashedPassword)) {
        // The passwords match...
    }

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### Determining if a Password Needs to be Rehashed

The `needsRehash` method provided by the `hash` service allows you to determine if the work factor used by the hasher has changed since the password was hashed. Some applications choose to perform this check during the application's authentication process:

    if (app('hash')->needsRehash($hashed)) {
        $hashed = app('hash')->make('plain-text');
    }
