---
title: Validation
description: Guide to validating incoming request data, creating form requests, and using built-in or custom validation rules in PHP-Framework applications.
context: basics
---

# Validation

- [Introduction](#introduction)
- [Validation Quickstart](#validation-quickstart)
  - [Defining the Routes](#defining-the-routes)
  - [Creating the Controller](#creating-the-controller)
  - [Writing the Validation Logic](#writing-the-validation-logic)
  - [Displaying the Validation Errors](#displaying-the-validation-errors)
  - [A Note on Optional Fields](#a-note-on-optional-fields)
  - [Validation Error Response Format](#validation-error-response-format)
- [Form Request Validation](#form-request-validation)
  - [Creating Form Requests](#creating-form-requests)
  - [Form Request Autowiring](#form-request-autowiring)
  - [Manual Form Request Instantiation](#manual-form-request-instantiation)
  - [Authorizing Form Requests](#authorizing-form-requests)
  - [Customizing the Error Messages](#customizing-the-error-messages-1)
  - [Preparing Input for Validation](#preparing-input-for-validation)
- [Manually Creating Validators](#manually-creating-validators)
  - [Manually Flashing Errors and Input](#manually-flashing-errors-and-input)
  - [Automatic Exception Throwing](#automatic-exception-throwing)
  - [Named Error Bags](#named-error-bags)
  - [Customizing the Error Messages](#customizing-the-error-messages-2)
  - [Performing Additional Validation](#performing-additional-validation-1)
- [Working With Validated Input](#working-with-validated-input)
- [Working With Error Messages](#working-with-error-messages)
  - [Specifying Custom Messages in Language Files](#specifying-custom-messages-in-language-files)
  - [Specifying Attributes in Language Files](#specifying-attributes-in-language-files)
  - [Specifying Values in Language Files](#specifying-values-in-language-files)
- [Available Validation Rules](#available-validation-rules)
- [Conditionally Adding Rules](#conditionally-adding-rules)
- [Validating Arrays](#validating-arrays)
  - [Validating Nested Array Input](#validating-nested-array-input)
  - [Error Message Indexes and Positions](#error-message-indexes-and-positions)
- [Validating Files](#validating-files)
- [Validating Passwords](#validating-passwords)
- [Custom Validation Rules](#custom-validation-rules)
  - [Using Rule Objects](#using-rule-objects)
  - [Using Closures](#using-closures)
  - [Implicit Rules](#implicit-rules)

<a name="introduction"></a>
## Introduction

Framework provides several different approaches to validate your application's incoming data. By default, Framework's base controller class uses a `ProvidesConvenienceMethods` trait which provides a convenient `$this->validate` method to validate incoming HTTP requests with a variety of powerful validation rules. It is most common to use the `validate` method provided by the base controller. However, we will discuss other approaches to validation as well.

Framework includes a wide variety of convenient validation rules that you may apply to data, even providing the ability to validate if values are unique in a given database table. We'll cover each of these validation rules in detail so that you are familiar with all of Framework's validation features.

> **Note on Sessions & Cookies:** Session and Cookie support can be enabled as an OPT IN feature. To enable it:
> Assign the `\MacropaySolutions\Kernel\Session\Middleware\StartSession` middleware to your routes.

<a name="validation-quickstart"></a>
## Validation Quickstart

To learn about Framework's powerful validation features, let's look at a complete example of validating a form and displaying the error messages back to the user. By reading this high-level overview, you'll be able to gain a good general understanding of how to validate incoming request data using Framework:

<a name="quick-defining-the-routes"></a>
### Defining the Routes

First, let's assume we have the following routes defined in our `routes/web.php` file:

    $router->get('/post/create', 'PostController@create');
    $router->post('/post', 'PostController@store');

The `GET` route will display a form for the user to create a new blog post, while the `POST` route will store the new blog post in the database.

<a name="quick-creating-the-controller"></a>
### Creating the Controller

Next, let's take a look at a simple controller that handles incoming requests to these routes. We'll leave the `store` method empty for now:

    <?php

    namespace App\Http\Controllers;

    use MacropaySolutions\Kernel\Http\RedirectResponse;
    use MacropaySolutions\Kernel\Http\Request;
    use MacropaySolutions\Kernel\View\View;

    class PostController extends Controller
    {
        /**
         * Show the form to create a new blog post.
         */
        public function create(): View
        {
            return view('post.create');
        }

        /**
         * Store a new blog post.
         */
        public function store(Request $request): RedirectResponse
        {
            // Validate and store the blog post...

            $post = /** ... */

            return redirect()->route('post.show', ['post' => $post->id]);
        }
    }

<a name="quick-writing-the-validation-logic"></a>
### Writing the Validation Logic

Now we are ready to fill in our `store` method with the logic to validate the new blog post. To do this, we will use the `validate` method provided by the base `Controller` (through its `ProvidesConvenienceMethods` trait). If the validation rules pass, your code will keep executing normally; however, if validation fails, a `MacropaySolutions\Kernel\Validation\ValidationException` exception will be thrown and the proper error response will automatically be sent back to the user.

Should validation fail, a [JSON response containing the validation error messages](#validation-error-response-format) will be automatically returned with a 422 HTTP status code, as Framework is stateless by default and does not perform automatic session-backed redirections.

To get a better understanding of the `validate` method, let's jump back into the `store` method:

    /**
     * Store a new blog post.
     */
    public function store(Request $request): RedirectResponse
    {
        $validated = $this->validate($request, [
            'title' => 'required|unique:posts|max:255',
            'body' => 'required',
        ]);

        // The blog post is valid...

        return redirect('/posts');
    }

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

As you can see, the validation rules are passed into the `validate` method. Don't worry - all available validation rules are [documented](#available-validation-rules). Again, if the validation fails, the proper response will automatically be generated. If the validation passes, our controller will continue executing normally.

Alternatively, validation rules may be specified as arrays of rules instead of a single `|` delimited string:

    $validatedData = $this->validate($request, [
        'title' => ['required', 'unique:posts', 'max:255'],
        'body' => ['required'],
    ]);

<a name="the-this-validate-method"></a>
#### The `$this->validate` Method

The `$this->validate` helper which is available in Framework will always lead to a JSON response with the relevant error messages. Since Framework is tailored for stateless APIs, flashing errors to the session or returning redirect responses upon validation failure is not supported out of the box.
Of course, you are free to manually create validator instances using the `validator()->make` method.

<a name="stopping-on-first-validation-failure"></a>
#### Stopping on First Validation Failure

Sometimes you may wish to stop running validation rules on an attribute after the first validation failure. To do so, assign the `bail` rule to the attribute:

    $this->validate($request, [
        'title' => 'bail|required|unique:posts|max:255',
        'body' => 'required',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

In this example, if the `unique` rule on the `title` attribute fails, the `max` rule will not be checked. Rules will be validated in the order they are assigned.

> [!NOTE]
> Automatic Termination After Certain Rules

> In PHP-Kernel, certain rules act as implicit "bail" rules. If any of the following rules fail for an attribute, validation for that attribute will stop immediately to prevent unnecessary processing or potential type errors in subsequent rules:
> - type: `uploaded`, `numeric`, `array`, `boolean`, `string`, `integer`, `decimal`, `file`, `image` and the `File`, `ImageFile` and `Enum` rule objects;
> - file type: `mimes`, `mimetypes` and `extensions` (a file of another type is never read by `dimensions`);
> - format: `uuid`, `ulid`, `date`, `date_format` and `json` (later rules would only parse a malformed value again);
> - size: `max` (a value that is too big never reaches expensive rules such as `regex`, `email:dns`, `active_url` or `dimensions`). `size` and `between` do not stop the validation, because they also fail for a value that is too small.
>
> Only the first of these failures is reported for the attribute. Place them before the rules they protect. `exists` and `unique` are skipped anyway once the attribute has failed a previous rule.
> Additionally, if a rule throws an exception, that rule will act as `Bail` and no other rules will run.

<a name="a-note-on-nested-attributes"></a>
#### A Note on Nested Attributes

If the incoming HTTP request contains "nested" field data, you may specify these fields in your validation rules using "dot" syntax:

    $this->validate($request, [
        'title' => 'required|unique:posts|max:255',
        'author.name' => 'required',
        'author.description' => 'required',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

On the other hand, if your field name contains a literal period, you can explicitly prevent this from being interpreted as "dot" syntax by escaping the period with a backslash:

    $this->validate($request, [
        'title' => 'required|unique:posts|max:255',
        'v1\.0' => 'required',
    ]);

<a name="quick-displaying-the-validation-errors"></a>
### Displaying the Validation Errors

Because Framework is primarily designed for stateless API workflows the `$errors` view variable is not available in your views.

If you have enabled session support and render HTML forms, you may flash the errors and the input to the session yourself and pass the errors to your views explicitly. See [Manually Flashing Errors and Input](#manually-flashing-errors-and-input).

Should validation fail, the `$this->validate` helper will automatically throw a `MacropaySolutions\Kernel\Validation\ValidationException`. The framework's exception handler will catch this and automatically generate a `422 Unprocessable Entity` HTTP response containing a [JSON representation of the validation errors](#validation-error-response-format).

If you are building a frontend application, your JavaScript HTTP client (such as Axios or fetch) should catch this `422` response and display the corresponding JSON error messages to the user.

<a name="quick-customizing-the-error-messages"></a>
#### Customizing the Error Messages

Framework's built-in validation rules each have an error message that is located in your application's `lang/en/validation.php` file. If your application does not have a `lang` directory, you may instruct Framework to create it using the `lang:publish` Run command.

Within the `lang/en/validation.php` file, you will find a translation entry for each validation rule. You are free to change or modify these messages based on the needs of your application.

In addition, you may copy this file to another language directory to translate the messages for your application's language. To learn more about Framework localization, check out the complete [localization documentation](/localization).

> [!WARNING]  
> By default, the Framework application skeleton does not include the `lang` directory. If you would like to customize Framework's language files, you may publish them via the `lang:publish` Run command.

<a name="a-note-on-optional-fields"></a>
### A Note on Optional Fields

Framework includes the `TrimStrings` and `ConvertEmptyStringsToNull` middleware, which you may list in the global `$middleware` stack of your `App\Application` class. When they are listed, you will often need to mark your "optional" request fields as `nullable` if you do not want the validator to consider `null` values as invalid. For example:

    $this->validate($request, [
        'title' => 'required|unique:posts|max:255',
        'body' => 'required',
        'publish_at' => 'nullable|date',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

In this example, we are specifying that the `publish_at` field may be either `null` or a valid date representation. If the `nullable` modifier is not added to the rule definition, the validator would consider `null` an invalid date.

<a name="validation-error-response-format"></a>
### Validation Error Response Format

When your application throws a `MacropaySolutions\Kernel\Validation\ValidationException` exception, Framework will automatically format the error messages for you and return a `422 Unprocessable Entity` HTTP response, unless a form request [redirect](#customizing-the-redirect-location) applies.

Below, you can review an example of the JSON response format for validation errors. Note that nested error keys are flattened into "dot" notation format:

```json
{
  "team_name": [
    "The team name must be a string.",
    "The team name must be at least 1 characters."
  ],
  "authorization.role": [
    "The selected authorization.role is invalid."
  ],
  "users.0.email": [
    "The users.0.email field is required."
  ],
  "users.2.email": [
    "The users.2.email must be a valid email address."
  ]
}
```

The same format is returned whether the exception is thrown by the `$this->validate` helper, a form request or a validator's `validate` method.

<a name="customizing-the-validation-error-response-format"></a>
#### Customizing the Response Format

To return another format, such as `{"message": ..., "errors": ...}`, handle the `ValidationException` in the `render` method of your `App\Exceptions\Handler` before calling the parent method. The exception handler renders the exception for every validation path, so this change applies to all of them:

    public function render($request, Throwable $e)
    {
        if ($e instanceof ValidationException) {
            return \app(\MacropaySolutions\Kernel\Http\JsonResponse::class, [
                ['message' => $e->getMessage(), 'errors' => $e->errors()],
                $e->status,
            ]);
        }

        return parent::render($request, $e);
    }

The application skeleton's `App\Exceptions\Handler` contains this block as a comment. The `message` is the first error message, followed by "(and 1 more error)" or "(and N more errors)" when there are more. Because your handler returns before the parent method, the form request [redirect](#customizing-the-redirect-location) is no longer performed.

To answer validation failures with `400 Bad Request` instead of `422`, pass `400` instead of `$e->status` in the block above. See [Status Codes on APIs](/errors#status-codes-on-apis) for why an API may prefer fewer status codes.

<a name="form-request-validation"></a>
## Form Request Validation

> [!WARNING]  
> Form requests are slower than [validating in the controller](#quick-writing-the-validation-logic) or with a [manually created validator](#manually-creating-validators), for the same rules. A form request cannot validate in its constructor: it is built empty, and only after that it receives the data and the container. So each form request also costs:
> 
> - building one more request object and copying into it all the data of the current request (query, input, attributes, cookies, files, server and headers);
> - calling `authorize` and `rules` through the service container;
> - the [opt-in override](#form-request-autowiring) that fills and validates it, with two `instanceof` checks on **every** container resolution.
> 
> It also hides behaviour in the class the action type-hints:
> 
> - [`authorize`](#authorizing-form-requests) checks permissions **inside** the validation, after the controller was resolved and the data copied. Put permissions on the route as a [middleware](/middleware) instead: it rejects earlier, it is visible in the route definition and it is reusable. Leave `authorize` out (no container call is made then) and keep it only for checks that depend on the submitted data.
> - [`prepareForValidation`](#preparing-input-for-validation) changes only the form request's **copy** of the data, not the current request. What was validated and what the middlewares and the rest of the application read from the current request are then different. Normalize the input explicitly on the current request instead.
> 
> Prefer validating the current request directly on hot paths. See `php-crufd-wizard` as an example: [api-resources](/api-resources).

<a name="creating-form-requests"></a>
### Creating Form Requests

For more complex validation scenarios, you may wish to create a "form request". Form requests are custom request classes that encapsulate their own validation and authorization logic. To create a form request class, you may use the `make:request` Run CLI command:

```shell
php run make:request StorePostRequest
```

The generated form request class will be placed in the `app/Http/Requests` directory. If this directory does not exist, it will be created when you run the `make:request` command. Each form request generated by Framework has two methods: `authorize` and `rules`.

As you might have guessed, the `authorize` method is responsible for determining if the currently authenticated user can perform the action represented by the request, while the `rules` method returns the validation rules that should apply to the request's data:

    /**
     * Get the validation rules that apply to the request.
     *
     * @return array<string, \MacropaySolutions\Kernel\Contracts\Validation\Rule|array|string>
     */
    public function rules(): array
    {
        return [
            'title' => 'required|unique:posts|max:255',
            'body' => 'required',
        ];
    }

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

> [!NOTE]  
> You may type-hint any dependencies you require within the `rules` method's signature. They will automatically be resolved via the Framework [service container](/container).

So, how are the validation rules evaluated? All you need to do is type-hint the request on your controller method. The incoming form request is validated before the controller method is called, meaning you do not need to clutter your controller with any validation logic:

    /**
     * Store a new blog post.
     */
    public function store(StorePostRequest $request): RedirectResponse
    {
        // The incoming request is valid...

        // Retrieve the validated input data...
        $validated = $request->validated();

        // Retrieve a portion of the validated input data...
        $validated = $request->safe()->only(['name', 'email']);
        $validated = $request->safe()->except(['name', 'email']);

        // Store the blog post...

        return redirect('/posts');
    }

If validation fails, a `MacropaySolutions\Kernel\Validation\ValidationException` is thrown, which results in an HTTP response with a 422 status code containing a [JSON representation of the validation errors](#validation-error-response-format). Automatic redirection and session flashing are not performed by default.

<a name="form-request-autowiring"></a>
#### Form Request Autowiring

To use Form Requests with autowiring in the controller's method, the following code must be uncommented in your `\App\Application` class:

    /**
     * Uncomment to use \App\FormRequest
     * @inheritdoc
     */
    protected function fireResolvingCallbacks($abstract, $object)
    {
          $this->fireCallbackArray($object, $this->globalResolvingCallbacks);
    
          if ($object instanceof \MacropaySolutions\Kernel\Http\FormRequest) {
              \MacropaySolutions\Kernel\Http\FormRequest::createFrom($this->make('request'), $object);
    
              $object->setContainer($this);
          }
    
          $this->fireCallbackArray(
              $object,
              $this->getResolvingCallbacksForType($abstract, $object)
          );
    
          if ($object instanceof \MacropaySolutions\Kernel\Contracts\Validation\ValidatesWhenResolved) {
              $object->validateResolved();
          }
    
          $this->fireAfterResolvingCallbacks($abstract, $object);
    }

The reason this might be commented out by default is to avoid the execution overhead of those two condition checks on every container resolution if `FormRequest` is not actively used.

<a name="manual-form-request-instantiation"></a>
#### Manual Form Request Instantiation

The `\App\FormRequest` can also be used without the autowiring code above by leveraging [php-crufd-wizard](https://github.com/macropay-solutions/php-crufd-wizard) libraries within a base Controller class:

    protected function validateCreateRequest(Request $request): array
    {
        $formRequest = ResourceRequest::createFrom($request, new ResourceRequest(resource: $this->label));
        $formRequest->setContainer(\app());
        $formRequest->validateResolved();

        // if you really want to make sure that unvalidated data is not used, purge the not validated data from request
        // $request->forceReplace($formRequest->validated());

        return $formRequest->validated();
    }

This pattern will allow also [php-crufd-wizard-decorator](https://github.com/macropay-solutions/php-crufd-wizard-decorator) library to dynamically decorate the error messages keys.

<a name="performing-additional-validation-on-form-requests"></a>
#### Performing Additional Validation

Sometimes you need to perform additional validation after your initial validation is complete. You can accomplish this using the form request's `after` method.

The `after` method should return an array of callables or closures which will be invoked after validation is complete. The given callables will receive an `MacropaySolutions\Kernel\Validation\Validator` instance, allowing you to raise additional error messages if necessary:

    use MacropaySolutions\Kernel\Validation\Validator;

    /**
     * Get the "after" validation callables for the request.
     */
    public function after(): array
    {
        return [
            function (Validator $validator) {
                if ($this->somethingElseIsInvalid()) {
                    $validator->errors()->add(
                        'field',
                        'Something is wrong with this field!'
                    );
                }
            }
        ];
    }

As noted, the array returned by the `after` method may also contain invokable classes. The `__invoke` method of these classes will receive an `MacropaySolutions\Kernel\Validation\Validator` instance:

```php
use App\Validation\ValidateShippingTime;
use App\Validation\ValidateUserStatus;
use MacropaySolutions\Kernel\Validation\Validator;

/**
 * Get the "after" validation callables for the request.
 */
public function after(): array
{
    return [
        new ValidateUserStatus,
        new ValidateShippingTime,
        function (Validator $validator) {
            //
        }
    ];
}
```

<a name="request-stopping-on-first-validation-rule-failure"></a>
#### Stopping on the First Validation Failure

By adding a `stopOnFirstFailure` property to your request class, you may inform the validator that it should stop validating all attributes once a single validation failure has occurred:

    /**
     * Indicates if the validator should stop on the first rule failure.
     *
     * @var bool
     */
    protected $stopOnFirstFailure = true;

<a name="customizing-the-redirect-location"></a>
#### Customizing the Redirect Location

As previously discussed, failed form request validation generates a 422 JSON response by default. However, if you have enabled session support and wish to trigger a traditional HTTP redirect upon validation failure, you may explicitly opt into this behavior. To do so, define a `$redirect` property on your form request indicating the URI that users should be sent back to:

    /**
     * The URI that users should be redirected to if validation fails.
     *
     * @var string
     */
    protected $redirect = '/dashboard';

Or, if you would like to redirect users to a named route, you may define a `$redirectRoute` property instead:

    /**
     * The route that users should be redirected to if validation fails.
     *
     * @var string
     */
    protected $redirectRoute = 'dashboard';

The redirect is only performed when the session has been started for the request and the request does not expect JSON; otherwise, the 422 JSON response is returned. When redirecting, the request input (except the `current_password`, `password`, `password_confirmation` and `token` fields) and the validation errors (in the form request's `$errorBag`) are flashed to the session. To display them, [pass the errors to your view](#manually-flashing-errors-and-input).

<a name="authorizing-form-requests"></a>
### Authorizing Form Requests

The form request class also contains an `authorize` method. Within this method, you may determine if the authenticated user actually has the authority to update a given resource. For example, you may determine if a user actually owns a blog comment they are attempting to update. Most likely, you will interact with your [authorization gates and policies](/authorization) within this method:

    use App\Models\Comment;

    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        $comment = Comment::query()->find($this->route('comment'));

        return $comment && $this->user()->can('update', $comment);
    }

Since all form requests extend the base Framework request class, we may use the `user` method to access the currently authenticated user. Also, note the call to the `route` method in the example above. This method grants you access to the URI parameters defined on the route being called, such as the `{comment}` parameter in the example below:

    $router->post('/comment/{comment}');

If the `authorize` method returns `false`, an HTTP response with a 403 status code will automatically be returned and your controller method will not execute.

If you plan to handle authorization logic for the request in another part of your application, you may remove the `authorize` method completely, or simply return `true`:

    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }

> [!NOTE]  
> You may type-hint any dependencies you need within the `authorize` method's signature. They will automatically be resolved via the Framework [service container](/container).

<a name="customizing-the-error-messages"></a>
### Customizing the Error Messages

You may customize the error messages used by the form request by overriding the `messages` method. This method should return an array of attribute / rule pairs and their corresponding error messages:

    /**
     * Get the error messages for the defined validation rules.
     *
     * @return array<string, string>
     */
    public function messages(): array
    {
        return [
            'title.required' => 'A title is required',
            'body.required' => 'A message is required',
        ];
    }

<a name="customizing-the-validation-attributes"></a>
#### Customizing the Validation Attributes

Many of Framework's built-in validation rule error messages contain an `:attribute` placeholder. If you would like the `:attribute` placeholder of your validation message to be replaced with a custom attribute name, you may specify the custom names by overriding the `attributes` method. This method should return an array of attribute / name pairs:

    /**
     * Get custom attributes for validator errors.
     *
     * @return array<string, string>
     */
    public function attributes(): array
    {
        return [
            'email' => 'email address',
        ];
    }

<a name="preparing-input-for-validation"></a>
### Preparing Input for Validation

If you need to prepare or sanitize any data from the request before you apply your validation rules, you may use the `prepareForValidation` method:

    use MacropaySolutions\Kernel\Support\Str;

    /**
     * Prepare the data for validation.
     */
    protected function prepareForValidation(): void
    {
        $this->merge([
            'slug' => Str::slug($this->slug),
        ]);
    }

Likewise, if you need to normalize any request data after validation is complete, you may use the `passedValidation` method:

    /**
     * Handle a passed validation attempt.
     */
    protected function passedValidation(): void
    {
        $this->replace(['name' => 'Surname']);
    }

<a name="manually-creating-validators"></a>
## Manually Creating Validators

If you do not want to use the `validate` method of the controller, you may create a validator instance manually using the `validator()` helper to retrieve the validation factory. The `make` method generates a new validator instance:

    <?php

    namespace App\Http\Controllers;

    use MacropaySolutions\Kernel\Http\RedirectResponse;
    use MacropaySolutions\Kernel\Http\Request;

    class PostController extends Controller
    {
        /**
         * Store a new blog post.
         */
        public function store(Request $request): RedirectResponse
        {
            $validator = validator()->make($request->all(), [
                'title' => 'required|unique:posts|max:255',
                'body' => 'required',
            ]);

            if ($validator->fails()) {
                return redirect('post/create')
                            ->withErrors($validator)
                            ->withInput();
            }

            // Retrieve the validated input...
            $validated = $validator->validated();

            // Retrieve a portion of the validated input...
            $validated = $validator->safe()->only(['name', 'email']);
            $validated = $validator->safe()->except(['name', 'email']);

            // Store the blog post...

            return redirect('/posts');
        }
    }

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

The first argument passed to the `make` method is the data under validation. The second argument is an array of the validation rules that should be applied to the data.

After determining whether the request validation failed, you may use the `withErrors` method to flash the error messages to the session. The `withErrors` method accepts a validator, a `MessageBag`, or a PHP `array`.

<a name="manually-flashing-errors-and-input"></a>
#### Manually Flashing Errors and Input

Flashing requires the session opt-in: the `\MacropaySolutions\Kernel\Session\Middleware\StartSession` middleware must be assigned to the route. Without a started session, `withErrors`, `withInput` and `with` cannot flash anything.

Flashed errors are stored as a `MacropaySolutions\Kernel\Support\ViewErrorBag` object. Because the session never hydrates objects (the default `php` serialization unserializes with `allowed_classes => false`, so they come back as `__PHP_Incomplete_Class`), flashed errors only survive to the next request when the session uses `json` serialization, which converts the error bag to arrays and back. Set the `serialization` option in your `config/session.php` file:

    'serialization' => 'json',

Flashed input is a plain array, so `withInput` and `old` work with both serialization types.

The simplest way is to chain `withErrors` and `withInput` on a redirect. The `withInput` method flashes the whole request input when called without arguments, so pass the input yourself when it contains secrets:

    if ($validator->fails()) {
        return redirect('post/create')
            ->withErrors($validator)
            ->withInput($request->except(['password', 'password_confirmation']));
    }

You may also flash them without a redirect, using the session and the request directly:

    use MacropaySolutions\Kernel\Support\ViewErrorBag;

    $request->session()->flash('errors', (new ViewErrorBag())->put('default', $validator->errors()));

    $request->flashExcept(['password', 'password_confirmation']);

The `$errors` variable is **not** shared with your views automatically. On the next request, read the flashed errors from the session and pass them to the view yourself. Pass an empty `ViewErrorBag` as the default so that `@error` and `$errors` also work when there are no errors:

    use MacropaySolutions\Kernel\Support\ViewErrorBag;

    public function create(Request $request)
    {
        return view('post.create')->with(
            'errors',
            $request->session()->get('errors', new ViewErrorBag())
        );
    }

Alternatively, the view's `withErrors` method builds the `$errors` variable from a validator, a `MessageBag` or an array, without using the session:

    return view('post.create')->withErrors($validator);

Within the view, the flashed input is available through the `old` helper, and the errors through `$errors`. Methods of the default error bag are reached via `fwd()`, named bags via their name:

```template
<input type="text" name="title" value="{{ old('title') }}">

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror

@if ($errors->any())
    {{ $errors->fwd()->first('title') }}
@endif

{{ $errors->login->first('email') }}
```

#### Stopping on First Validation Failure

The `stopOnFirstFailure` method will inform the validator that it should stop validating all attributes once a single validation failure has occurred:

    if ($validator->stopOnFirstFailure()->fails()) {
        // ...
    }

<a name="automatic-exception-throwing"></a>
### Automatic Exception Throwing

If you would like to create a validator instance manually but still take advantage of the automatic exception throwing offered by the controller's `validate` method, you may call the `validate` method on an existing validator instance. If validation fails, a `ValidationException` is thrown and a [JSON response will be returned](#validation-error-response-format):

    validator()->make($request->all(), [
        'title' => 'required|unique:posts|max:255',
        'body' => 'required',
    ])->validate();

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

You may use the `validateWithBag` method to store the error messages in a [named error bag](#named-error-bags) if validation fails:

    validator()->make($request->all(), [
        'title' => 'required|unique:posts|max:255',
        'body' => 'required',
    ])->validateWithBag('post');

<a name="named-error-bags"></a>
### Named Error Bags

If you have multiple forms on a single page, you may wish to name the `MessageBag` containing the validation errors, allowing you to retrieve the error messages for a specific form. To achieve this, pass a name as the second argument to `withErrors`:

    return redirect('register')->withErrors($validator, 'login');

You may then access the named `MessageBag` instance from the `$errors` variable, once you have [passed it to your view](#manually-flashing-errors-and-input):

```template
{{ $errors->login->first('email') }}
```

<a name="manual-customizing-the-error-messages"></a>
### Customizing the Error Messages

If needed, you may provide custom error messages that a validator instance should use instead of the default error messages provided by Framework. There are several ways to specify custom messages. First, you may pass the custom messages as the third argument to the `make` method:

    $validator = validator()->make($input, $rules, $messages = [
        'required' => 'The :attribute field is required.',
    ]);

In this example, the `:attribute` placeholder will be replaced by the actual name of the field under validation. You may also utilize other placeholders in validation messages. For example:

    $messages = [
        'same' => 'The :attribute and :other must match.',
        'size' => 'The :attribute must be exactly :size.',
        'between' => 'The :attribute value :input is not between :min - :max.',
        'in' => 'The :attribute must be one of the following types: :values',
    ];

<a name="specifying-a-custom-message-for-a-given-attribute"></a>
#### Specifying a Custom Message for a Given Attribute

Sometimes you may wish to specify a custom error message only for a specific attribute. You may do so using "dot" notation. Specify the attribute's name first, followed by the rule:

    $messages = [
        'email.required' => 'We need to know your email address!',
    ];

<a name="specifying-custom-attribute-values"></a>
#### Specifying Custom Attribute Values

Many of Framework's built-in error messages include an `:attribute` placeholder that is replaced with the name of the field or attribute under validation. To customize the values used to replace these placeholders for specific fields, you may pass an array of custom attributes as the fourth argument to the `make` method:

    $validator = validator()->make($input, $rules, $messages, [
        'email' => 'email address',
    ]);

<a name="performing-additional-validation"></a>
### Performing Additional Validation

Sometimes you need to perform additional validation after your initial validation is complete. You can accomplish this using the validator's `after` method. The `after` method accepts a closure or an array of callables which will be invoked after validation is complete. The given callables will receive an `MacropaySolutions\Kernel\Validation\Validator` instance, allowing you to raise additional error messages if necessary:

    $validator = validator()->make(/* ... */);

    $validator->after(function ($validator) {
        if ($this->somethingElseIsInvalid()) {
            $validator->errors()->add(
                'field', 'Something is wrong with this field!'
            );
        }
    });

    if ($validator->fails()) {
        // ...
    }

As noted, the `after` method also accepts an array of callables, which is particularly convenient if your "after validation" logic is encapsulated in invokable classes, which will receive an `MacropaySolutions\Kernel\Validation\Validator` instance via their `__invoke` method:

```php
use App\Validation\ValidateShippingTime;
use App\Validation\ValidateUserStatus;

$validator->after([
    new ValidateUserStatus,
    new ValidateShippingTime,
    function ($validator) {
        // ...
    },
]);
```

<a name="working-with-validated-input"></a>
## Working With Validated Input

After validating incoming request data using a form request or a manually created validator instance, you may wish to retrieve the incoming request data that actually underwent validation. This can be accomplished in several ways. First, you may call the `validated` method on a form request or validator instance. This method returns an array of the data that was validated:

    $validated = $request->validated();

    $validated = $validator->validated();

Alternatively, you may call the `safe` method on a form request or validator instance. This method returns an instance of `MacropaySolutions\Kernel\Support\ValidatedInput`. This object exposes `only`, `except`, and `all` methods to retrieve a subset of the validated data or the entire array of validated data:

    $validated = $request->safe()->only(['name', 'email']);

    $validated = $request->safe()->except(['name', 'email']);

    $validated = $request->safe()->all();

In addition, the `MacropaySolutions\Kernel\Support\ValidatedInput` instance may be iterated over and accessed like an array:

    // Validated data may be iterated...
    foreach ($request->safe() as $key => $value) {
        // ...
    }

    // Validated data may be accessed as an array...
    $validated = $request->safe();

    $email = $validated['email'];

If you would like to add additional fields to the validated data, you may call the `merge` method:

    $validated = $request->safe()->merge(['name' => 'Surname Name']);

If you would like to retrieve the validated data as a [collection](/collections) instance, you may call the `collect` method:

    $collection = $request->safe()->collect();

<a name="working-with-error-messages"></a>
## Working With Error Messages

After calling the `errors` method on a `Validator` instance, you will receive an `MacropaySolutions\Kernel\Support\MessageBag` instance, which has a variety of convenient methods for working with error messages.

<a name="retrieving-the-first-error-message-for-a-field"></a>
#### Retrieving the First Error Message for a Field

To retrieve the first error message for a given field, use the `first` method:

    $errors = $validator->errors();

    echo $errors->first('email');

<a name="retrieving-all-error-messages-for-a-field"></a>
#### Retrieving All Error Messages for a Field

If you need to retrieve an array of all the messages for a given field, use the `get` method:

    foreach ($errors->get('email') as $message) {
        // ...
    }

If you are validating an array form field, you may retrieve all the messages for each of the array elements using the `*` character:

    foreach ($errors->get('attachments.*') as $message) {
        // ...
    }

<a name="retrieving-all-error-messages-for-all-fields"></a>
#### Retrieving All Error Messages for All Fields

To retrieve an array of all messages for all fields, use the `all` method:

    foreach ($errors->all() as $message) {
        // ...
    }

<a name="determining-if-messages-exist-for-a-field"></a>
#### Determining if Messages Exist for a Field

The `has` method may be used to determine if any error messages exist for a given field:

    if ($errors->has('email')) {
        // ...
    }

<a name="specifying-custom-messages-in-language-files"></a>
### Specifying Custom Messages in Language Files

Framework's built-in validation rules each have an error message that is located in your application's `lang/en/validation.php` file. If your application does not have a `lang` directory, you may instruct Framework to create it using the `lang:publish` Run command.

Within the `lang/en/validation.php` file, you will find a translation entry for each validation rule. You are free to change or modify these messages based on the needs of your application.

In addition, you may copy this file to another language directory to translate the messages for your application's language. To learn more about Framework localization, check out the complete [localization documentation](/localization).

> [!WARNING]  
> By default, the Framework application skeleton does not include the `lang` directory. If you would like to customize Framework's language files, you may publish them via the `lang:publish` Run command.

<a name="custom-messages-for-specific-attributes"></a>
#### Custom Messages for Specific Attributes

You may customize the error messages used for specified attribute and rule combinations within your application's validation language files. To do so, add your message customizations to the `custom` array of your application's `lang/xx/validation.php` language file:

    'custom' => [
        'email' => [
            'required' => 'We need to know your email address!',
            'max' => 'Your email address is too long!'
        ],
    ],

<a name="specifying-attribute-in-language-files"></a>
### Specifying Attributes in Language Files

Many of Framework's built-in error messages include an `:attribute` placeholder that is replaced with the name of the field or attribute under validation. If you would like the `:attribute` portion of your validation message to be replaced with a custom value, you may specify the custom attribute name in the `attributes` array of your `lang/xx/validation.php` language file:

    'attributes' => [
        'email' => 'email address',
    ],

> [!WARNING]  
> By default, the Framework application skeleton does not include the `lang` directory. If you would like to customize Framework's language files, you may publish them via the `lang:publish` Run command.

<a name="specifying-values-in-language-files"></a>
### Specifying Values in Language Files

Some of Framework's built-in validation rule error messages contain a `:value` placeholder that is replaced with the current value of the request attribute. However, you may occasionally need the `:value` portion of your validation message to be replaced with a custom representation of the value. For example, consider the following rule that specifies that a credit card number is required if the `payment_type` has a value of `cc`:

    validator()->make($request->all(), [
        'credit_card_number' => 'required_if:payment_type,cc'
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

If this validation rule fails, it will produce the following error message:

```none
The credit card number field is required when payment type is cc.
```

Instead of displaying `cc` as the payment type value, you may specify a more user-friendly value representation in your `lang/xx/validation.php` language file by defining a `values` array:

    'values' => [
        'payment_type' => [
            'cc' => 'credit card'
        ],
    ],

> [!WARNING]  
> By default, the Framework application skeleton does not include the `lang` directory. If you would like to customize Framework's language files, you may publish them via the `lang:publish` Run command.

After defining this value, the validation rule will produce the following error message:

```none
The credit card number field is required when payment type is credit card.
```

<a name="available-validation-rules"></a>
## Available Validation Rules

<a name="rule-string-injection"></a>
### Rule string injection
> [!WARNING]
> **Never concatenate user-controlled input into a rule string.** Rule strings are split on `|` (rules) and `,` (parameters), so input such as `1|exclude` or `1,0` would add rules or parameters, e.g. `'required_if:is_admin,' . $request->input('x')`. Only the [`unique`](#rule-unique) and [`exists`](#rule-exists) rules are hardened against this. For every other rule, use rule objects with values computed by your code, e.g. `Rule::requiredIf($request->input('is_admin') === '1')` or `Rule::in(['a', 'b'])`.

Below is a list of all available validation rules and their function:

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[Accepted](#rule-accepted)
[Accepted If](#rule-accepted-if)
[Active URL](#rule-active-url)
[After (Date)](#rule-after)
[After Or Equal (Date)](#rule-after-or-equal)
[Alpha](#rule-alpha)
[Alpha Dash](#rule-alpha-dash)
[Alpha Numeric](#rule-alpha-num)
[Array](#rule-array)
[Ascii](#rule-ascii)
[Bail](#rule-bail)
[Before (Date)](#rule-before)
[Before Or Equal (Date)](#rule-before-or-equal)
[Between](#rule-between)
[Boolean](#rule-boolean)
[Confirmed](#rule-confirmed)
[Current Password](#rule-current-password)
[Date](#rule-date)
[Date Equals](#rule-date-equals)
[Date Format](#rule-date-format)
[Decimal](#rule-decimal)
[Declined](#rule-declined)
[Declined If](#rule-declined-if)
[Different](#rule-different)
[Digits](#rule-digits)
[Digits Between](#rule-digits-between)
[Dimensions (Image Files)](#rule-dimensions)
[Distinct](#rule-distinct)
[Doesnt Start With](#rule-doesnt-start-with)
[Doesnt End With](#rule-doesnt-end-with)
[Email](#rule-email)
[Ends With](#rule-ends-with)
[Enum](#rule-enum)
[Exclude](#rule-exclude)
[Exclude If](#rule-exclude-if)
[Exclude Unless](#rule-exclude-unless)
[Exclude With](#rule-exclude-with)
[Exclude Without](#rule-exclude-without)
[Exists (Database)](#rule-exists)
[Extensions](#rule-extensions)
[File](#rule-file)
[Filled](#rule-filled)
[Greater Than](#rule-gt)
[Greater Than Or Equal](#rule-gte)
[Hex Color](#rule-hex-color)
[Image (File)](#rule-image)
[In](#rule-in)
[In Array](#rule-in-array)
[Integer](#rule-integer)
[IP Address](#rule-ip)
[JSON](#rule-json)
[Less Than](#rule-lt)
[Less Than Or Equal](#rule-lte)
[Lowercase](#rule-lowercase)
[MAC Address](#rule-mac)
[Max](#rule-max)
[Max Digits](#rule-max-digits)
[MIME Types](#rule-mimetypes)
[MIME Type By File Extension](#rule-mimes)
[Min](#rule-min)
[Min Digits](#rule-min-digits)
[Missing](#rule-missing)
[Missing If](#rule-missing-if)
[Missing Unless](#rule-missing-unless)
[Missing With](#rule-missing-with)
[Missing With All](#rule-missing-with-all)
[Multiple Of](#rule-multiple-of)
[Not In](#rule-not-in)
[Not Regex](#rule-not-regex)
[Nullable](#rule-nullable)
[Numeric](#rule-numeric)
[Present](#rule-present)
[Present If](#rule-present-if)
[Present Unless](#rule-present-unless)
[Present With](#rule-present-with)
[Present With All](#rule-present-with-all)
[Prohibited](#rule-prohibited)
[Prohibited If](#rule-prohibited-if)
[Prohibited Unless](#rule-prohibited-unless)
[Prohibits](#rule-prohibits)
[Regular Expression](#rule-regex)
[Required](#rule-required)
[Required If](#rule-required-if)
[Required If Accepted](#rule-required-if-accepted)
[Required Unless](#rule-required-unless)
[Required With](#rule-required-with)
[Required With All](#rule-required-with-all)
[Required Without](#rule-required-without)
[Required Without All](#rule-required-without-all)
[Required Array Keys](#rule-required-array-keys)
[Same](#rule-same)
[Size](#rule-size)
[Sometimes](#validating-when-present)
[Starts With](#rule-starts-with)
[String](#rule-string)
[Timezone](#rule-timezone)
[Unique (Database)](#rule-unique)
[Uppercase](#rule-uppercase)
[URL](#rule-url)
[ULID](#rule-ulid)
[UUID](#rule-uuid)

</div>

<a name="rule-accepted"></a>
#### Rule accepted
    
    accepted

The field under validation must be `"yes"`, `"on"`, `1`, `"1"`, `true`, or `"true"`. This is useful for validating "Terms of Service" acceptance or similar fields.

<a name="rule-accepted-if"></a>
#### Rule accepted-if
    
    accepted_if:anotherfield,value,...

The field under validation must be `"yes"`, `"on"`, `1`, `"1"`, `true`, or `"true"` if another field under validation is equal to a specified value. This is useful for validating "Terms of Service" acceptance or similar fields.

<a name="rule-active-url"></a>
#### Rule active-url
    
    active_url

The field under validation must have a valid A or AAAA record according to the `dns_get_record` PHP function. The hostname of the provided URL is extracted using the `parse_url` PHP function before being passed to `dns_get_record`.

<a name="rule-after"></a>
#### Rule after
    
    after:_date_

The field under validation must be a value after a given date. The dates will be passed into the `strtotime` PHP function in order to be converted to a valid `DateTime` instance:

    'start_date' => 'required|date|after:tomorrow'

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

Instead of passing a date string to be evaluated by `strtotime`, you may specify another field to compare against the date:

    'finish_date' => 'required|date|after:start_date'

<a name="rule-after-or-equal"></a>
#### Rule after-or-equal
    
    after\_or\_equal:_date_

The field under validation must be a value after or equal to the given date. For more information, see the [after](#rule-after) rule.

<a name="rule-alpha"></a>
#### Rule alpha
    
    alpha

The field under validation must be entirely Unicode alphabetic characters contained in [`\p{L}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=) and [`\p{M}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=).

To restrict this validation rule to characters in the ASCII range (`a-z` and `A-Z`), you may provide the `ascii` option to the validation rule:

```php
'username' => 'alpha:ascii',
```

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-alpha-dash"></a>
#### Rule alpha-dash
    
    alpha_dash

The field under validation must be entirely Unicode alpha-numeric characters contained in [`\p{L}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=), [`\p{M}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=), [`\p{N}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AN%3A%5D&g=&i=), as well as ASCII dashes (`-`) and ASCII underscores (`_`).

To restrict this validation rule to characters in the ASCII range (`a-z` and `A-Z`), you may provide the `ascii` option to the validation rule:

```php
'username' => 'alpha_dash:ascii',
```

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-alpha-num"></a>
#### Rule alpha-num
    
    alpha_num

The field under validation must be entirely Unicode alpha-numeric characters contained in [`\p{L}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=), [`\p{M}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=), and [`\p{N}`](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AN%3A%5D&g=&i=).

To restrict this validation rule to characters in the ASCII range (`a-z` and `A-Z`), you may provide the `ascii` option to the validation rule:

```php
'username' => 'alpha_num:ascii',
```

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-array"></a>
#### Rule array
    
    array

The field under validation must be a PHP `array`.

When additional values are provided to the `array` rule, each key in the input array must be present within the list of values provided to the rule. In the following example, the `admin` key in the input array is invalid since it is not contained in the list of values provided to the `array` rule:

    $input = [
        'user' => [
            'name' => 'Surname Name',
            'username' => 'surnamename',
            'admin' => true,
        ],
    ];

    validator()->make($input, [
        'user' => 'array:name,username',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

In general, you should always specify the array keys that are allowed to be present within your array.

<a name="rule-ascii"></a>
#### Rule ascii
    
    ascii

The field under validation must be entirely 7-bit ASCII characters.

<a name="rule-bail"></a>
#### Rule bail
    
    bail

Stop running validation rules for the field after the first validation failure.

While the `bail` rule will only stop validating a specific field when it encounters a validation failure, the `stopOnFirstFailure` method will inform the validator that it should stop validating all attributes once a single validation failure has occurred:

    if ($validator->stopOnFirstFailure()->fails()) {
        // ...
    }

<a name="rule-before"></a>
#### Rule before
    
    before:_date_

The field under validation must be a value preceding the given date. The dates will be passed into the PHP `strtotime` function in order to be converted into a valid `DateTime` instance. In addition, like the [`after`](#rule-after) rule, the name of another field under validation may be supplied as the value of `date`.

<a name="rule-before-or-equal"></a>
#### Rule before-or-equal
    
    before\_or\_equal:_date_

The field under validation must be a value preceding or equal to the given date. The dates will be passed into the PHP `strtotime` function in order to be converted into a valid `DateTime` instance. In addition, like the [`after`](#rule-after) rule, the name of another field under validation may be supplied as the value of `date`.

<a name="rule-between"></a>
#### Rule between
    
    between:_min_,_max_

The field under validation must have a size between the given _min_ and _max_ (inclusive). Strings, numerics, arrays, and files are evaluated in the same fashion as the [`size`](#rule-size) rule.

<a name="rule-boolean"></a>
#### Rule boolean
    
    boolean

The field under validation must be able to be cast as a boolean. Accepted input are `true`, `false`, `1`, `0`, `"1"`, and `"0"`.

<a name="rule-confirmed"></a>
#### Rule confirmed
    
    confirmed

The field under validation must have a matching field of `{field}_confirmation`. For example, if the field under validation is `password`, a matching `password_confirmation` field must be present in the input.

<a name="rule-current-password"></a>
#### Rule current-password
    
    current_password

The field under validation must match the authenticated user's password. You may specify an [authentication guard](/authentication) using the rule's first parameter:

    'password' => 'current_password:api'

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-date"></a>
#### Rule date
    
    date

The field under validation must be a valid, non-relative date according to the `strtotime` PHP function.

<a name="rule-date-equals"></a>
#### Rule date-equals
    
    date_equals:_date_

The field under validation must be equal to the given date. The dates will be passed into the PHP `strtotime` function in order to be converted into a valid `DateTime` instance.

<a name="rule-date-format"></a>
#### Rule date-format
    
    date_format:_format_,...

The field under validation must match one of the given _formats_. You should use **either** `date` or `date_format` when validating a field, not both. This validation rule supports all formats supported by PHP's [DateTime](https://www.php.net/manual/en/class.datetime.php) class.

<a name="rule-decimal"></a>
#### Rule decimal
    
    decimal:_min_,_max_

The field under validation must be numeric and must contain the specified number of decimal places:

    // Must have exactly two decimal places (9.99)...
    'price' => 'decimal:2'

    // Must have between 2 and 4 decimal places...
    'price' => 'decimal:2,4'

> [!WARNING]
> Prepend the `string` rule (`string|decimal:0,8`) when allowing more than 4 decimal places or validating JSON payloads with exact trailing zeros (`string|decimal:2`). Unquoted JSON numbers decode to PHP floats, which cast values smaller than `0.0001` into scientific notation (`1.0E-5`), drop trailing zeros, and lose exact base-10 precision.
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-declined"></a>
#### Rule declined
    
    declined

The field under validation must be `"no"`, `"off"`, `0`, `"0"`, `false`, or `"false"`.

<a name="rule-declined-if"></a>
#### Rule declined-if
    
    declined_if:anotherfield,value,...

The field under validation must be `"no"`, `"off"`, `0`, `"0"`, `false`, or `"false"` if another field under validation is equal to a specified value.

<a name="rule-different"></a>
#### Rule different
    
    different:_field_

The field under validation must have a different value than _field_.

<a name="rule-digits"></a>
#### Rule digits
    
    digits:_value_

The integer under validation must have an exact length of _value_.

<a name="rule-digits-between"></a>
#### Rule digits-between
    
    digits_between:_min_,_max_

The integer validation must have a length between the given _min_ and _max_.

<a name="rule-dimensions"></a>
#### Rule dimensions
    
    dimensions

The file under validation must be an image meeting the dimension constraints as specified by the rule's parameters:

    'avatar' => 'dimensions:min_width=100,min_height=200'

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

Available constraints are: _min\_width_, _max\_width_, _min\_height_, _max\_height_, _width_, _height_, _ratio_.

A _ratio_ constraint should be represented as width divided by height. This can be specified either by a fraction like `3/2` or a float like `1.5`:

    'avatar' => 'dimensions:ratio=3/2'

> [!NOTE]
> The dimensions are read with `getimagesize()`, which walks a JPEG segment by segment until the frame header, and a JPEG 2000 (JP2) or IFF image box by box until the one holding the size: a crafted file made of millions of empty segments would keep a worker busy for seconds. A JPEG with more than `UploadedFile::MAX_JPEG_SEGMENTS` (2000) segments before the frame header, or a JP2 or IFF image with 2000 or more boxes before the one holding the size (all recognised by their content, not their name), fails the rule without being read further. Real images have a few dozen, whatever their size.
>
> The check is stricter than `getimagesize()`: a JPEG with bytes between its segments, more than 25 fill bytes before a marker or a marker without a length before the frame header also fails the rule. Real encoders do not write these.

> [!TIP]
> Put `mimes` (or `image`) and `max` before `dimensions`, for example `'file|mimes:jpg,png|max:5000|dimensions:max_width=4000'`: a file of another type or a too big file then stops the validation before its dimensions are read.

Since this rule requires several arguments, you may use the `Rule::dimensions` method to fluently construct the rule:

    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($data, [
        'avatar' => [
            'required',
            Rule::dimensions()->maxWidth(1000)->maxHeight(500)->ratio(3 / 2),
        ],
    ]);

<a name="rule-distinct"></a>
#### Rule distinct
    
    distinct

When validating arrays, the field under validation must not have any duplicate values:

    'foo.*.id' => 'distinct'

Distinct uses loose variable comparisons by default. To use strict comparisons, you may add the `strict` parameter to your validation rule definition:

    'foo.*.id' => 'distinct:strict'

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

You may add `ignore_case` to the validation rule's arguments to make the rule ignore capitalization differences:

    'foo.*.id' => 'distinct:ignore_case'

<a name="rule-doesnt-start-with"></a>
#### Rule doesnt-start-with
    
    doesnt_start_with:_foo_,_bar_,...

The field under validation must not start with one of the given values.

<a name="rule-doesnt-end-with"></a>
#### Rule doesnt-end-with
    
    doesnt_end_with:_foo_,_bar_,...

The field under validation must not end with one of the given values.

<a name="rule-email"></a>
#### Rule email
    
    email

The field under validation must be formatted as an email address. This validation rule utilizes the [`egulias/email-validator`](https://github.com/egulias/EmailValidator) package for validating the email address. By default, the `RFCValidation` validator is applied, but you can apply other validation styles as well:

    'email' => 'email:rfc,dns'

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

The example above will apply the `RFCValidation` and `DNSCheckValidation` validations. Here's a full list of validation styles you can apply:

<div class="content-list" markdown="1">

- `rfc`: `RFCValidation`
- `strict`: `NoRFCWarningsValidation`
- `dns`: `DNSCheckValidation`
- `spoof`: `SpoofCheckValidation`
- `filter`: `FilterEmailValidation`
- `filter_unicode`: `FilterEmailValidation::unicode()`

</div>

The `filter` validator, which uses PHP's `filter_var` function, ships with Framework.

> [!WARNING]  
> The `dns` and `spoof` validators require the PHP `intl` extension.

<a name="rule-ends-with"></a>
#### Rule ends-with
    
    ends_with:_foo_,_bar_,...

The field under validation must end with one of the given values.

<a name="rule-enum"></a>
#### Rule enum
    
    enum

The `Enum` rule is a class based rule that validates whether the field under validation contains a valid enum value. The `Enum` rule accepts the name of the enum as its only constructor argument. When validating primitive values, a backed Enum should be provided to the `Enum` rule:

    use App\Enums\ServerStatus;
    use MacropaySolutions\Kernel\Validation\Rule;

    $this->validate($request, [
        'status' => [Rule::enum(ServerStatus::class)],
    ]);

The `Enum` rule's `only` and `except` methods may be used to limit which enum cases should be considered valid:

    Rule::enum(ServerStatus::class)
        ->only([ServerStatus::Pending, ServerStatus::Active]);

    Rule::enum(ServerStatus::class)
        ->except([ServerStatus::Pending, ServerStatus::Active]);

The `when` method may be used to conditionally modify the `Enum` rule:

```php
use MacropaySolutions\Kernel\Validation\Rule;

Rule::enum(ServerStatus::class)
    ->when(
        auth()->user()->isAdmin(),
        fn ($rule) => $rule->only(...),
        fn ($rule) => $rule->only(...),
    );
```

<a name="rule-exclude"></a>
#### Rule exclude
    
    exclude

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods.

<a name="rule-exclude-if"></a>
#### Rule exclude-if
    
    exclude_if:_anotherfield_,_value_

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods if the _anotherfield_ field is equal to _value_.

If complex conditional exclusion logic is required, you may utilize the `Rule::excludeIf` method. This method accepts a boolean or a closure. When given a closure, the closure should return `true` or `false` to indicate if the field under validation should be excluded:

    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($request->all(), [
        'role_id' => Rule::excludeIf($request->user()->is_admin),
    ]);

    validator()->make($request->all(), [
        'role_id' => Rule::excludeIf(fn () => $request->user()->is_admin),
    ]);

<a name="rule-exclude-unless"></a>
#### Rule exclude-unless
    
    exclude_unless:_anotherfield_,_value_

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods unless _anotherfield_'s field is equal to _value_. If _value_ is `null` (`exclude_unless:name,null`), the field under validation will be excluded unless the comparison field is `null` or the comparison field is missing from the request data.

<a name="rule-exclude-with"></a>
#### Rule exclude-with
    
    exclude_with:_anotherfield_

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods if the _anotherfield_ field is present.

<a name="rule-exclude-without"></a>
#### Rule exclude-without
    
    exclude_without:_anotherfield_

The field under validation will be excluded from the request data returned by the `validate` and `validated` methods if the _anotherfield_ field is not present.

<a name="rule-exists"></a>
#### Rule exists
    
    exists:_table_,_column_

> [!WARNING]  
> **Security Restriction:** For security reasons, the `exists` rule strictly accepts a maximum of two string parameters (`table` and `column`). Attempting to pass additional query conditions via comma-separated string parameters will instantly trigger a `RuntimeException`. All additional query constraints must be applied fluently using the `Rule::exists` object method.

The field under validation must exist in a given database table.

<a name="basic-usage-of-exists-rule"></a>
#### Basic Usage of Exists Rule

    'state' => 'exists:states'

If the `column` option is not specified, the field name will be used. So, in this case, the rule will validate that the `states` database table contains a record with a `state` column value matching the request's `state` attribute value.

<a name="specifying-a-custom-column-name"></a>
#### Specifying a Custom Column Name

You may explicitly specify the database column name that should be used by the validation rule by placing it after the database table name:

    'state' => 'exists:states,abbreviation'

Occasionally, you may need to specify a specific database connection to be used for the `exists` query. You can accomplish this by prepending the connection name to the table name:

    'email' => 'exists:connection.staff,email'

Instead of specifying the table name directly, you may specify the Obvious model which should be used to determine the table name:

    'user_id' => 'exists:App\Models\User,id'

If you would like to customize the query executed by the validation rule, you may use the `Rule` class to fluently define the rule. In this example, we'll also specify the validation rules as an array instead of using the `|` character to delimit them:

    use MacropaySolutions\Kernel\Database\Query\Builder;
    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($data, [
        'email' => [
            'required',
            Rule::exists('staff')->where(function (Builder $query) {
                return $query->where('account_id', 1);
            }),
        ],
    ]);

You may explicitly specify the database column name that should be used by the `exists` rule generated by the `Rule::exists` method by providing the column name as the second argument to the `exists` method:

    'state' => Rule::exists('states', 'abbreviation'),

<a name="rule-extensions"></a>
#### Rule extensions
    
    extensions:_foo_,_bar_,...

The file under validation must have a user-assigned extension corresponding to one of the listed extensions:

    'photo' => ['required', 'extensions:jpg,png'],

> [!WARNING]  
> You should never rely on validating a file by its user-assigned extension alone. This rule should typically always be used in combination with the [`mimes`](#rule-mimes) or [`mimetypes`](#rule-mimetypes) rules.

<a name="rule-file"></a>
#### Rule file
    
    file

The field under validation must be a successfully uploaded file.

<a name="rule-filled"></a>
#### Rule filled
    
    filled

The field under validation must not be empty when it is present.

<a name="rule-gt"></a>
#### Rule gt
    
    gt:_field_

The field under validation must be greater than the given _field_ or _value_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [`size`](#rule-size) rule.

<a name="rule-gte"></a>
#### Rule gte
    
    gte:_field_

The field under validation must be greater than or equal to the given _field_ or _value_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [`size`](#rule-size) rule.

<a name="rule-hex-color"></a>
#### Rule hex-color
    
    hex_color

The field under validation must contain a valid color value in [hexadecimal](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color) format.

<a name="rule-image"></a>
#### Rule image
    
    image

The file under validation must be an image (jpg, jpeg, png, bmp, gif or webp).

> [!WARNING]
> SVG is not accepted by `image` (nor by `File::image()`): an SVG file can contain scripts (`<script>`, `onload` attributes, `javascript:` links) that run when the file is opened from your domain. If you need SVG uploads, list it explicitly and serve the files safely:
>
>     'logo' => 'file|mimes:jpg,jpeg,png,gif,bmp,webp,svg',
>     // or
>     'logo' => [File::types(['jpg', 'png', 'webp', 'svg'])],
>
> - display uploaded SVGs only through `<img src="...">`, where browsers do not run scripts;
> - serve them with `Content-Security-Policy: script-src 'none'` or `Content-Disposition: attachment`, or from a separate domain without your cookies;
> - or sanitize them on upload with an SVG sanitizer library before storing them.
>
> Detecting scripts inside an SVG with your own checks is not reliable: an SVG can hide active content in many ways (entities, animations, external references).

<a name="rule-in"></a>
#### Rule in
    
    in:_foo_,_bar_,...

The field under validation must be included in the given list of values. Since this rule often requires you to `implode` an array, the `Rule::in` method may be used to fluently construct the rule:

    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($data, [
        'zones' => [
            'required',
            Rule::in(['first-zone', 'second-zone']),
        ],
    ]);

When the `in` rule is combined with the `array` rule, each value in the input array must be present within the list of values provided to the `in` rule. In the following example, the `LAS` airport code in the input array is invalid since it is not contained in the list of airports provided to the `in` rule:

    use MacropaySolutions\Kernel\Validation\Rule;

    $input = [
        'airports' => ['NYC', 'LAS'],
    ];

    validator()->make($input, [
        'airports' => [
            'required',
            'array',
        ],
        'airports.*' => Rule::in(['NYC', 'LIT']),
    ]);

<a name="rule-in-array"></a>
#### Rule in-array
    
    in_array:_anotherfield_.*

The field under validation must exist in _anotherfield_'s values.

<a name="rule-integer"></a>
#### Rule integer
    
    integer

The field under validation must be an integer.

> [!WARNING]  
> This validation rule does not verify that the input is of the "integer" variable type, only that the input is of a type accepted by PHP's `FILTER_VALIDATE_INT` rule. If you need to validate the input as being a number please use this rule in combination with [the `numeric` validation rule](#rule-numeric).

<a name="rule-ip"></a>
#### Rule ip
    
    ip

The field under validation must be an IP address.

<a name="ipv4"></a>
#### ipv4

The field under validation must be an IPv4 address.

<a name="ipv6"></a>
#### ipv6

The field under validation must be an IPv6 address.

<a name="rule-json"></a>
#### Rule json
    
    json

The field under validation must be a valid JSON string.

<a name="rule-lt"></a>
#### Rule lt
    
    lt:_field_

The field under validation must be less than the given _field_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [`size`](#rule-size) rule.

<a name="rule-lte"></a>
#### Rule lte
    
    lte:_field_

The field under validation must be less than or equal to the given _field_. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the [`size`](#rule-size) rule.

<a name="rule-lowercase"></a>
#### Rule lowercase
    
    lowercase

The field under validation must be lowercase.

<a name="rule-mac"></a>
#### Rule mac
    
    mac_address

The field under validation must be a MAC address.

<a name="rule-max"></a>
#### Rule max
    
    max:_value_

The field under validation must be less than or equal to a maximum _value_. Strings, numerics, arrays, and files are evaluated in the same fashion as the [`size`](#rule-size) rule.

<a name="rule-max-digits"></a>
#### Rule max-digits
    
    max_digits:_value_

The integer under validation must have a maximum length of _value_.

<a name="rule-mimetypes"></a>
#### Rule mimetypes
    
    mimetypes:_text/plain_,...

The file under validation must match one of the given MIME types:

    'video' => 'mimetypes:video/avi,video/mpeg,video/quicktime'

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

To determine the MIME type of the uploaded file, the file's contents will be read and the framework will attempt to guess the MIME type, which may be different from the client's provided MIME type.

<a name="rule-mimes"></a>
#### Rule mimes
    
    mimes:_foo_,_bar_,...

The file under validation must have a MIME type corresponding to one of the listed extensions:

    'photo' => 'mimes:jpg,bmp,png'

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

Even though you only need to specify the extensions, this rule actually validates the MIME type of the file by reading the file's contents and guessing its MIME type. A full listing of MIME types and their corresponding extensions may be found at the following location:

[https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types](https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types)

<a name="mime-types-and-extensions"></a>
#### MIME Types and Extensions

This validation rule does not verify agreement between the MIME type and the extension the user assigned to the file. For example, the `mimes:png` validation rule would consider a file containing valid PNG content to be a valid PNG image, even if the file is named `photo.txt`. If you would like to validate the user-assigned extension of the file, you may use the [`extensions`](#rule-extensions) rule.

<a name="rule-min"></a>
#### Rule min
    
    min:_value_

The field under validation must have a minimum _value_. Strings, numerics, arrays, and files are evaluated in the same fashion as the [`size`](#rule-size) rule.

<a name="rule-min-digits"></a>
#### Rule min-digits
    
    min_digits:_value_

The integer under validation must have a minimum length of _value_.

<a name="rule-multiple-of"></a>
#### Rule multiple-of
    
    multiple_of:_value_

The field under validation must be a multiple of _value_.

<a name="rule-missing"></a>
#### Rule missing
    
    missing

The field under validation must not be present in the input data.

<a name="rule-missing-if"></a>
#### Rule missing-if
    
    missing_if:_anotherfield_,_value_,...

The field under validation must not be present if the _anotherfield_ field is equal to any _value_.

<a name="rule-missing-unless"></a>
#### Rule missing-unless
    
    missing_unless:_anotherfield_,_value_

The field under validation must not be present unless the _anotherfield_ field is equal to any _value_.

<a name="rule-missing-with"></a>
#### Rule missing-with
    
    missing_with:_foo_,_bar_,...

The field under validation must not be present _only if_ any of the other specified fields are present.

<a name="rule-missing-with-all"></a>
#### Rule missing-with-all
    
    missing_with_all:_foo_,_bar_,...

The field under validation must not be present _only if_ all the other specified fields are present.

<a name="rule-not-in"></a>
#### Rule not-in
    
    not_in:_foo_,_bar_,...

The field under validation must not be included in the given list of values. The `Rule::notIn` method may be used to fluently construct the rule:

    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($data, [
        'toppings' => [
            'required',
            Rule::notIn(['sprinkles', 'cherries']),
        ],
    ]);

<a name="rule-not-regex"></a>
#### Rule not-regex
    
    not_regex:_pattern_

The field under validation must not match the given regular expression.

Internally, this rule uses the PHP `preg_match` function. The pattern specified should obey the same formatting required by `preg_match` and thus also include valid delimiters. For example: `'email' => 'not_regex:/^.+$/i'`.

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

> [!WARNING]  
> When using the `regex` / `not_regex` patterns, it may be necessary to specify your validation rules using an array instead of using `|` delimiters, especially if the regular expression contains a `|` character.

<a name="rule-nullable"></a>
#### Rule nullable
    
    nullable

The field under validation may be `null`.

<a name="rule-numeric"></a>
#### Rule numeric
    
    numeric

The field under validation must be [numeric](https://www.php.net/manual/en/function.is-numeric.php).

<a name="rule-present"></a>
#### Rule present
    
    present

The field under validation must exist in the input data.

<a name="rule-present-if"></a>
#### Rule present-if
    
    present_if:_anotherfield_,_value_,...

The field under validation must be present if the _anotherfield_ field is equal to any _value_.

<a name="rule-present-unless"></a>
#### Rule present-unless
    
    present_unless:_anotherfield_,_value_

The field under validation must be present unless the _anotherfield_ field is equal to any _value_.

<a name="rule-present-with"></a>
#### Rule present-with
    
    present_with:_foo_,_bar_,...

The field under validation must be present _only if_ any of the other specified fields are present.

<a name="rule-present-with-all"></a>
#### Rule present-with-all
    
    present_with_all:_foo_,_bar_,...

The field under validation must be present _only if_ all the other specified fields are present.

<a name="rule-prohibited"></a>
#### Rule prohibited
    
    prohibited

The field under validation must be missing or empty. A field is "empty" if it meets one of the following criteria:

<div class="content-list" markdown="1">

- The value is `null`.
- The value is an empty string.
- The value is an empty array or empty `Countable` object.
- The value is an uploaded file with an empty path.

</div>

<a name="rule-prohibited-if"></a>
#### Rule prohibited-if
    
    prohibited_if:_anotherfield_,_value_,...

The field under validation must be missing or empty if the _anotherfield_ field is equal to any _value_. A field is "empty" if it meets one of the following criteria:

<div class="content-list" markdown="1">

- The value is `null`.
- The value is an empty string.
- The value is an empty array or empty `Countable` object.
- The value is an uploaded file with an empty path.

</div>

If complex conditional prohibition logic is required, you may utilize the `Rule::prohibitedIf` method. This method accepts a boolean or a closure. When given a closure, the closure should return `true` or `false` to indicate if the field under validation should be prohibited:

    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($request->all(), [
        'role_id' => Rule::prohibitedIf($request->user()->is_admin),
    ]);

    validator()->make($request->all(), [
        'role_id' => Rule::prohibitedIf(fn () => $request->user()->is_admin),
    ]);

<a name="rule-prohibited-unless"></a>
#### Rule prohibited-unless
    
    prohibited_unless:_anotherfield_,_value_,...

The field under validation must be missing or empty unless the _anotherfield_ field is equal to any _value_. A field is "empty" if it meets one of the following criteria:

<div class="content-list" markdown="1">

- The value is `null`.
- The value is an empty string.
- The value is an empty array or empty `Countable` object.
- The value is an uploaded file with an empty path.

</div>

<a name="rule-prohibits"></a>
#### Rule prohibits
    
    prohibits:_anotherfield_,...

If the field under validation is not missing or empty, all fields in _anotherfield_ must be missing or empty. A field is "empty" if it meets one of the following criteria:

<div class="content-list" markdown="1">

- The value is `null`.
- The value is an empty string.
- The value is an empty array or empty `Countable` object.
- The value is an uploaded file with an empty path.

</div>

<a name="rule-regex"></a>
#### Rule regex
    
    regex:_pattern_

The field under validation must match the given regular expression.

Internally, this rule uses the PHP `preg_match` function. The pattern specified should obey the same formatting required by `preg_match` and thus also include valid delimiters. For example: `'email' => 'regex:/^.+@.+$/i'`.

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

> [!WARNING]  
> When using the `regex` / `not_regex` patterns, it may be necessary to specify rules in an array instead of using `|` delimiters, especially if the regular expression contains a `|` character.

<a name="rule-required"></a>
#### Rule required
    
    required

The field under validation must be present in the input data and not empty. A field is "empty" if it meets one of the following criteria:

<div class="content-list" markdown="1">

- The value is `null`.
- The value is an empty string.
- The value is an empty array or empty `Countable` object.
- The value is an uploaded file with no path.

</div>

<a name="rule-required-if"></a>
#### Rule required-if
    
    required_if:_anotherfield_,_value_,...

The field under validation must be present and not empty if the _anotherfield_ field is equal to any _value_.

If you would like to construct a more complex condition for the `required_if` rule, you may use the `Rule::requiredIf` method. This method accepts a boolean or a closure. When passed a closure, the closure should return `true` or `false` to indicate if the field under validation is required:

    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($request->all(), [
        'role_id' => Rule::requiredIf($request->user()->is_admin),
    ]);

    validator()->make($request->all(), [
        'role_id' => Rule::requiredIf(fn () => $request->user()->is_admin),
    ]);

<a name="rule-required-if-accepted"></a>
#### Rule required-if-accepted
    
    required_if_accepted:_anotherfield_,...

The field under validation must be present and not empty if the _anotherfield_ field is equal to `"yes"`, `"on"`, `1`, `"1"`, `true`, or `"true"`.

<a name="rule-required-unless"></a>
#### Rule required-unless
    
    required_unless:_anotherfield_,_value_,...

The field under validation must be present and not empty unless the _anotherfield_ field is equal to any _value_. This also means _anotherfield_ must be present in the request data unless _value_ is `null`. If _value_ is `null` (`required_unless:name,null`), the field under validation will be required unless the comparison field is `null` or the comparison field is missing from the request data.

<a name="rule-required-with"></a>
#### Rule required-with
    
    required_with:_foo_,_bar_,...

The field under validation must be present and not empty _only if_ any of the other specified fields are present and not empty.

<a name="rule-required-with-all"></a>
#### Rule required-with-all
    
    required_with_all:_foo_,_bar_,...

The field under validation must be present and not empty _only if_ all the other specified fields are present and not empty.

<a name="rule-required-without"></a>
#### Rule required-without
    
    required_without:_foo_,_bar_,...

The field under validation must be present and not empty _only when_ any of the other specified fields are empty or not present.

<a name="rule-required-without-all"></a>
#### Rule required-without-all
    
    required_without_all:_foo_,_bar_,...

The field under validation must be present and not empty _only when_ all the other specified fields are empty or not present.

<a name="rule-required-array-keys"></a>
#### Rule required-array-keys
    
    required_array_keys:_foo_,_bar_,...

The field under validation must be an array and must contain at least the specified keys.

<a name="rule-same"></a>
#### Rule same
    
    same:_field_

The given _field_ must match the field under validation.

<a name="rule-size"></a>
#### Rule size
    
    size:_value_

The field under validation must have a size matching the given _value_. For string data, _value_ corresponds to the number of characters. For numeric data, _value_ corresponds to a given integer value (the attribute must also have the `numeric` or `integer` rule). For an array, _size_ corresponds to the `count` of the array. For files, _size_ corresponds to the file size in kilobytes. Let's look at some examples:

    // Validate that a string is exactly 12 characters long...
    'title' => 'size:12';

    // Validate that a provided integer equals 10...
    'seats' => 'integer|size:10';

    // Validate that an array has exactly 5 elements...
    'tags' => 'array|size:5';

    // Validate that an uploaded file is exactly 512 kilobytes...
    'image' => 'file|size:512';

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-starts-with"></a>
#### Rule starts-with
    
    starts_with:_foo_,_bar_,...

The field under validation must start with one of the given values.

<a name="rule-string"></a>
#### Rule string
    
    string

The field under validation must be a string. If you would like to allow the field to also be `null`, you should assign the `nullable` rule to the field.

<a name="rule-timezone"></a>
#### Rule timezone
    
    timezone

The field under validation must be a valid timezone identifier according to the `DateTimeZone::listIdentifiers` method.

The arguments [accepted by the `DateTimeZone::listIdentifiers` method](https://www.php.net/manual/en/datetimezone.listidentifiers.php) may also be provided to this validation rule:

    'timezone' => 'required|timezone:all';

    'timezone' => 'required|timezone:Africa';

    'timezone' => 'required|timezone:per_country,US';

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-unique"></a>
#### Rule unique
    
    unique:_table_,_column_

> [!WARNING]  
> **Security Restriction:** For security reasons, the `unique` rule strictly accepts a maximum of two string parameters (`table` and `column`). Attempting to pass an ignored ID or additional query conditions via comma-separated string parameters will instantly trigger a `RuntimeException`. All exclusions and query constraints must be applied fluently using the `Rule::unique` object method.

The field under validation must not exist within the given database table.

**Specifying a Custom Table / Column Name:**

Instead of specifying the table name directly, you may specify the Obvious model which should be used to determine the table name:

    'email' => 'unique:App\Models\User,email_address'

The `column` option may be used to specify the field's corresponding database column. If the `column` option is not specified, the name of the field under validation will be used.

    'email' => 'unique:users,email_address'

**Specifying a Custom Database Connection**

Occasionally, you may need to set a custom connection for database queries made by the Validator. To accomplish this, you may prepend the connection name to the table name:

    'email' => 'unique:connection.users,email_address'

**Forcing a Unique Rule to Ignore a Given ID:**

Sometimes, you may wish to ignore a given ID during unique validation. For example, consider an "update profile" screen that includes the user's name, email address, and location. You will probably want to verify that the email address is unique. However, if the user only changes the name field and not the email field, you do not want a validation error to be thrown because the user is already the owner of the email address in question.

To instruct the validator to ignore the user's ID, we'll use the `Rule` class to fluently define the rule. In this example, we'll also specify the validation rules as an array instead of using the `|` character to delimit the rules:

    use MacropaySolutions\Kernel\Validation\Rule;

    validator()->make($data, [
        'email' => [
            'required',
            Rule::unique('users')->ignore($user->id),
        ],
    ]);

> [!WARNING]  
> You should never pass any user controlled request input into the `ignore` method. Instead, you should only pass a system generated unique ID such as an auto-incrementing ID or UUID from an Obvious model instance. Otherwise, your application will be vulnerable to an SQL injection attack.

Instead of passing the model key's value to the `ignore` method, you may also pass the entire model instance. Framework will automatically extract the key from the model:

    Rule::unique('users')->ignore($user)

If your table uses a primary key column name other than `id`, you may specify the name of the column when calling the `ignore` method:

    Rule::unique('users')->ignore($user->id, 'user_id')

By default, the `unique` rule will check the uniqueness of the column matching the name of the attribute being validated. However, you may pass a different column name as the second argument to the `unique` method:

    Rule::unique('users', 'email_address')->ignore($user->id)

**Adding Additional Where Clauses:**

You may specify additional query conditions by customizing the query using the `where` method. For example, let's add a query condition that scopes the query to only search records that have an `account_id` column value of `1`:

    'email' => Rule::unique('users')->where(fn (Builder $query) => $query->where('account_id', 1))

<a name="rule-uppercase"></a>
#### Rule uppercase
    
    uppercase

The field under validation must be uppercase.

<a name="rule-url"></a>
#### Rule url
    
    url

The field under validation must be a valid URL.

If you would like to specify the URL protocols that should be considered valid, you may pass the protocols as validation rule parameters:

```php
'url' => 'url:http,https',

'game' => 'url:minecraft,steam',
```

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

<a name="rule-ulid"></a>
#### Rule ulid
    
    ulid

The field under validation must be a valid [Universally Unique Lexicographically Sortable Identifier](https://github.com/ulid/spec) (ULID).

> [!WARNING]
> This rule needs the `symfony/uid` package (`composer require symfony/uid`), which the kernel only suggests. Without it, every value fails the rule.

<a name="rule-uuid"></a>
#### Rule uuid
    
    uuid

The field under validation must be a valid RFC 4122 (version 1, 3, 4, or 5) universally unique identifier (UUID).

<a name="conditionally-adding-rules"></a>
## Conditionally Adding Rules

<a name="skipping-validation-when-fields-have-certain-values"></a>
#### Skipping Validation When Fields Have Certain Values

You may occasionally wish to not validate a given field if another field has a given value. You may accomplish this using the `exclude_if` validation rule. In this example, the `appointment_date` and `doctor_name` fields will not be validated if the `has_appointment` field has a value of `false`:

    $validator = validator()->make($data, [
        'has_appointment' => 'required|boolean',
        'appointment_date' => 'exclude_if:has_appointment,false|required|date',
        'doctor_name' => 'exclude_if:has_appointment,false|required|string',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

Alternatively, you may use the `exclude_unless` rule to not validate a given field unless another field has a given value:

    $validator = validator()->make($data, [
        'has_appointment' => 'required|boolean',
        'appointment_date' => 'exclude_unless:has_appointment,true|required|date',
        'doctor_name' => 'exclude_unless:has_appointment,true|required|string',
    ]);

<a name="validating-when-present"></a>
#### Validating When Present

In some situations, you may wish to run validation checks against a field **only** if that field is present in the data being validated. To quickly accomplish this, add the `sometimes` rule to your rule list:

    $v = validator()->make($data, [
        'email' => 'sometimes|required|email',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

In the example above, the `email` field will only be validated if it is present in the `$data` array.

> [!NOTE]  
> If you are attempting to validate a field that should always be present but may be empty, check out [this note on optional fields](#a-note-on-optional-fields).

<a name="complex-conditional-validation"></a>
#### Complex Conditional Validation

Sometimes you may wish to add validation rules based on more complex conditional logic. For example, you may wish to require a given field only if another field has a greater value than 100. Or, you may need two fields to have a given value only when another field is present. Adding these validation rules doesn't have to be a pain. First, create a `Validator` instance with your _static rules_ that never change:

    $validator = validator()->make($request->all(), [
        'email' => 'required|email',
        'games' => 'required|numeric',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

Let's assume our web application is for game collectors. If a game collector registers with our application and they own more than 100 games, we want them to explain why they own so many games. For example, perhaps they run a game resale shop, or maybe they just enjoy collecting games. To conditionally add this requirement, we can use the `sometimes` method on the `Validator` instance.

    use MacropaySolutions\Kernel\Support\Fluent;

    $validator->sometimes('reason', 'required|max:500', function (Fluent $input) {
        return $input->games >= 100;
    });

The first argument passed to the `sometimes` method is the name of the field we are conditionally validating. The second argument is a list of the rules we want to add. If the closure passed as the third argument returns `true`, the rules will be added. This method makes it a breeze to build complex conditional validations. You may even add conditional validations for several fields at once:

    $validator->sometimes(['reason', 'cost'], 'required', function (Fluent $input) {
        return $input->games >= 100;
    });

> [!NOTE]  
> The `$input` parameter passed to your closure will be an instance of `MacropaySolutions\Kernel\Support\Fluent` and may be used to access your input and files under validation.

<a name="complex-conditional-array-validation"></a>
#### Complex Conditional Array Validation

Sometimes you may want to validate a field based on another field in the same nested array whose index you do not know. In these situations, you may allow your closure to receive a second argument which will be the current individual item in the array being validated:

    $input = [
        'channels' => [
            [
                'type' => 'email',
                'address' => 'abigail@example.com',
            ],
            [
                'type' => 'url',
                'address' => 'https://example.com',
            ],
        ],
    ];

    $validator->sometimes('channels.*.address', 'email', function (Fluent $input, Fluent $item) {
        return $item->type === 'email';
    });

    $validator->sometimes('channels.*.address', 'url', function (Fluent $input, Fluent $item) {
        return $item->type !== 'email';
    });

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

Like the `$input` parameter passed to the closure, the `$item` parameter is an instance of `MacropaySolutions\Kernel\Support\Fluent` when the attribute data is an array; otherwise, it is a string.

<a name="validating-arrays"></a>
## Validating Arrays

As discussed in the [`array` validation rule documentation](#rule-array), the `array` rule accepts a list of allowed array keys. If any additional keys are present within the array, validation will fail:

    $input = [
        'user' => [
            'name' => 'Surname Name',
            'username' => 'surnamename',
            'admin' => true,
        ],
    ];

    validator()->make($input, [
        'user' => 'array:name,username',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

In general, you should always specify the array keys that are allowed to be present within your array. Otherwise, the validator's `validate` and `validated` methods will return all the validated data, including the array and all of its keys, even if those keys were not validated by other nested array validation rules.

<a name="validating-nested-array-input"></a>
### Validating Nested Array Input

Validating nested array based form input fields doesn't have to be a pain. You may use "dot notation" to validate attributes within an array. For example, if the incoming HTTP request contains a `photos[profile]` field, you may validate it like so:

    $validator = validator()->make($request->all(), [
        'photos.profile' => 'required|image',
    ]);

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

You may also validate each element of an array. For example, to validate that each email in a given array input field is unique, you may do the following:

    $validator = validator()->make($request->all(), [
        'person.*.email' => 'email|unique:users',
        'person.*.first_name' => 'required_with:person.*.last_name',
    ]);

Likewise, you may use the `*` character when specifying [custom validation messages in your language files](#custom-messages-for-specific-attributes), making it a breeze to use a single validation message for array based fields:

    'custom' => [
        'person.*.email' => [
            'unique' => 'Each person must have a unique email address',
        ]
    ],

<a name="accessing-nested-array-data"></a>
#### Accessing Nested Array Data

Sometimes you may need to access the value for a given nested array element when assigning validation rules to the attribute. You may accomplish this using the `Rule::forEach` method. The `forEach` method accepts a closure that will be invoked for each iteration of the array attribute under validation and will receive the attribute's value and explicit, fully-expanded attribute name. The closure should return an array of rules to assign to the array element:

    use App\Models\Company;
    use App\Rules\HasPermission;
    use MacropaySolutions\Kernel\Validation\Rule;

    $validator = validator()->make($request->all(), [
        'companies.*.id' => Rule::forEach(function (string|null $value, string $attribute) {
            return [
                Rule::exists(Company::class, 'id'),
                new HasPermission('manage-company', $value),
            ];
        }),
    ]);

<a name="error-message-indexes-and-positions"></a>
### Error Message Indexes and Positions

When validating arrays, you may want to reference the index or position of a particular item that failed validation within the error message displayed by your application. To accomplish this, you may include the `:index` (starts from `0`) and `:position` (starts from `1`) placeholders within your [custom validation message](#customizing-the-error-messages-2):

    $input = [
        'photos' => [
            [
                'name' => 'BeachVacation.jpg',
                'description' => 'A photo of my beach vacation!',
            ],
            [
                'name' => 'GrandCanyon.jpg',
                'description' => '',
            ],
        ],
    ];

    validator()->validate($input, [
        'photos.*.description' => 'required',
    ], [
        'photos.*.description.required' => 'Please describe photo #:position.',
    ]);

Given the example above, validation will fail and the user will be presented with the following error of _"Please describe photo #2."_

If necessary, you may reference more deeply nested indexes and positions via `second-index`, `second-position`, `third-index`, `third-position`, etc.

    'photos.*.attributes.*.string' => 'Invalid attribute for photo #:second-position.',

<a name="validating-files"></a>
## Validating Files

Framework provides a variety of validation rules that may be used to validate uploaded files, such as `mimes`, `image`, `min`, and `max`. While you are free to specify these rules individually when validating files, Framework also offers a fluent file validation rule builder that you may find convenient:

    use MacropaySolutions\Kernel\Validation\Rules\File;

    validator()->validate($input, [
        'attachment' => [
            'required',
            File::types(['mp3', 'wav'])
                ->min(1024)
                ->max(12 * 1024),
        ],
    ]);

If your application accepts images uploaded by your users, you may use the `File` rule's `image` constructor method to indicate that the uploaded file should be an image. In addition, the `dimensions` rule may be used to limit the dimensions of the image:

    use MacropaySolutions\Kernel\Validation\Rule;
    use MacropaySolutions\Kernel\Validation\Rules\File;

    validator()->validate($input, [
        'photo' => [
            'required',
            File::image()
                ->min(1024)
                ->max(12 * 1024)
                ->dimensions(Rule::dimensions()->maxWidth(1000)->maxHeight(500)),
        ],
    ]);

> [!NOTE]  
> More information regarding validating image dimensions may be found in the [dimension rule documentation](#rule-dimensions).

<a name="validating-files-file-sizes"></a>
#### File Sizes

For convenience, minimum and maximum file sizes may be specified as a string with a suffix indicating the file size units. The `kb`, `mb`, `gb`, and `tb` suffixes are supported:

```php
File::image()
    ->min('1kb')
    ->max('10mb')
```

<a name="validating-files-file-types"></a>
#### File Types

Even though you only need to specify the extensions when invoking the `types` method, this method actually validates the MIME type of the file by reading the file's contents and guessing its MIME type. A full listing of MIME types and their corresponding extensions may be found at the following location:

[https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types](https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types)

<a name="validating-passwords"></a>
## Validating Passwords

To ensure that passwords have an adequate level of complexity, you may use Framework's `Password` rule object:

    use MacropaySolutions\Kernel\Validation\Rules\Password;

    $validator = validator()->make($request->all(), [
        'password' => ['required', 'confirmed', Password::min(8)],
    ]);

The `Password` rule object allows you to easily customize the password complexity requirements for your application, such as specifying that passwords require at least one letter, number, symbol, or characters with mixed casing:

    // Require at least 8 characters...
    Password::min(8)

    // Require at least one letter...
    Password::min(8)->letters()

    // Require at least one uppercase and one lowercase letter...
    Password::min(8)->mixedCase()

    // Require at least one number...
    Password::min(8)->numbers()

    // Require at least one symbol...
    Password::min(8)->symbols()

In addition, you may ensure that a password has not been compromised in a public password data breach leak using the `uncompromised` method:

    Password::min(8)->uncompromised()

Internally, the `Password` rule object uses the [k-Anonymity](https://en.wikipedia.org/wiki/K-anonymity) model to determine if a password has been leaked via the [haveibeenpwned.com](https://haveibeenpwned.com) service without sacrificing the user's privacy or security.

By default, if a password appears at least once in a data leak, it will be considered compromised. You can customize this threshold using the first argument of the `uncompromised` method:

    // Ensure the password appears less than 3 times in the same data leak...
    Password::min(8)->uncompromised(3);

Of course, you may chain all the methods in the examples above:

    Password::min(8)
        ->letters()
        ->mixedCase()
        ->numbers()
        ->symbols()
        ->uncompromised()

<a name="configuring-the-uncompromised-timeout"></a>
#### Configuring the Uncompromised Timeout

Under the hood, the `uncompromised` validation rule makes an HTTP request to the haveibeenpwned.com API. By default, this request has a 30-second timeout.

Unlike other frameworks where changing this timeout requires rewriting complex container bindings in a Service Provider, PHP-Framework's container natively supports parameter injection. You can easily resolve the verifier with a custom timeout (in seconds) directly on the fly:

    use MacropaySolutions\Kernel\Contracts\Validation\UncompromisedVerifier;

    $verifier = app()->make(UncompromisedVerifier::class, ['timeout' => 5]);

<a name="defining-default-password-rules"></a>
#### Defining Default Password Rules

You may find it convenient to specify the default validation rules for passwords in a single location of your application. You can easily accomplish this using the `Password::defaults` method, which accepts a closure. The closure given to the `defaults` method should return the default configuration of the Password rule. Typically, the `defaults` rule should be called within the `boot` method of one of your application's service providers:

```php
use MacropaySolutions\Kernel\Validation\Rules\Password;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Password::defaults(function () {
        $rule = Password::min(8);

        return $this->app->isProduction()
                    ? $rule->mixedCase()->uncompromised()
                    : $rule;
    });
}
```

Then, when you would like to apply the default rules to a particular password undergoing validation, you may invoke the `defaults` method with no arguments:

    'password' => ['required', Password::defaults()],

Occasionally, you may want to attach additional validation rules to your default password validation rules. You may use the `rules` method to accomplish this:

    use App\Rules\ZxcvbnRule;

    Password::defaults(function () {
        $rule = Password::min(8)->rules([new ZxcvbnRule]);

        // ...
    });

<a name="custom-validation-rules"></a>
## Custom Validation Rules

<a name="using-rule-objects"></a>
### Using Rule Objects

Framework provides a variety of helpful validation rules; however, you may wish to specify some of your own. One method of registering custom validation rules is using rule objects. To generate a new rule object, you may use the `make:rule` Run command. Let's use this command to generate a rule that verifies a string is uppercase. Framework will place the new rule in the `app/Rules` directory. If this directory does not exist, Framework will create it when you execute the Run command to create your rule:

```shell
php run make:rule Uppercase
```

Once the rule has been created, we are ready to define its behavior. A rule object contains a single method: `validate`. This method receives the attribute name, its value, and a callback that should be invoked on failure with the validation error message:

    <?php

    namespace App\Rules;

    use Closure;
    use MacropaySolutions\Kernel\Contracts\Validation\ValidationRule;

    class Uppercase implements ValidationRule
    {
        /**
         * Run the validation rule.
         */
        public function validate(string $attribute, mixed $value, Closure $fail): void
        {
            if (strtoupper($value) !== $value) {
                $fail('The :attribute must be uppercase.');
            }
        }
    }

Once the rule has been defined, you may attach it to a validator by passing an instance of the rule object with your other validation rules:

    use App\Rules\Uppercase;

    $this->validate($request, [
        'name' => ['required', 'string', new Uppercase],
    ]);

#### Translating Validation Messages

Instead of providing a literal error message to the `$fail` closure, you may also provide a [translation string key](/localization) and instruct Framework to translate the error message:

    if (strtoupper($value) !== $value) {
        $fail('validation.uppercase')->translate();
    }

If necessary, you may provide placeholder replacements and the preferred language as the first and second arguments to the `translate` method:

    $fail('validation.location')->translate([
        'value' => $this->value,
    ], 'fr')

#### Accessing Additional Data

If your custom validation rule class needs to access all the other data undergoing validation, your rule class may implement the `MacropaySolutions\Kernel\Contracts\Validation\DataAwareRule` interface. This interface requires your class to define a `setData` method. This method will automatically be invoked by Framework (before validation proceeds) with all the data under validation:

    <?php

    namespace App\Rules;

    use MacropaySolutions\Kernel\Contracts\Validation\DataAwareRule;
    use MacropaySolutions\Kernel\Contracts\Validation\ValidationRule;

    class Uppercase implements DataAwareRule, ValidationRule
    {
        /**
         * All the data under validation.
         *
         * @var array<string, mixed>
         */
        protected $data = [];

        // ...

        /**
         * Set the data under validation.
         *
         * @param  array<string, mixed>  $data
         */
        public function setData(array $data): static
        {
            $this->data = $data;

            return $this;
        }
    }

Or, if your validation rule requires access to the validator instance performing the validation, you may implement the `ValidatorAwareRule` interface:

    <?php

    namespace App\Rules;

    use MacropaySolutions\Kernel\Contracts\Validation\ValidationRule;
    use MacropaySolutions\Kernel\Contracts\Validation\ValidatorAwareRule;
    use MacropaySolutions\Kernel\Validation\Validator;

    class Uppercase implements ValidationRule, ValidatorAwareRule
    {
        /**
         * The validator instance.
         *
         * @var \MacropaySolutions\Kernel\Validation\Validator
         */
        protected $validator;

        // ...

        /**
         * Set the current validator.
         */
        public function setValidator(Validator $validator): static
        {
            $this->validator = $validator;

            return $this;
        }
    }

<a name="using-closures"></a>
### Using Closures

If you only need the functionality of a custom rule once throughout your application, you may use a closure instead of a rule object. The closure receives the attribute's name, the attribute's value, and a `$fail` callback that should be called if validation fails:

    use Closure;

    $validator = validator()->make($request->all(), [
        'title' => [
            'required',
            'max:255',
            function (string $attribute, mixed $value, Closure $fail) {
                if ($value === 'foo') {
                    $fail("The {$attribute} is invalid.");
                }
            },
        ],
    ]);

<a name="implicit-rules"></a>
### Implicit Rules

By default, when an attribute being validated is not present ~~or contains an empty string~~, normal validation rules, including custom rules, are not run. For example, the [`unique`](#rule-unique) rule will ~~not~~ be run against an empty string:

    $rules = ['name' => 'unique:users,name'];

    $input = ['name' => ''];

    validator()->make($input, $rules)->passes(); // false

> [!WARNING]
> Never concatenate user-controlled input into a rule string. See [rule string injection](#rule-string-injection).

~~For a custom rule to run even when an attribute is empty, the rule must imply that the attribute is required.~~ To quickly generate a new implicit rule object, you may use the `make:rule` Run command with the `--implicit` option:

```shell
php run make:rule Uppercase --implicit
```

> [!WARNING]  
> An "implicit" rule only _implies_ that the attribute is required. Whether it actually invalidates a missing or empty attribute is up to you.
>
> PHP-Kernel validates the present field even if empty or null!


> [!NOTE]
> Implicit Behavior of Type Rules

> While not strictly "Implicit", `Numeric`, `Array`, `Boolean`, `String`, `Integer`, `File`, `Image`, `Enum` and `Decimal` rules are treated with the same priority as implicit rules regarding the validation lifecycle. Once one of these core type expectations fails, the validator considers the attribute's state "unusable" and halts further validation for that specific field. That is why you should always precede rules that need a certain type with one of the above rules.
> Furthermore, any rule that throws a Throwable will trigger an automatic Bail, isolating the failure to prevent system-wide crashes.
