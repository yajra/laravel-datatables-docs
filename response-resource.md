---
title: Resource Response
description: Pass a Laravel API resource collection to DataTables and use the current request when transforming each row.
---

# Resource Response

Use `DataTables::resource()` for a Laravel resource collection. The resource engine converts the collection to rows in memory. For large datasets, use the [Eloquent engine](/docs/{{package}}/{{version}}/engine-eloquent) to filter and paginate in SQL.

<a name="basic"></a>
## Basic Usage

```php
use App\Http\Resources\UserResource;
use App\Models\User;
use Yajra\DataTables\Facades\DataTables;

$users = User::query()->select('id', 'name', 'email')->orderBy('id')->limit(100)->get();

return DataTables::resource(UserResource::collection($users))->toJson();
```

The source here contains at most 100 users. The response counts refer to that collection.

<a name="using-with-api-resources"></a>
## Using with API Resources

Since core 13.1.4, the engine passes the current HTTP request to the resource collection. For example, this resource includes the email address only for the signed-in user's own row.

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $request->user()?->is($this->resource) ? $this->email : null,
        ];
    }
}
```

<a name="example-response"></a>
## Example Response

For a guest request with one matching row, the email is `null`.

```json
{
    "draw": 1,
    "recordsTotal": 1,
    "recordsFiltered": 1,
    "data": [
        { "id": 7, "name": "Ada", "email": null }
    ]
}
```

<a name="see-also"></a>
## See Also

- [Collection Engine](/docs/{{package}}/{{version}}/engine-collection)
- [Fractal Transformer](/docs/{{package}}/{{version}}/response-fractal)
