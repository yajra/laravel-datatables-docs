---
title: General Settings
description: Configure search, page size, exception handling, NULL ordering and the DataTables engines.
---

# General Settings

Run `php artisan vendor:publish --tag=datatables` to create `config/datatables.php`. If you have already published it, compare your copy with the [package defaults](https://github.com/yajra/laravel-datatables/blob/v13.3.4/src/config/datatables.php) before changing it.

Search options belong inside `search`. The other settings on this page belong at the top level.

<a name="smart"></a>
## Smart Search

`search.smart` wraps a SQL search term in `%` so it matches anywhere in the value. `search.multi_term` splits a global search into words. Enable `search.starts_with` for prefix searches. See [Smart Search](/docs/{{package}}/{{version}}/smart-search) for examples.

<a name="case-insensitive"></a>
## Case Insensitive Search

With `search.case_insensitive` enabled, the query engine compares lowercased values and search terms. The collection engine also ignores case when matching text.

<a name="wildcard"></a>
## Wildcard Search

`search.use_wildcards` adds a wildcard between characters. For example, `abc` becomes `%a%b%c%` with smart search enabled.

```php
'search' => [
    'smart' => true,
    'multi_term' => true,
    'case_insensitive' => true,
    'use_wildcards' => false,
    'starts_with' => false,
],
```

<a name="index-column"></a>
## Index Column

`addIndexColumn()` uses the following key for the [row number](/docs/{{package}}/{{version}}/index-column).

```php
'index_column' => 'DT_RowIndex',
```

<a name="max-length"></a>
## Maximum Page Size

Core 13.3 introduced `max_length`. Since 13.3.3, the default is 100 rows per page.

```php
'max_length' => 100,
```

With 250 matching records and `start=0`, normal server-side paging gives these results.

| Requested `length` | Rows in `data` | `recordsFiltered` |
| --- | --- | --- |
| `25` | 25 | 250 |
| `200` | 100 | 250 |
| `-1` (all), `0` or omitted | 100 | 250 |

Keep the client page sizes within this limit so the next page starts where the last response ended. Setting `max_length` to `null` disables the cap across the application. For a specific export, see [Skip Paging](/docs/{{package}}/{{version}}/skip-paging).

<a name="error"></a>
## Error Handling

```php
'error' => env('DATATABLES_ERROR', null),
```

The default rethrows the original exception when debugging is off. With debugging on, it returns the exception message in JSON. Set `DATATABLES_ERROR=throw` to rethrow in both modes, or supply a friendly message or translation key for a [DataTables error response](/docs/{{package}}/{{version}}/error-handler#custom).

<a name="nulls-last"></a>
## NULLS LAST SQL

[orderByNullsLast()](/docs/{{package}}/{{version}}/order-by-nulls-last) uses this default for PostgreSQL and Oracle.

```php
'nulls_last_sql' => ':column :direction NULLS LAST',
```

For MySQL and MariaDB, sort on a NULL flag first. This works with text columns in both directions.

```php
'nulls_last_sql' => 'CASE WHEN :column IS NULL THEN 1 ELSE 0 END, :column :direction',
```

<a name="engines"></a>
## Engines (Advanced)

The `engines` array maps each data source to its implementation. Keep the other entries when replacing one engine.

```php
'engines' => [
    'eloquent' => Yajra\DataTables\EloquentDataTable::class,
    'query' => Yajra\DataTables\QueryDataTable::class,
    'collection' => Yajra\DataTables\CollectionDataTable::class,
    'paginator' => Yajra\DataTables\PaginatorDataTable::class,
    'resource' => Yajra\DataTables\ApiResourceDataTable::class,
],
```

<a name="builders"></a>
## Builders (Advanced)

By default, `builders` is empty. `DataTables::of()` checks explicit class mappings before asking the engines which one can handle the source. For example, the following entry directs an Eloquent builder to the `eloquent` engine.

```php
'builders' => [
    Illuminate\Database\Eloquent\Builder::class => 'eloquent',
],
```

<a name="complete-configuration-reference"></a>
## Complete Configuration Reference

The [configuration file](https://github.com/yajra/laravel-datatables/blob/v13.3.4/src/config/datatables.php) also defines column visibility, [escaping](/docs/{{package}}/{{version}}/raw-columns), [search and ordering restrictions](/docs/{{package}}/{{version}}/blacklist), JSON options and JavaScript callback prefixes.

<a name="see-also"></a>
## See Also

- [Installation](/docs/{{package}}/{{version}}/installation)
- [Error Handler](/docs/{{package}}/{{version}}/error-handler)
- [Eloquent Data Source](/docs/{{package}}/{{version}}/engine-eloquent)
