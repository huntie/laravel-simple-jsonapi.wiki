### Requirements

To install this package you will need:

- Laravel 5.4.0+
- PHP 7.0.0+

All future changes made to the current major release will maintain compatibility with these versions.

### Install

Include the latest release in your project using [Composer](https://getcomposer.org/).

    $ composer require huntie/laravel-simple-jsonapi

#### Laravel 5.4 only

Add a reference to `JsonApiServiceProvider` under the `providers` array in `config/app.php`. This is discovered automatically in Laravel 5.5 and above.

```php
Huntie\JsonApi\Providers\JsonApiServiceProvider::class
```

#### Configuration file

Optionally, run the following Artisan command to publish a local configuration file at `config/jsonapi.php`.

    $ php artisan vendor:publish --provider="Huntie\JsonApi\Providers\JsonApiServiceProvider"

[Configuration →](./Configuration)