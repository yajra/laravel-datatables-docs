---
title: "Export Usage"
description: "Queue filtered XLSX or CSV exports from a DataTables button, monitor progress and download files with or without Livewire."
---

# Export Usage

<a name="prerequisites"></a>
## Prerequisites

[Install the Export plugin](exports-installation), configure job batches and start a worker on the export queue. Both buttons use the same DataTable service and export all matching rows across pages.

<a name="setup"></a>
## Basic Setup

Add `WithExportQueue` to a DataTable that uses an Eloquent or query builder source. Keep the table's GET route pointed at `render()` so the trait can handle export requests. Apply your access rules to the route and scope the data in `query()`.

```php filename=routes/web.php
use App\DataTables\UsersDataTable;
use Illuminate\Support\Facades\Route;

Route::get('/users', fn (UsersDataTable $table) => $table->render('users.index'))
    ->middleware('auth');
```

<a name="queued-export"></a>
## DataTables Button Without Livewire

The `queuedExport` button is available from Export 13.3. This example uses the [DataTable filename fallback](exports-options#filename) added in 13.3.1.

```php filename=app/DataTables/UsersDataTable.php
<?php

namespace App\DataTables;

use App\Models\User;
use Illuminate\Database\Eloquent\Builder as QueryBuilder;
use Yajra\DataTables\EloquentDataTable;
use Yajra\DataTables\Html\Builder as HtmlBuilder;
use Yajra\DataTables\Html\Button;
use Yajra\DataTables\Html\Column;
use Yajra\DataTables\Services\DataTable;
use Yajra\DataTables\WithExportQueue;

class UsersDataTable extends DataTable
{
    use WithExportQueue;

    public function query(User $model): QueryBuilder
    {
        return $model->newQuery();
    }

    public function dataTable(QueryBuilder $query): EloquentDataTable
    {
        return new EloquentDataTable($query);
    }

    public function html(): HtmlBuilder
    {
        return $this->builder()
            ->setTableId('users-table')
            ->columns([Column::make('name'), Column::make('email')])
            ->minifiedAjax()
            ->layout(['topStart' => 'buttons'])
            ->buttons([
                Button::make([
                    'extend' => 'queuedExport',
                    'text' => 'Export Excel',
                    'exportType' => 'xlsx',
                    'sheetName' => 'Users',
                ]),
            ]);
    }

    protected function filename(): string
    {
        return 'users-report';
    }
}
```

Load the published script **after jQuery, DataTables and Buttons** and before the table initializes. With the [Vite 1.x setup](quick-starter#step-2), place this in `users.index` and render the scripts stack after the application's Vite entry point.

```blade filename=resources/views/users/index.blade.php
@extends('layouts.app')

@section('content')
    {{ $dataTable->table() }}
@endsection

@push('scripts')
    <script type="module" src="{{ asset('vendor/datatables/dataTables.queuedExport.js') }}"></script>
    {{ $dataTable->scripts(attributes: ['type' => 'module']) }}
@endpush
```

Filter the table and click **Export Excel**. The button displays progress and downloads `users-report.xlsx` when the batch finishes. See [button options](exports-options#button-options) for CSV, filenames and manual downloads.

<a name="how-it-works"></a>
<a name="request-lifecycle"></a>
## Request Lifecycle

1. **Start.** The button sends an Ajax GET with `action=queuedExportStart`, the current table parameters and the export options. `queuedExportStart()` queues a batch and returns HTTP 202 with `id`, `status`, `progress`, `status_url` and `download_url`. Custom clients must send `X-Requested-With: XMLHttpRequest`. Unsupported file types return HTTP 422.
2. **Poll.** The button follows `status_url` every two seconds while the status is `pending`. `queuedExportStatus()` returns the same fields. The worker caches progress based on rows written, capped at 99% until completion. If the cache is unavailable, polling still reports batch progress.
3. **Download.** On `finished`, progress reaches 100% and the button follows `download_url`. On `failed`, it stops polling and displays an error. `queuedExportDownload()` returns HTTP 409 for unfinished or failed batches and HTTP 404 for a missing file.

The worker rebuilds the query with the table's search, filters and ordering, skips pagination and writes the exportable columns.

Use the returned URLs as supplied. They contain only the action (`queuedExportStatus` or `queuedExportDownload`) and an encrypted `export_token`. Tokens are valid for **1,440 minutes** by default, including time spent waiting in the queue. Set `token_ttl` in [the configuration](exports-options#configuration-reference) to change this.

Exports started by a signed-in user require the same user for both URLs. Guest links have no user restriction. Missing, invalid, expired or mismatched tokens and missing batches return HTTP 404.

<a name="events"></a>
## Progress and Events

The button fires `datatables-export:start`, `datatables-export:progress`, `datatables-export:success` and `datatables-export:error` on the table. These events bubble. For example, set `autoDownload` to `false` and show a download link on success.

```html
<a id="download" hidden>Download report</a>
<script type="module">
    const link = document.querySelector('#download');

    document.querySelector('#users-table').addEventListener('datatables-export:success', (event) => {
        link.href = event.detail.export.download_url;
        link.hidden = false;
    });
</script>
```

Read `event.detail.export` for the response or `event.detail.error` on failure. Each event also includes `event.detail.config`. JavaScript button callbacks `onStart`, `onProgress`, `onSuccess` and `onError` receive `(dt, payload, config)`, with the error as the second argument on failure.

For either button, Laravel listeners can handle `ExportStarted`, `ExportCompleted` and `ExportFailed` in `Yajra\DataTables\Events`. Each event exposes `batchId`, `dataTable` (class name), `user` (ID or null), `type`, `disk`, `storedFilename` and `downloadFilename`. `ExportFailed` also includes a nullable `exception`.

<a name="livewire"></a>
## Optional Livewire Button

Install Livewire with `composer require livewire/livewire` if you want a separate Blade button. Keep `WithExportQueue`, the table and its generated scripts. Omit the `queuedExport` button and its published script, then place this component beside the table.

```blade
<livewire:export-button
    :table-id="$dataTable->getTableId()"
    type="csv"
    filename="users.csv"
    button-name="Export CSV"
/>
```

The component sends an Ajax GET with `action=exportQueue`. The `exportQueue()` method returns a batch ID. Livewire polls the batch and shows a download link by default. Set `:auto-download="true"` to download automatically. This flow uses Livewire for the download and skips the token URLs.

<a name="troubleshooting"></a>
## Troubleshooting

- **Unknown button type** — Check that the published file loads after global jQuery and Buttons, and that the layout includes `buttons`.
- **Stuck on pending** — Check the [worker's queue name](exports-installation#queue) and verify that the table's Ajax URL accepts GET requests through `render()`.
- **Missing download** — Check token expiry, file retention and whether the web process can read the worker's disk.

<a name="see-also"></a>
## See Also

[Export Options](exports-options) · [Export Columns](export-column) · [Export Purge](exports-purge)
