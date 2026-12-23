---
title: Skip Paging
description: Choose between normal paging, a per-request page size override and an unpaginated DataTables response.
---

# Skip Paging

Use `skipPaging()` when the server should return every filtered row. A client setting such as `paging: false` only controls the browser. The server still applies its [maximum page size](/docs/{{package}}/{{version}}/general-settings#max-length).

<a name="php"></a>
## Using PHP

On a small, bounded dataset you can skip the paging step entirely. Filtering and ordering still run.

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;
use Yajra\DataTables\Facades\DataTables;

Route::get('user-data', function () {
    return DataTables::eloquent(User::query())
        ->skipPaging()
        ->toJson();
});
```

<a name="ignore-max-length"></a>
## Ignore the Page Size Limit

`ignoreMaxLength()` removes the cap for the current DataTables request. If a client asks for 25 rows, it still gets a page of 25. With `start=0` and `length=-1` it can receive all matching rows.

```php
use App\Models\User;
use Yajra\DataTables\Facades\DataTables;

return DataTables::eloquent(User::query())
    ->ignoreMaxLength()
    ->toJson();
```

The request object is shared by tables processed during the same Laravel request. Calling `ignoreMaxLength()` affects that object until the request ends. Use this only where the server permits an unrestricted response.

<a name="javascript"></a>
## Using JavaScript

After enabling `skipPaging()` on the server, hide the pagination controls in the browser.

```javascript
new DataTable('#users-table', {
    serverSide: true,
    processing: true,
    ajax: '/user-data',
    paging: false
});
```

<a name="use-cases"></a>
## Use Cases

| Goal | Approach |
| --- | --- |
| Display a large table | Use normal server-side paging with `max_length`. |
| Show every matching row in a small table | Call `skipPaging()` and set `paging: false`. |
| Keep the requested page size even above the cap | Call `ignoreMaxLength()` on a trusted endpoint. |
| Export all filtered rows | [Buttons 13.3.1](/docs/{{package}}/{{version}}/buttons-export) handles this automatically. For large files, use a [queued export](/docs/{{package}}/{{version}}/exports-usage). |

<a name="see-also"></a>
## See Also

- [General Settings](/docs/{{package}}/{{version}}/general-settings#max-length)
- [Limit Pagination](/docs/{{package}}/{{version}}/limit-pagination)
