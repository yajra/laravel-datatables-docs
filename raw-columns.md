---
title: Raw Columns
description: Render trusted HTML in DataTables and target individual fields inside nested arrays.
---

# Raw Columns

By default, DataTables escapes string values for HTML output. The shipped configuration makes an exception for the `action` column. Use `rawColumns()` to specify exactly which fields contain HTML that your application has prepared for display.

<a name="basic"></a>
## Basic Usage

This example builds the markup on the server and escapes the user's name before inserting it.

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;
use Yajra\DataTables\Facades\DataTables;

Route::get('user-data', function () {
    return DataTables::eloquent(User::query())
        ->addColumn('profile', fn (User $user) =>
            '<strong>'.e($user->name).'</strong>'
        )
        ->rawColumns(['profile'])
        ->toJson();
});
```

`rawColumns(['profile'])` replaces the configured raw list. To keep the defaults, use `rawColumns(['profile'], merge: true)`.

<a name="nested-arrays"></a>
## Nested Arrays

With the default `'escape' => '*'`, DataTables checks each value's exact dot path, including numeric array indexes. Suppose each row contains a list of waivers and your application generates the markup in the first waiver.

```php
use Yajra\DataTables\Facades\DataTables;

$rows = collect([
    [
        'waivers' => [
            ['content' => '<strong>Signed</strong>', 'note' => 'A & B'],
            ['content' => '<em>Pending</em>'],
        ],
    ],
]);

return DataTables::collection($rows)
    ->rawColumns(['waivers.0.content'])
    ->toJson();
```

Only the first `content` field retains its HTML. The note becomes `A &amp; B` and the second value becomes `&lt;em&gt;Pending&lt;/em&gt;`. Add `waivers.1.content` only if that field is also trusted.

`waivers.*.content` does not match array elements. The JavaScript notation `waivers.[,].content` tells the browser how to join values for display. It has no special meaning in `rawColumns()`.

<a name="common-use-cases"></a>
## Common Use Cases

For a variable number of related records, build one display column. Escape each label and let only the separator render as HTML.

```php
use App\Models\User;
use Yajra\DataTables\Facades\DataTables;

return DataTables::eloquent(User::with('waivers')->select('users.*'))
    ->addColumn('waiver_list', fn (User $user) => $user->waivers
        ->map(fn ($waiver) => e($waiver->content))
        ->implode('<br>'))
    ->rawColumns(['waiver_list'])
    ->toJson();
```

<a name="security-warning"></a>
## Security Warning

A raw path applies to every row. Only mark a path as raw when every value at that path is safe to render. Keep user input escaped, including input inside an `action` button or a link.

<a name="see-also"></a>
## See Also

- [Add Column](/docs/{{package}}/{{version}}/add-column)
- [Edit Column](/docs/{{package}}/{{version}}/edit-column)
- [XSS Filtering](/docs/{{package}}/{{version}}/xss)
