---
title: Blacklist Columns
description: Exclude columns from automatic search and ordering while controlling the fields in your JSON response separately.
---

# Blacklist Columns

A blacklist excludes fields from automatic search and ordering. To omit sensitive values from the response, select only the fields the client needs or [hide them](/docs/{{package}}/{{version}}/make-hidden).

<a name="basic"></a>
## Basic Usage

The default list includes `password` and `remember_token`. Use `pushToBlacklist()` to add a field while keeping the existing restrictions.

```php
use App\Models\User;
use Yajra\DataTables\Facades\DataTables;

return DataTables::eloquent(User::query()->select('users.id', 'users.name', 'users.email'))
    ->pushToBlacklist('email')
    ->toJson();
```

The table can display email addresses, but a normal search or sort on `email` is ignored. Since core 13.3.3 the restriction also covers qualified names such as `users.email` and aliases of that column recognized in the query's select list.

<a name="common-use-cases"></a>
## Common Use Cases

`blacklist()` replaces the list. Include any defaults you still want to enforce.

```php
return DataTables::eloquent(User::query())
    ->blacklist(['password', 'remember_token', 'email'])
    ->toJson();
```

Review any [custom filters](/docs/{{package}}/{{version}}/filter-column) and [custom ordering](/docs/{{package}}/{{version}}/order-column) for these fields. Explicit handlers can still run. Use a [whitelist](/docs/{{package}}/{{version}}/whitelist) to limit automatic search and sorting to a known set of columns.
