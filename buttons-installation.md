---
title: Buttons Plugin Installation
description: Install Laravel DataTables Buttons, choose a file writer and add server-side export controls.
---

# Buttons Plugin Installation

The PHP Buttons package provides DataTable services and server-side actions. The JavaScript Buttons extension displays the controls in the browser.

<a name="installation"></a>
## Installation

If you installed the all-in-one package, Buttons is already included. Otherwise, install the plugin with Composer.

```bash
composer require yajra/laravel-datatables-buttons:"^13" --with-all-dependencies
```

Buttons 13.3 adds DataTables 3 support. Use 13.3.1 or later for exports that include every filtered record with the [page size limit](/docs/{{package}}/{{version}}/general-settings#max-length) enabled.

<a name="configuration"></a>
<a name="config"></a>
## Configuration

Run `php artisan vendor:publish --tag=datatables-buttons` to copy the config, views and server-side button script. Review local customizations before replacing published assets.

The [Vite adapter](/docs/{{package}}/{{version}}/quick-starter#step-2) already registers the server-side buttons. If you manage browser assets yourself, load the published `vendor/datatables/buttons.server-side.js` after DataTables and its Buttons extension. Use one registration method per page.

<a name="available-export-types"></a>
## Available Export Types

| Action | Server requirements |
| --- | --- |
| `excel` or `csv` | [Laravel Excel](/docs/{{package}}/{{version}}/buttons-laravel-excel) by default or [OpenSpout](/docs/{{package}}/{{version}}/buttons-fast-excel) with `$fastExcel = true` |
| `pdf` | Snappy by default or Laravel Excel with a PDF writer when `pdf_generator` is `excel` |
| `print` | The included print view |

<a name="quick-start"></a>
## Quick Start

In the [UsersDataTable example](/docs/{{package}}/{{version}}/quick-starter#step-3), add buttons to the existing layout. Include only actions whose writers you have configured.

```php
use Yajra\DataTables\Html\Button;

$buttons = [
    Button::make('excel'),
    Button::make('csv'),
    Button::make('print'),
    Button::make('reset'),
    Button::make('reload'),
];
```

Pass `$buttons` to `->buttons($buttons)` in `html()` and include `buttons` in the [layout](/docs/{{package}}/{{version}}/html-builder-layout).

<a name="container"></a>
## Resolving a Separate HTML Builder

If you use a subclass of `Yajra\DataTables\Html\DataTableHtml`, Buttons 13.2.1 resolves `YourTableHtml::make()` through Laravel's container. You can inject a service in the constructor or pass positional arguments to `make()`. The method returns the configured HTML builder.

<a name="see-also"></a>
## See Also

- [Buttons Configuration](/docs/{{package}}/{{version}}/buttons-config)
- [Buttons Export](/docs/{{package}}/{{version}}/buttons-export)
- [Custom Actions](/docs/{{package}}/{{version}}/buttons-custom)
