---
title: OpenSpout Export
description: Stream XLSX and CSV downloads with the Buttons plugin and format each exported value.
---

# OpenSpout Export

Buttons 13.1 switched the `$fastExcel` option to [OpenSpout](https://github.com/openspout/openspout). The option keeps its original name. You can use it for synchronous XLSX and CSV downloads without installing FastExcel or Laravel Excel.

<a name="usage"></a>
## Usage

If OpenSpout is missing from your application, install a compatible version.

```bash
composer require openspout/openspout
```

Add the following property to your generated DataTable service, such as `UsersDataTable`. Keep the existing `query()`, `dataTable()` and `html()` methods.

```php
protected bool $fastExcel = true;
```

The `excel` and `csv` actions stream the filtered results. For an Eloquent or Query Builder source, Buttons reads rows using a cursor. It skips the usual row processing, including `addColumn()` and `editColumn()`. Select the values you need in the query. For related fields, consider a join and a column alias to avoid a query for every row.

<a name="callback"></a>
## Custom Callback

Use `exportRender()` on the column to format a cell. The callback receives the source row followed by the column value.

```php
use Yajra\DataTables\Html\Column;

$column = Column::make('name')
    ->title('Customer')
    ->exportRender(fn ($row, $value) => strtoupper((string) $value));
```

Use `$column` in the columns returned by `getColumns()`. Since Buttons 13.2, the writer converts backed enums to their scalar values, including values returned by your callback.

<a name="disabling-callback"></a>
## Disabling Callback

Set `$fastExcelCallback` to `false` to write the source values without calling `exportRender()`. This leaves the column titles and exportable column selection in place.

```php
protected bool $fastExcel = true;
protected bool $fastExcelCallback = false;
```

<a name="see-also"></a>
## See Also

- [Laravel Excel](/docs/{{package}}/{{version}}/buttons-laravel-excel)
- [Queued Export](/docs/{{package}}/{{version}}/exports-usage)
- [Export Columns](/docs/{{package}}/{{version}}/export-column)
