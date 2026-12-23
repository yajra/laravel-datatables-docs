---
title: "Export Plugin Installation"
description: "Install Laravel DataTables Export 13, publish the queuedExport button and configure Laravel job batches, storage and a queue worker."
---

# Export Plugin Installation

[Laravel DataTables Export](https://github.com/yajra/laravel-datatables-export) writes filtered rows to XLSX or CSV in a queued job. From version 13.3, the [DataTables button](exports-usage#queued-export) works without Livewire. The [Livewire component](exports-usage#livewire) is optional.

<a name="installation"></a>
## Quick Installation

Use PHP 8.3 or later with Laravel 13. Composer installs Laravel DataTables Buttons, OpenSpout and PhpSpreadsheet. OpenSpout 5 requires PHP 8.4 or later. PHP 8.3 applications can use the supported 4.x release.

```bash
composer require yajra/laravel-datatables-export:"^13"
php artisan vendor:publish --tag=datatables-export
```

Publishing copies the configuration, views and `public/vendor/datatables/dataTables.queuedExport.js`. The button needs the full jQuery build with Ajax, DataTables and the Buttons extension. With Laravel DataTables Vite 1.x, follow [Quick Starter step 2](quick-starter#step-2) to expose jQuery globally and call `DataTable.use(jQuery)`.

<a name="queue-setup"></a>
<a name="queue"></a>
## Queue Setup

The plugin uses [Laravel job batches](https://laravel.com/docs/13.x/queues#job-batching). Check your migrations first. With the default database batch repository you need `job_batches`. The database queue driver also needs `jobs`.

Generate only missing migrations, then run `php artisan migrate`.

```bash
php artisan make:queue-batches-table
php artisan make:queue-table
```

Use an asynchronous connection for background processing. For example, set the following in `.env` to run exports on a dedicated queue.

```dotenv
QUEUE_CONNECTION=database
DATATABLES_EXPORT_QUEUE=exports
```

Start a [worker](https://laravel.com/docs/13.x/queues#running-the-queue-worker) that listens to the same queue.

```bash
php artisan queue:work --queue=exports
```

`DATATABLES_EXPORT_QUEUE` sets the **queue name** on the application's default connection. Leave it unset to use that connection's default queue and run `php artisan queue:work`.

<a name="configuration"></a>
## Configuration

The worker needs a writable local path on `datatables-export.disk`. Make the files accessible to the web process or configure a [final S3 disk](exports-options#s3-storage). Share the cache between the worker and web process for row-by-row progress updates.

Review [the settings in `config/datatables-export.php`](exports-options#configuration-reference) to adjust chunk size, link lifetime and file retention.

<a name="next-steps"></a>
## Next Steps

[Add the queuedExport button](exports-usage#queued-export) · [Choose export columns](export-column) · [Schedule file cleanup](exports-purge)
