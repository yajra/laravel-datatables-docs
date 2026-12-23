---
title: Error Handler
description: Choose when Laravel handles an exception and when DataTables returns an error message in JSON.
---

# Error Handler

If a table shows an Ajax error only after you turn off debugging, check `datatables.error`. With the default setting, Laravel handles exceptions in production. Set a friendly message to return a DataTables JSON response instead.

<a name="config"></a>
## Configuration

The package reads this setting from `config/datatables.php`.

```php
'error' => env('DATATABLES_ERROR', null),
```

<a name="available-options"></a>
## Available Options

| `datatables.error` | Debug off | Debug on |
| --- | --- | --- |
| `null` (default) | Rethrow the original exception | Return exception details in `error` |
| `'throw'` | Rethrow the original exception | Rethrow the original exception |
| Message or translation key | Return the translated message in `error` | Return the translated message in `error` |

These options apply to exceptions caught while the engine builds the response. Laravel still handles failures outside that step, such as a request rejected by middleware.

<a name="null"></a>
## Default Behavior

With `APP_DEBUG=false` and no configured message, Laravel's exception handler determines the HTTP status and body. An unhandled server error can produce HTTP 500 with a generic message. The client may show an Ajax error because the response lacks the DataTables `error` field.

With `APP_DEBUG=true`, DataTables logs the exception and includes its message in the response. Keep [debugging](/docs/{{package}}/{{version}}/debugger) off in production.

<a name="custom"></a>
## Custom Message

For a message that works with debugging disabled, set these values in `.env` and refresh any cached configuration.

```dotenv
APP_DEBUG=false
DATATABLES_ERROR="We could not load the table. Please try again."
```

DataTables logs the exception and returns HTTP 200 with an empty data array. The draw counter comes from the request. The total depends on how far processing got before the failure.

```json
{
    "draw": 24,
    "recordsTotal": 200,
    "recordsFiltered": 0,
    "data": [],
    "error": "We could not load the table. Please try again."
}
```

For a localized message, set `DATATABLES_ERROR=messages.table_unavailable` and define `table_unavailable` in your application's `lang/en/messages.php` and other locale files. DataTables passes the configured string to Laravel's `__()` helper.

<a name="throw"></a>
## Let Laravel Handle Exceptions

Use `DATATABLES_ERROR=throw` to send the original exception to your application's handler even during development. Match the actual exception type there, such as `Illuminate\Database\QueryException` for a failed query.

<a name="see-also"></a>
## See Also

- [Debugging Mode](/docs/{{package}}/{{version}}/debugger)
- [General Settings](/docs/{{package}}/{{version}}/general-settings#error)
