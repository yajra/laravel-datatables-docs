---
title: "Export Options"
description: "Choose queued export button settings, filenames, spreadsheet formats, storage and token lifetime for Laravel DataTables."
---

# Export Options

<a name="export-types"></a>
<a name="types"></a>
## Export Types

Both buttons support `xlsx` (default) and `csv`. Use `exportType` on the [DataTables button](exports-usage#queued-export). A custom start request can also send `export_type`, which takes precedence. Invalid types return HTTP 422 with an `export_type` validation error.

```php
use Yajra\DataTables\Html\Button;

$button = Button::make([
    'extend' => 'queuedExport',
    'text' => 'Export CSV',
    'exportType' => 'csv',
    'filename' => 'orders.csv',
    'pollInterval' => 3000,
]);
```

<a name="via-livewire-component"></a>
### Via Livewire Component

Use `type` on the [Livewire component](exports-usage#livewire). A filename ending in `.csv` or `.xlsx` sets the file type, so keep the extension and type consistent.

```blade
<livewire:export-button :table-id="$dataTable->getTableId()" type="csv" filename="orders.csv" />
```

<a name="button-options"></a>
## Queued Export Button Options

Pass these keys to `Button::make()` alongside `'extend' => 'queuedExport'`.

| Option | Default | Purpose |
|---|---|---|
| `text` | `Export` | Button label |
| `exportType` | `xlsx` | File format |
| `filename` | DataTable filename | Suggested download name |
| `sheetName` | `Sheet1` | XLSX worksheet name |
| `emailTo` | Unset | Email the file as an attachment |
| `autoDownload` | `true` | Set to `false` to handle the [success event](exports-usage#events) yourself |
| `pollInterval` | `2000` | Milliseconds between status requests, with a minimum of 250 |
| `processingText` | `Exporting…` | Label before the progress percentage |
| `errorText` | `Export failed` | Label shown for three seconds on failure |

Livewire uses `button-name`, `class`, `type`, `filename`, `sheet-name`, `email-to` and `:auto-download`. Automatic downloads default to `false` there. For either button, configure Laravel mail and check that the recipient may receive the export before dispatch.

<a name="filename"></a>
## Download Filename

From Export 13.3.1, omitting `filename` on `queuedExport` uses `$dataTable->getFilename()`. Set a name with `setFilename('orders')` or override the DataTable method below.

```php
protected function filename(): string
{
    return 'orders-'.now()->format('Y-m-d');
}
```

The server strips directories, replaces unsupported characters and applies the selected extension. For example, `orders.xlsx` with `exportType` set to `csv` downloads as `orders.csv`. The stored file uses the batch ID, such as `{batch-id}.csv`. Livewire generates a random download name unless you supply a filename with an extension.

<a name="excel-sheet-name"></a>
## Excel Sheet Name

<a name="via-component-property"></a>
### Via Component Property

Use `'sheetName' => 'Monthly Report'` on the DataTables button or `sheet-name="Monthly Report"` on Livewire. Keep worksheet names within Excel's 31-character limit. CSV files have no worksheets.

<a name="via-datatable-method-override"></a>
### Via DataTable Method Override

The trait reads `sheetName`, then `sheet_name`, then defaults to `Sheet1`. Override `sheetName()` in the DataTable to use a fixed name for every request.

```php
protected function sheetName(): string
{
    return 'Yearly Report';
}
```

<a name="column-formatting"></a>
## Column Formatting

The job reads the HTML builder's columns and skips those marked `exportable(false)`. Use `exportFormat()` for XLSX cell formats. CSV stores values without spreadsheet styles.

<a name="force-text-format-for-numeric-values"></a>
<a name="text-format-preserve-leading-zeroes"></a>
### Preserve Leading Zeroes

Use `'@'` or `NumberFormat::FORMAT_TEXT` to keep codes such as `00123` as text. A mask such as `00000` formats a numeric value for display in Excel.

<a name="numeric-fields-formatting"></a>
### Numeric Fields

Use `'#,##0.00'` for two decimals with thousands separators or `'0.00%'` to display `0.25` as 25.00%.

<a name="date-fields-formatting"></a>
### Date Fields

Date objects use `default_date_format` unless the column supplies a format. For date strings, choose a recognized format such as `mm/dd/yyyy`.

<a name="valid-date-formats"></a>
### Valid Date Formats

The default `date_formats` list combines `mm/dd/yyyy` with PhpSpreadsheet's `NumberFormat::DATE_TIME_OR_DATETIME_ARRAY` and `NumberFormat::TIME_OR_DATETIME_ARRAY`. Extend the list in `config/datatables-export.php` for other date formats.

<a name="custom-export-rendering"></a>
## Custom Export Rendering

Use `exportRender()` to transform a value before formatting. The callback receives the query row and the current field value. For CSV, return the exact text you need, for example a date formatted with PHP.

<a name="complete-example"></a>
## Complete Example

Use these columns in an orders DataTable with `->columns($this->getColumns())`. Import `Yajra\DataTables\Html\Column` and `PhpOffice\PhpSpreadsheet\Style\NumberFormat`.

```php
public function getColumns(): array
{
    return [
        Column::make('order_number')->exportFormat(NumberFormat::FORMAT_TEXT),
        Column::make('total')->exportFormat('#,##0.00'),
        Column::make('order_date')->exportFormat('mm/dd/yyyy'),
        Column::make('status')->exportRender(fn ($row, $value) => ucfirst((string) $value)),
        Column::make('id')->exportable(false),
    ];
}
```

<a name="configuration-reference"></a>
## Configuration Reference

Set these options globally in `config/datatables-export.php`.

| Key | Default | Effect |
|---|---|---|
| `queue` | `env('DATATABLES_EXPORT_QUEUE', null)` | [Queue name](exports-installation#queue) on the default connection |
| `token_ttl` | `1440` | Lifetime in minutes for status and download tokens, with a minimum of one minute |
| `method` | `lazy` | Read rows in chunks or use `cursor` to iterate with a database cursor |
| `chunk` | `1000` | Rows per chunk with `lazy` |
| `disk` | `local` | Writable disk for generating the file |
| `s3_disk` | Empty string | Optional final disk for downloads |
| `mail_from` | `env('MAIL_FROM_ADDRESS', '')` | Sender for emailed reports |
| `default_date_format` | `yyyy-mm-dd` | Default date display |
| `date_formats` | [Recognized formats](#valid-date-formats) | Formats that trigger date conversion |
| `text_formats` | `@` and `General` | Explicit formats that force text values |
| `purge.days` | `1` | File age threshold for [the purge command](exports-purge) |

Token expiry and file cleanup are independent. Schedule the purge command if you want old files removed.

<a name="s3-storage"></a>
## S3 Storage Configuration

Configure an S3-compatible disk in `config/filesystems.php` and set `s3_disk` to its name. The job writes to `disk` first, then uploads the file to `s3_disk` for downloads. The purge command cleans the primary disk only. Configure retention separately on S3.

<a name="related-documentation"></a>
## See Also

[Installation](exports-installation) · [Export Usage](exports-usage) · [Export Columns](export-column)
