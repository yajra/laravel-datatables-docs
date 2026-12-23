---
title: Order By Nulls Last
description: Keep NULL values last when sorting text, dates or numbers in either direction.
---

# Order By Nulls Last

Use `orderByNullsLast()` on an Eloquent or Query Builder table to put missing values after populated values. For example, a column containing `Ada`, `Zoe` and `NULL` sorts as follows.

| Direction | First | Second | Last |
| --- | --- | --- | --- |
| Ascending | Ada | Zoe | `NULL` |
| Descending | Zoe | Ada | `NULL` |

<a name="basic"></a>
## Basic Usage

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;
use Yajra\DataTables\Facades\DataTables;

Route::get('user-data', function () {
    return DataTables::eloquent(User::query())
        ->orderByNullsLast()
        ->toJson();
});
```

The method changes how the engine orders columns requested by the client. If you supply a custom [orderColumn()](/docs/{{package}}/{{version}}/order-column) expression, include the desired NULL handling in that expression.

<a name="configuration"></a>
## Configuration

Choose one `nulls_last_sql` pattern in `config/datatables.php`. DataTables replaces `:column` with the wrapped column name and `:direction` with the requested sort direction.

### MySQL and MariaDB

MySQL puts NULLs first in ascending order. Use a separate sort key for missing values so the same expression works for text, dates and numbers.

```php
'nulls_last_sql' => 'CASE WHEN :column IS NULL THEN 1 ELSE 0 END, :column :direction',
```

The first key always sorts populated values (`0`) before NULLs (`1`). Only the second key changes direction. Negating a text column would convert its values to numbers and lose alphabetical order.

### PostgreSQL and Oracle

Both support the default pattern.

```php
'nulls_last_sql' => ':column :direction NULLS LAST',
```

<a name="see-also"></a>
## See Also

- [General Settings](/docs/{{package}}/{{version}}/general-settings#nulls-last)
- [Manual Order](/docs/{{package}}/{{version}}/manual-order)
