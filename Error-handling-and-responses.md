There are a number of contexts where you may return error responses as formatted JSON API Error Objects.

## Form validation

Creating a [Form Request validation class](https://laravel.com/docs/5.4/validation#form-request-validation) that extends `JsonApiRequest` will format any validation errors appropriately when a validation error occurs.

```php
<?php

namespace App\Http\Requests\User;

use Huntie\JsonApi\Http\Requests\UpdateResourceRequest;

class UpdateUserRequest extends UpdateResourceRequest
{
    /**
     * Determine if the user is authorized to make this request.
     *
     * @return bool
     */
    public function authorize()
    {
        return $this->user()->can('update', $this->route('user'));
    }

    /**
     * Get the validation rules that apply to the request.
     *
     * @return array
     */
    public function rules()
    {
        return [
            'data.type' => 'required|in:users',
            'data.attributes.name' => 'required|max:255',
            'data.attributes.email' => 'required|email|unique:users,email',
            'data.attributes.password' => 'required|min:6',
        ];
    }
}
```

The validation rules are applied by type-hinting the request class in your controller method and then calling the associated parent action.

```php
    /**
     * Update a specified user.
     *
     * @param UpdateUserRequest $request
     * @param User              $user
     *
     * @return JsonApiResponse
     */
    public function update(UpdateUserRequest $request, User $user)
    {
        return $this->updateAction($request, $user);
    }
```

A subsequent POST request to `/users/{user}` with multiple validation errors will return a validation error response with pointers to each invalid attribute.

    HTTP/1.1 422 Unprocessable Entity
    Content-Type: application/vnd.api+json

```json
{
    "errors": [
        {
            "source": { "pointer": "data/attributes/name" },
            "title": "Invalid attribute",
            "detail": "The name field is required."
        },
        {
            "source": { "pointer": "data/attributes/password" },
            "title": "Invalid attribute",
            "detail": "The password must be at least 6 characters."
        }
    ]
}
```

### Built-in specialised request classes

The following base JSON API request classes contain sets of default validation rules, and are applied by default for the corresponding request action when using `JsonApiControllerActions`. Extend these similarly to the example above to add additional rules relevant to your resources.

- `Huntie\JsonApi\Http\Requests\ListResourceRequest`
- `Huntie\JsonApi\Http\Requests\StoreResourceRequest`
- `Huntie\JsonApi\Http\Requests\ShowResourceRequest`
- `Huntie\JsonApi\Http\Requests\UpdateResourceRequest`
- `Huntie\JsonApi\Http\Requests\DestroyResourceRequest`
- `Huntie\JsonApi\Http\Requests\ShowRelationshipRequest`