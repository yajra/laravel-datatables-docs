---
title: Column Control Search
description: Handle server-side ColumnControl filters, lists, dates and custom filterColumn callbacks.
---

# Column Control Search

The Eloquent and Query Builder engines process [ColumnControl requests](https://datatables.net/extensions/columncontrol/server-side) automatically. The browser sends each control under `columns[i][columnControl]`.

<a name="overview"></a>
## Overview

A control can send a `search` object containing `type`, `logic` and `value`, or a `list` of selected values. Date controls can also supply a `mask`. Leave a column's `searchable` flag enabled for it to participate.

<a name="frontend"></a>
## Frontend Setup

After loading the [ColumnControl extension](/docs/{{package}}/{{version}}/column-control-extension), put a search input in the second header row.

```javascript
new DataTable('#users-table', {
    serverSide: true,
    ajax: '/user-data',
    columns: [
        { data: 'name' },
        { data: 'email' }
    ],
    columnControl: [{ target: 1, content: ['search'] }]
});
```

<a name="backend"></a>
## Backend Handling

Since core 13.1.3, a column marked `searchable: false` is skipped. For a custom rule, register [filterColumn()](/docs/{{package}}/{{version}}/filter-column) for the exact column name. Core 13.3.3 normalizes numeric and array search values before calling the filter. The callback receives a string.

| Control input | Example keyword passed to the callback |
| --- | --- |
| Numeric value `42` | `"42"` |
| Search value `["New", "York"]` with `equal` | `"New York"` |
| List `["open", "closed"]` | `"open, closed"` |
| Text `Ada` with `contains` | `"%Ada%"` |

For example, if a `status` list uses simple codes without commas, split the keyword into those codes. For ordinary list matching the built-in handling already applies `whereIn`.

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Builder;
use Yajra\DataTables\Facades\DataTables;

return DataTables::eloquent(User::query())
    ->filterColumn('status', function (Builder $query, string $keyword) {
        $query->whereIn('status', explode(', ', $keyword));
    })
    ->toJson();
```

A custom filter also receives ordinary column and global searches on that column. Account for those terms if you enable both interfaces.

<a name="supported-operators"></a>
## Supported Operators

| Type | Common values of `logic` |
| --- | --- |
| `text` | `equal`, `notEqual`, `contains`, `notContains`, `starts`, `ends` |
| `num` | `equal`, `notEqual`, `greater`, `less`, `greaterOrEqual`, `lessOrEqual` |
| `date` | `equal`, `notEqual`, `greater`, `less`, `greaterOrEqual`, `lessOrEqual` |

`empty` checks for SQL NULL and `notEmpty` checks for a non-NULL value. A date `notEqual` search includes NULL dates. A custom filter replaces these built-in comparisons.

<a name="see-also"></a>
## See Also

- [ColumnControl Extension](/docs/{{package}}/{{version}}/column-control-extension)
- [Filter Column](/docs/{{package}}/{{version}}/filter-column)
