---
title: Upgrade Guide
description: Migrate from previous versions of Laravel DataTables
---

# Upgrade Guide

This guide covers migrating from previous versions of Laravel DataTables.

---

<a name="v13"></a>
## Upgrading to v13.x

Use PHP 8.3 or later and Laravel 13. Choose the [installation](/docs/{{package}}/{{version}}/installation) that matches your application. If you already use the all-in-one package, update it with its dependencies.

```bash
composer require yajra/laravel-datatables:"^13" --with-all-dependencies
```

If you require individual packages, update their Composer constraints to `^13` together. For example, an application using Core and Buttons can run the following command.

```bash
composer require yajra/laravel-datatables-oracle:"^13" yajra/laravel-datatables-buttons:"^13" --with-all-dependencies
```

Core 13.3.3 and later require Buttons 13.3.1 or later **if Buttons is installed**. An older lock on Buttons can prevent a core update. Core-only installations can keep using just `yajra/laravel-datatables-oracle`.

Review published configuration and assets against the installed packages. Merge new settings into your files to preserve any local changes.

<a name="core-updates"></a>
## Check Existing Tables

- **Paging.** Since 13.3.3, a request for all records or a page larger than 100 returns at most 100 rows by default. Check your page size menu and custom exports against [max_length](/docs/{{package}}/{{version}}/general-settings#max-length).
- **Searching.** Enable [allowRegex()](/docs/{{package}}/{{version}}/regex#backend-configuration) for specific collection columns if you previously relied on client regex searches. Review [blacklisted columns](/docs/{{package}}/{{version}}/blacklist) referenced by aliases or qualified names.
- **Relationships.** Declare the full path in `with()` on the root query and select the parent fields explicitly. Check sorting and page counts for [to-many relations](/docs/{{package}}/{{version}}/relationships#to-many). Custom Eloquent engines should follow the [search override migration](https://github.com/yajra/laravel-datatables/blob/v13.3.4/UPGRADE.md#migrating-custom-eloquent-engines).
- **Nullable fields.** Use the current [NULL ordering patterns](/docs/{{package}}/{{version}}/order-by-nulls-last#configuration) if your published configuration still negates a column.
- **Errors.** Set a [friendly message](/docs/{{package}}/{{version}}/error-handler#custom) if production clients expect a DataTables `error` field.

<a name="plugin-updates"></a>
## Update Plugins

- **Buttons.** The `$fastExcel` option uses [OpenSpout](/docs/{{package}}/{{version}}/buttons-fast-excel). Check your export dependencies and move custom cell formatting to `exportRender()`.
- **Editor.** Configure [action permissions](/docs/{{package}}/{{version}}/editor-usage#authorization) to enable policy checks. Test a bulk edit that includes a rejected row.
- **Export.** Publish the new JavaScript asset when adopting the [queued export button](/docs/{{package}}/{{version}}/exports-usage#queued-export). Existing Livewire integrations can keep the component.

<a name="vite"></a>
## Migrate the Vite Adapter to 1.x

Use `laravel-datatables-vite@^1` for DataTables 3.1.5 or later in the 3.x series. Follow the [Quick Starter](/docs/{{package}}/{{version}}/quick-starter#step-2) if you use jQuery. Applications staying on DataTables 1 or 2 can install `laravel-datatables-vite@0`.

The `ajax` and `ajaxBatch` buttons now send requests through `DataTable.ajax`. Settings in `$.ajaxSetup()` only apply to jQuery requests. Include the CSRF token in your Blade layout.

```blade
<meta name="csrf-token" content="{{ csrf_token() }}">
```

After importing the adapter in `resources/js/app.js`, set the headers before initializing the table.

```javascript
DataTable.ajax.defaults.headers = {
    ...DataTable.ajax.defaults.headers,
    'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]').content,
};
```

Successful HTTP 204 responses also trigger the button's `onSuccess` callback and redraw the table. Allow for an empty response body in that callback.

---

<a name="v8-to-v9"></a>
## Upgrading from v8.x to v9.x

> [!NOTE]
> This section is kept for historical reference when upgrading from v8.

### Removed Methods

- `DataTableContract` contract removed
- `DataTableScopeContract` renamed to `DataTableScope`
- `DataTableButtonsContract` renamed to `DataTableButtons`

---

<a name="v7-to-v8"></a>
## Upgrading from v7.x to v8.x

> [!NOTE]
> This section is kept for historical reference when upgrading from v7.

### Core Package

```bash
composer require yajra/laravel-datatables-oracle:8.*
php artisan vendor:publish --tag=datatables --force
```

### Buttons Plugin

```bash
composer require yajra/laravel-datatables-buttons:3.*
php artisan vendor:publish --tag=datatables-buttons --force
```

### HTML Plugin

```bash
composer require yajra/laravel-datatables-html:3.*
php artisan vendor:publish --tag=datatables-html --force
```

### Fractal

```bash
composer require yajra/laravel-datatables-fractal:1.*
php artisan vendor:publish --tag=datatables-fractal --force
```

---

<a name="v6-to-v7"></a>
## Upgrading from v6.x to v7.x

> [!NOTE]
> This section is kept for historical reference when upgrading from v6.

```bash
composer require yajra/laravel-datatables-oracle:^7.0
php artisan vendor:publish --tag=datatables --force
```

### Service Approach (Buttons Plugin)

```bash
composer require yajra/laravel-datatables-buttons:^1.0
php artisan vendor:publish --tag=datatables-buttons --force
```

### HTML Builder

```bash
composer require yajra/laravel-datatables-html:^1.0
php artisan vendor:publish --tag=datatables-html --force
```

---

<a name="v5-to-v6"></a>
## Upgrading from v5.x to v6.x

> [!NOTE]
> This section is kept for historical reference when upgrading from v5.

1. Change all occurrences of `yajra\Datatables` to `Yajra\Datatables`
2. Remove `Datatables` facade registration
3. Temporarily comment out `Yajra\Datatables\DatatablesServiceProvider`
4. Update package version on your `composer.json` to `yajra/laravel-datatables-oracle: ~6.0`
5. Uncomment the provider `Yajra\Datatables\DatatablesServiceProvider`

---

<a name="see-also"></a>
## See Also

- [Installation](/docs/{{package}}/{{version}}/installation) - Fresh installation guide
- [Quick Starter](/docs/{{package}}/{{version}}/quick-starter) - Build your first DataTable
