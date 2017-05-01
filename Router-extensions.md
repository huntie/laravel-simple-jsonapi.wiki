**laravel-simple-jsonapi** provides an optional extended `Router` which makes it easier to register JSON API resource routes within your application.

### Features

The extended router is identical to the base Laravel router, but adds two new specialised helper methods: `jsonApiResource()` and `jsonApiResources()`.

`routes/api.php`

```php
/*
 * Actions for post records.
 */
Route::jsonApiResource('posts', 'PostController', [
    'except' => ['destroy'],
    'relationships' => [
        'author',
        'comments' => ['show', 'update'],
    ],
]);
```

This route definition provides several advantages over `Route::resource()`:

- The default resource actions generated no longer include `create` and `edit` endpoints, which were not by default appropriate for APIs. This means that you can likely omit defining `'only'` in several cases where you may have before.
- Resource relationship endpoints can be very easily defined. The single named relation entry above will create a `GET` endpoint at `/posts/{post}/relationships/author`, whereas `/posts/{post}/relationships/comments` will match `POST`/`PATCH` as well. Previously, it was possible only to define these endpoints separately.
- The route parameter identifier will default to `camelCase` naming for implicitly bound models.

### Enable

1.  Add a reference to `RoutingServiceProvider` under the `providers` array in `config/app.php` before your application providers.

    ```php
    Huntie\JsonApi\Providers\RoutingServiceProvider::class
    ```

2.  Include `Huntie\JsonApi\Routing\KernelRouterAssociation` in your application's Kernel, found at `app/Http/Kernel.php`.

    ```php
    namespace App\Http;

    use Illuminate\Foundation\Http\Kernel as HttpKernel;
    use Huntie\JsonApi\Routing\KernelRouterAssociation;

    class Kernel extends HttpKernel
    {
        use KernelRouterAssociation;
    ```

    > #### What this does
    > The new provider sets up an instance of the the package `Router` to be provided by the service container everywhere in your main application code. However, in the base `Kernel` class only, the default router is hardcoded. The `KernelRouterAssociation` trait overrides the `dispatchToRouter` method to ensure the package version is used.