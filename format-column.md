---
title: Column Formatting
description: Add formatted values with a formatter class or closure while preserving the original columns.
---

# Column Formatting

`formatColumn('status', $formatter)` adds `status_formatted` to each row and keeps the original `status` value. Use `data: 'status_formatted'` and `name: 'status'` to display the formatted value and search or sort on the database column.

<a name="formatter-interface"></a>
## Creating a Formatter

A formatter receives the value and the original row. Since core 13.1.3, the processor calls `format()` once per formatted field per row and passes `null` if that field is missing. The row can be an Eloquent model, another object or an array.

```php
<?php

namespace App\DataTables\Formatters;

use Yajra\DataTables\Contracts\Formatter;

class StatusFormatter implements Formatter
{
    public function format(mixed $value, $row): string
    {
        return match ($value) {
            'active' => 'Active',
            'inactive' => 'Inactive',
            'pending' => 'Pending approval',
            default => 'Unknown',
        };
    }
}
```

<a name="basic-usage"></a>
## Basic Usage

Pass the formatter instance or its class name. Laravel resolves a class name through the container.

```php
use App\DataTables\Formatters\StatusFormatter;
use App\Models\User;
use Yajra\DataTables\Facades\DataTables;

return DataTables::eloquent(User::query())
    ->formatColumn('status', StatusFormatter::class)
    ->toJson();
```

<a name="multiple-columns"></a>
## Format Multiple Columns

Pass an array to apply the same rule to several fields. This example creates `created_at_formatted` and `updated_at_formatted`.

```php
return DataTables::eloquent(User::query())
    ->formatColumn(['created_at', 'updated_at'], function ($value, $row) {
        return $value ? \Illuminate\Support\Carbon::parse($value)->toDateString() : '—';
    })
    ->toJson();
```

<a name="closure"></a>
## Using Closures

For a single rule, pass a closure directly.

```php
return DataTables::eloquent(User::query())
    ->formatColumn('name', fn ($value, $row) => strtoupper((string) $value))
    ->toJson();
```

<a name="query-builder-closure"></a>
### Query Builder and Collections

The callback receives the source row in its original form. Use `data_get($row, 'name')` if your callback needs to support both arrays and objects.

<a name="accessor-format"></a>
## Accessor Format

When the second argument is neither a formatter nor a callable, the engine copies the original value to the suffixed field. To replace a value in place, use [editColumn()](/docs/{{package}}/{{version}}/edit-column).
