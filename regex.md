---
title: Regex Search
description: Enable regular expressions for column searches in queries and opt in to bounded matching on collections.
---

# Regex Search

Use a regular expression to match a pattern in a specific searchable column. A global search for the same text follows the normal [global search](/docs/{{package}}/{{version}}/smart-search) rules.

<a name="frontend-configuration"></a>
## Frontend Configuration

For example, search the email column for addresses ending in `@example.com`.

```javascript
const table = new DataTable('#users-table', {
    serverSide: true,
    ajax: '/user-data',
    columns: [
        { data: 'name' },
        { data: 'email' }
    ]
});

table.column(1).search('@example\\.com$', { regex: true }).draw();
```

For custom clients, send the pattern without delimiters in `columns[1][search][value]`. The request parser checks `columns[1][search][regex]` for the string `"true"`, as sent by form encoding.

<a name="backend-configuration"></a>
## Backend Configuration

### Collections

Starting in core 13.3.3, collection column searches treat the term as literal text by default. Call `allowRegex()` with a column name or an array of names to enable regex matching for those columns.

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;
use Yajra\DataTables\Facades\DataTables;

Route::get('user-data', function () {
    $users = User::query()->select('name', 'email')->limit(500)->get();

    return DataTables::collection($users)
        ->allowRegex('email')
        ->toJson();
});
```

Here `name` still uses literal matching. For both columns, use `allowRegex(['name', 'email'])`. Choose the allowed names on the server.

Collection searches allow up to 256 bytes per pattern, 4,096 bytes per value and 1,000 regex evaluations across the table. Matching happens before paging, so even a short page can exceed that budget. Invalid patterns and exceeded limits raise an exception handled by the [Error Handler](/docs/{{package}}/{{version}}/error-handler).

### Eloquent and Query Builder

These engines send column regex searches to the database. PostgreSQL uses `~` or `~*`, Oracle uses `REGEXP_LIKE` and MySQL uses `REGEXP`. SQLite needs a registered `REGEXP` function. Check your database's pattern syntax and limits.

<a name="case-sensitivity"></a>
## Case Sensitivity

The server reads [search.case_insensitive](/docs/{{package}}/{{version}}/general-settings#case-insensitive). It defaults to `true`. For SQL queries, the database operator and collation also affect matching.

<a name="common-patterns"></a>
## Common Patterns

| Pattern | Matches |
| --- | --- |
| `^John` | Names starting with John |
| `\.pdf$` | Filenames ending in .pdf |
| `^[0-9]+$` | One or more digits with no other characters |

<a name="quick-reference"></a>
## Quick Reference

For a literal search, omit the regex flag. For domain-specific rules such as a fixed list of statuses, use [filterColumn()](/docs/{{package}}/{{version}}/filter-column).

<a name="see-also"></a>
## See Also

- [Smart Search](/docs/{{package}}/{{version}}/smart-search)
- [Manual Search](/docs/{{package}}/{{version}}/manual-search)
