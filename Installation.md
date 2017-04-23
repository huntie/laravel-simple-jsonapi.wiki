### Requirements

To install this package you will need:

- Laravel 5.4.0+
- PHP 7.0.0+

All future changes made to the current major release will maintain compatibility with these versions.

### Install

1.  Include the latest release in your project using [Composer](https://getcomposer.org/).

        $ composer require huntie/laravel-simple-jsonapi

2.  Add a reference to `JsonApiServiceProvider` under the `providers` array in `config/app.php`.

    ```php
    Huntie\JsonApi\JsonApiServiceProvider::class
    ```

3.  Optionally, run the following Artisan command to publish a local configuration file at `config/jsonapi.php`.

        $ php artisan vendor:publish

    You may wish to only publish files from this package by adding `--provider="Huntie\JsonApi\JsonApiServiceProvider"`.

[Configuration →](./Configuration)