---
title: Release Notes
description: Changelog and release information for Laravel DataTables
---

# Release Notes

The PHP packages and the Vite adapter have separate release cycles. Check the version of the package you use before applying a new setting.

---

<a name="v13"></a>
## v13.x

Laravel DataTables 13 supports Laravel 13 and PHP 8.3 or later. See the [Upgrade Guide](/docs/{{package}}/{{version}}/upgrade#v13) for the changes that affect existing tables.

### Core

| Release | What changed |
| --- | --- |
| [13.3.4](https://github.com/yajra/laravel-datatables/releases/tag/v13.3.4) | [To-many column searches and ordering](/docs/{{package}}/{{version}}/relationships#to-many) keep matching parents distinct on supported queries. Ordering uses the matching related rows and breaks ties by parent key. |
| [13.3.3](https://github.com/yajra/laravel-datatables/releases/tag/v13.3.3) | The default [page size limit](/docs/{{package}}/{{version}}/general-settings#max-length) is 100. [Collection regex](/docs/{{package}}/{{version}}/regex#backend-configuration) requires explicit opt-in. [Blacklists](/docs/{{package}}/{{version}}/blacklist) cover qualified columns and aliases. [ColumnControl](/docs/{{package}}/{{version}}/column-control-search#backend) normalizes search values for custom filters. |
| [13.3.1–13.3.2](https://github.com/yajra/laravel-datatables/compare/v13.3.0...v13.3.2) | Eloquent resolves snake_case, nested and polymorphic searches against the [declared eager loads](/docs/{{package}}/{{version}}/relationships#nested-relationships). |
| [13.3.0](https://github.com/yajra/laravel-datatables/releases/tag/v13.3.0) | `max_length` and [ignoreMaxLength()](/docs/{{package}}/{{version}}/skip-paging#ignore-max-length) control the request size. Laravel scopes the DataTables request to one request lifecycle. |
| [13.2.0](https://github.com/yajra/laravel-datatables/releases/tag/v13.2.0) | [processWith()](/docs/{{package}}/{{version}}/process-with) prepares each row before serialization. Eager-loaded joins keep relationship constraints. |
| [13.1.x](https://github.com/yajra/laravel-datatables/compare/v13.0.0...v13.1.6) | [Resources](/docs/{{package}}/{{version}}/response-resource) receive the HTTP request. [Formatters](/docs/{{package}}/{{version}}/format-column) run once per field and receive `null` for missing values. ColumnControl respects `searchable` and SearchPanes skips unregistered columns. |

### Companion Packages

| Package | What changed |
| --- | --- |
| [Buttons 13.3.1](https://github.com/yajra/laravel-datatables-buttons/releases/tag/v13.3.1) | [Server-side exports](/docs/{{package}}/{{version}}/buttons-export) include every filtered row even with a page cap. Buttons 13.3 adds DataTables 3 support. Earlier 13.x releases added [OpenSpout streaming and backed enum support](/docs/{{package}}/{{version}}/buttons-fast-excel). |
| [Editor 13.1.0](https://github.com/yajra/laravel-datatables-editor/releases/tag/v13.1.0) | [Editor policies and action permissions](/docs/{{package}}/{{version}}/editor-usage#authorization) are opt-in. Failed bulk changes roll back together. |
| [Export 13.3.1](https://github.com/yajra/laravel-datatables-export/releases/tag/v13.3.1) | The [queued export button](/docs/{{package}}/{{version}}/exports-usage#queued-export) supports progress updates and expiring downloads without Livewire. The download name defaults to the DataTable filename. |
| [Vite 1.0.0](https://github.com/yajra/laravel-datatables-vite/releases/tag/v1.0.0) | The adapter uses DataTables 3.1.5 or later in the 3.x series. [Register jQuery explicitly](/docs/{{package}}/{{version}}/quick-starter#step-2) when using HTML Builder's default script. |

[HTML Builder 13.0](https://github.com/yajra/laravel-datatables-html/tree/v13.0.0) and [Fractal 13.0](https://github.com/yajra/laravel-datatables-fractal/tree/v13.0.0) support the 13.x core. The [all-in-one package](/docs/{{package}}/{{version}}/installation) installs the PHP plugins together.

---

<a name="v7"></a>
## v7.0

Laravel DataTables 7.0 splits Laravel DataTables 6.x into a main package and plugins packages for more flexible and pluggable design.

### Buttons Plugin

On Laravel DataTables 7.0, service classes and files are extracted into a separate package to reduce its complexity and dependencies on other packages by default.

This idea comes from [Issue #832](https://github.com/yajra/{{package}}/issues/832) which makes sense since not all users are using the export functionality.

### DomPDF

`DomPDF` dependency is now optional on Laravel DataTables 7.0 and was transferred to Buttons plugin. The `Buttons` plugin will now give you a choice to install it or not. This was as a `suggest` since we now have an option to use [`snappy`](https://github.com/barryvdh/laravel-snappy) as our PDF generator.

### Other Changes

#### Request Property

`DataTables` `request` property is now set as `protected`. To access the request instance, use the getter method `getRequest()`:

```php
$dataTable = DataTables::of(User::query());
$request = $dataTable->getRequest();
```

---

<a name="see-also"></a>
## See Also

- [Upgrade Guide](/docs/{{package}}/{{version}}/upgrade) - Migration instructions
- [Installation](/docs/{{package}}/{{version}}/installation) - Getting started
