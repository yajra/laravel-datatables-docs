---
title: Installation
description: Install and configure Laravel DataTables in your Laravel application
---

# Installation

This guide covers how to install Laravel DataTables packages using Composer.

---

<a name="requirements"></a>
## Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| PHP | 8.3+ | Required |
| Laravel | 13.x | Latest stable |
| DataTables.js | 3.1.5+ for the Vite 1.x adapter | Use the 0.x adapter for an existing DataTables 1 or 2 application. |

---

<a name="installation"></a>
## Installation Methods

### Option 1: Core Package Only

Install the core package when you need basic DataTables functionality:

```bash
composer require yajra/laravel-datatables-oracle:"^13"
```

### Option 2: All-in-One Package

Use the all-in-one installer when you need most DataTables plugins (Buttons, HTML Builder):

```bash
composer require yajra/laravel-datatables:"^13"
```

> [!TIP]
> The all-in-one package includes HTML Builder, Buttons, and other commonly used plugins.

---

<a name="quick-install-all-in-one"></a>
## Quick Install All-in-One

The Composer package includes Core, HTML Builder, Buttons, Editor, Export and Fractal. Install browser assets separately. The [Quick Starter](/docs/{{package}}/{{version}}/quick-starter#step-2) uses HTML Builder's generated script, which needs jQuery.

```bash
composer require yajra/laravel-datatables:"^13"
npm i -D laravel-datatables-vite@^1 jquery@^3 bootstrap@^5 @popperjs/core bootstrap-icons
```

For an existing app, follow the [upgrade guide](/docs/{{package}}/{{version}}/upgrade#v13) to update compatible versions of Core and Buttons together.

<a name="configuration"></a>
## Configuration

Publishing is optional. To customize the defaults, run the following command.

```bash
php artisan vendor:publish --tag=datatables
```

In `config/datatables.php`, look under `search` for search options. The `max_length`, `error` and `nulls_last_sql` settings are top-level keys. See [General Settings](/docs/{{package}}/{{version}}/general-settings) for the defaults and database-specific examples.

---

<a name="package-structure"></a>
## Package Structure

Laravel DataTables is split into multiple packages:

```
laravel-datatables/
├── Core Package (required)
│   └── yajra/laravel-datatables-oracle
│
├── HTML Builder (optional)
│   └── yajra/laravel-datatables-html
│
├── Buttons (optional)
│   └── yajra/laravel-datatables-buttons
│
├── Editor (the JavaScript client requires a license)
│   └── yajra/laravel-datatables-editor
│
├── Export (optional)
│   └── yajra/laravel-datatables-export
│
└── Fractal (optional)
    └── yajra/laravel-datatables-fractal
```

---

<a name="next-steps"></a>
## Next Steps

<div class="grid md:grid-cols-2 gap-4">

**[Quick Starter →](/docs/{{package}}/{{version}}/quick-starter)**
Get up and running in 15 minutes with a complete example.

**[HTML Builder →](/docs/{{package}}/{{version}}/html-builder)**
Learn about the HTML Builder plugin for generating tables.

**[Buttons Plugin →](/docs/{{package}}/{{version}}/buttons-installation)**
Add export functionality (Excel, CSV, PDF).

</div>
