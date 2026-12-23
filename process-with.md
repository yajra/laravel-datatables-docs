---
title: Process Rows
description: Use processWith to prepare Eloquent models and query results before building DataTables columns.
---

# Process Rows

Since core 13.2, `processWith()` lets you prepare each row before DataTables converts it to an array. Use it when several columns need the same change. For a single display value, [editColumn()](/docs/{{package}}/{{version}}/edit-column) is usually simpler.

<a name="basic"></a>
## Prepare a Model

This example trims the name once. Both the original `name` column and the new `label` column use the trimmed value.

```php
use App\Models\User;
use Yajra\DataTables\Facades\DataTables;

return DataTables::eloquent(User::query())
    ->processWith(function (User $user): void {
        $user->name = trim($user->name);
    })
    ->addColumn('label', fn (User $user) => $user->name.' (#'.$user->id.')')
    ->toJson();
```

Change the object passed to the callback. DataTables ignores the callback's return value. The example changes the model in memory without saving it to the database.

<a name="execution-order"></a>
## Execution Order

- **Eloquent and Query Builder** run the query first. The callback receives each retrieved model or result object, so the change cannot affect database filtering or ordering.
- **Collections** process their rows before in-memory ordering, filtering and paging. A callback can therefore run on more rows than the client displays.

The callback runs before `addColumn()` and `editColumn()`. A second call to `processWith()` replaces the first callback. Combine related changes in one callback and [eager load relationships](/docs/{{package}}/{{version}}/relationships) before accessing them in the callback.
