### Package options

The package provides a number of global options that you may wish to configure. These can be set in `config/jsonapi.php` and will be referenced globally under the `jsonapi` prefix.

#### `model_namespace` (string)

The full namespace containing the application's models. Used when inferring the primary resource model in `JsonApiController`, which can also be set manually through the `$model` property. Defaults to the application namespace, but you may wish to specify something like `App\Models`.

#### `include_version` (bool)

Set whether the implemented JSON API version should be included in a `jsonapi` object in the top-level document for each response. Defaults to `false`.

#### `enable_included_resources` (bool)

Set whether index and show endpoints for resources should support including related records when the `included` parameter is sent in a request. A whitelist of enabled relations can be set per-model by implementing `\Huntie\JsonApi\Contracts\Model\IncludesRelatedResources`. Defaults to `true`.

#### `pagination_method` (string)

Set the pagination strategy used when returning resource collections. Supported values are `'page-based'` (default) and `'offset-based'`.

[Basic usage →](./Basic-usage)