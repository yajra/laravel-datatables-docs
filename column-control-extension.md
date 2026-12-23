---
title: ColumnControl Extension
description: Configure header and footer search controls with Laravel DataTables HTML Builder.
---

# ColumnControl Extension

Use HTML Builder to configure [DataTables ColumnControl](https://datatables.net/extensions/columncontrol/). The extension renders filters in table headers or footers. Laravel processes their [search parameters](/docs/{{package}}/{{version}}/column-control-search) on the server.

<a name="installation"></a>
## Installation

Include the ColumnControl JavaScript and CSS for your DataTables version and styling framework. The [DataTables download builder](https://datatables.net/download/) lists the available combinations. If you use the Vite 1.x adapter, add ColumnControl separately. The adapter includes Buttons and Select.

<a name="basic-usage"></a>
## Basic Usage

Call `columnControlSearch()` on the HTML builder to add a search row. The following two forms describe the same control. Choose one.

```php
$builder->columnControlSearch();
```

```php
$builder->columnControl([
    ['target' => 1, 'content' => ['search']],
]);
```

`columnControl()` takes an options array and replaces the current configuration. The helper methods below add controls to a target row.

<a name="positions"></a>
## Control Positions

Header and footer indexes start at zero. Pass the control list followed by the row index.

```php
$builder->columnControlHeader(['order'], 0)
    ->columnControlFooter(['search'], 0);
```

<a name="search"></a>
## Search Configuration

| Method | Default placement |
| --- | --- |
| `columnControlSearch()` | Search input in the second header row |
| `columnControlFooterSearch()` | Search input in the first footer row |
| `columnControlSearchDropdown()` | Ordering and a search dropdown in the first header row |

<a name="spacers"></a>
## Spacers

Call `$builder->columnControlSpacer()` to add a spacer to the second header row. Pass a row index to target a different row.

<a name="titles"></a>
## Column Titles

Call `$builder->columnControlTitle()` to add a title. For a custom title on one column, use `Column::make('name')->columnControlTitle('Customer')`.

<a name="column-configuration"></a>
## Column-Level Configuration

Each `Column` supports the same methods. For example, `Column::make('name')->columnControlSearch(['searchText'])` adds a text filter for one column.

<a name="control-types"></a>
## Control Types

Use `search` for automatic type detection or choose a specific control such as `searchText`, `searchNumber` or [searchDateTime](https://datatables.net/reference/content/searchDateTime). Date and time pickers can require additional client assets.

<a name="supported-operators"></a>
## Supported Operators

The selected control determines which comparisons the browser offers. See [server-side operators](/docs/{{package}}/{{version}}/column-control-search#supported-operators) for the database behavior.

<a name="complete-example"></a>
## Complete Example

In the [Quick Starter](/docs/{{package}}/{{version}}/quick-starter#step-3), replace `getColumns()` with this method. The ID column remains orderable and has no search input.

```php
public function getColumns(): array
{
    return [
        Column::make('name')->columnControlSearch(['searchText']),
        Column::make('email')->columnControlSearch(['searchText']),
        Column::make('id')->searchable(false),
    ];
}
```

<a name="see-also"></a>
## See Also

- [HTML Builder Columns](/docs/{{package}}/{{version}}/html-builder-column)
- [Column Control Search](/docs/{{package}}/{{version}}/column-control-search)
