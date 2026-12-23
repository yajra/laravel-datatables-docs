---
title: "Using DataTables Editor"
description: "Connect DataTables Editor to Laravel routes, authorize actions with policies or gates, and handle validation and batch failures."
---

# Using DataTables Editor

<a name="overview"></a>
## Overview

The DataTable loads rows over GET. Send Editor actions to a POST route backed by a `DataTablesEditor` class. Its `__invoke()` method calls `process()`, which dispatches the requested action and returns JSON.

<a name="supported-actions"></a>
## Supported Actions

| Request action | What Editor does | Default policy method when `$policy` is set |
|---|---|---|
| `create` | Validates each new row with `createRules()` | `create($actor)` |
| `read` | Loads the requested `ids` and sets `DT_RowId` | `view($actor, $row)` |
| `edit` | Finds rows by the keys in `data` and applies `editRules($row)` | `update($actor, $row)` |
| `remove` | Applies `removeRules($row)` and deletes, using soft deletes when available | `delete($actor, $row)` |
| `restore` | Restores a soft-deleted row using the edit rules | `restore($actor, $row)` |
| `forceDelete` | Permanently deletes a row using the remove rules | `forceDelete($actor, $row)` |
| `upload` | Validates the file with `uploadRules()` and stores it | `upload($actor)` |
| Custom action such as `preview` | Calls a registered method or handler in `$customActions` | `preview($actor)` |

<a name="complete-setup-flow"></a>
## Complete Setup Flow

Start with the [Users DataTable](quick-starter#step-3) and [install Editor](editor-installation). This example lets signed-in users edit their own name.

<a name="step-1"></a>
## Step 1. Create the Editor

Run `php artisan datatables:editor Users` and replace the generated example with the following class. The `saving()` hook limits writes to the validated field even if the model allows other attributes.

```php filename=app/DataTables/UsersDataTableEditor.php
<?php

namespace App\DataTables;

use App\Models\User;
use App\Policies\UserEditorPolicy;
use Illuminate\Database\Eloquent\Model;
use Yajra\DataTables\DataTablesEditor;

/** @extends DataTablesEditor<User> */
class UsersDataTableEditor extends DataTablesEditor
{
    protected $model = User::class;

    protected ?string $policy = UserEditorPolicy::class;

    public function editRules(Model $model): array
    {
        return ['name' => ['required', 'string', 'max:255']];
    }

    public function saving(Model $model, array $data): array
    {
        return ['name' => $data['name']];
    }
}
```

<a name="authorization"></a>
## Authorization

**Authorization is opt-in from Editor 13.1.** By default, Editor allows every enabled action even if Laravel has a matching model policy or gate. Set `$policy` as above to apply a [Laravel policy](https://laravel.com/docs/13.x/authorization#writing-policies) to this editor only.

```php filename=app/Policies/UserEditorPolicy.php
<?php

namespace App\Policies;

use App\Models\User;

class UserEditorPolicy
{
    public function view(User $actor, User $row): bool
    {
        return $actor->is($row);
    }

    public function update(User $actor, User $row): bool
    {
        return $this->view($actor, $row);
    }
}
```

This policy allows users to read and update only their own row. Missing default methods deny access even if a named gate matches. Laravel's Gate hooks still run. The route's authentication guard supplies the actor. On public routes, granting guest access to a checked ability requires a gate or policy that accepts a nullable actor.

### Override individual actions

Use `$actionPermissions` on the editor to override the [default mappings](#supported-actions) or check selected actions without setting `$policy`. For example, an editor with public rows could use these overrides.

```php
protected array $actionPermissions = [
    'read' => true,
    'edit' => 'manageAccount',
    'remove' => false,
];
```

- `true` skips the Editor check. `false` rejects the action before lookup, even for an empty batch.
- A string asks Laravel to authorize that ability. Laravel checks the policy method first and can fall back to a named gate. If neither defines the ability, access is denied by default.
- Unlisted actions use `$policy` when set. Otherwise they stay allowed. To use an existing model policy for edits alone, leave `$policy` unset and map `'edit' => 'update'`.

### When checks run

Editor calls `authorizeAction()` against the model class once for `create` and `upload`, before validation or file storage. It checks every resolved row for `read`, `edit`, `remove`, `restore` and `forceDelete`. If the model lacks `restore()`, Editor also checks `edit` before performing a normal update.

Editor checks custom actions against the configured model class before calling the method or resolving the handler. The handler must authorize each row it loads. Without a model or editor policy, a custom action can use a standalone gate. Calling `unguard()` only changes mass assignment.

<a name="failures"></a>
## Failures and Batch Rollback

| Failure | JSON response |
|---|---|
| Authentication required by route middleware | HTTP 401 for unauthenticated JSON requests |
| Permission denied | HTTP 403 or the policy's status, such as 404, with `action`, empty `data` and an escaped message in `error` |
| Create, edit or restore validation | HTTP 422 with `fieldErrors` |
| Remove or force-delete validation, missing write target or failing hook | HTTP 400 with `error` |
| Upload validation | HTTP 200 with `fieldErrors` for the upload field |

A denied read returns no partial results. For `create`, `edit`, `remove`, `restore` and `forceDelete`, a single denial, validation failure or exception rolls back the whole action and returns empty `data`. Editor leaves an existing outer transaction open. Nested rollback requires database savepoints.

<a name="step-2"></a>
## Step 2. Configure the Model and Query

Make `name` [fillable on the User model](editor-model). The Editor policy covers the POST endpoint. Scope the GET listing separately in `UsersDataTable::query()` and keep `setRowId('id')` in `dataTable()` so Editor receives each model's key.

```php
public function query(User $model): QueryBuilder
{
    return $model->newQuery()->whereKey(auth()->id());
}
```

<a name="step-3"></a>
## Step 3. Register the Routes

```php filename=routes/web.php
use App\DataTables\UsersDataTable;
use App\DataTables\UsersDataTableEditor;
use Illuminate\Support\Facades\Route;

Route::get('/users', fn (UsersDataTable $table) => $table->render('users.index'))
    ->middleware('auth')->name('users.index');

Route::post('/users/editor', UsersDataTableEditor::class)
    ->middleware('auth')->name('users.editor');
```

If you use a controller, inject `UsersDataTableEditor $editor` and return `$editor->process($request)` from the POST action.

<a name="step-4"></a>
## Step 4. Load the Frontend Assets

Follow the [Vite setup](quick-starter#step-2) for global jQuery, DataTables, Buttons and Select. Load your licensed Editor assets before initializing the table. The default Editor Blade template sets the `X-CSRF-TOKEN` header for jQuery requests.

<a name="step-5"></a>
## Step 5. Configure the Editor Button

Import `Yajra\DataTables\Html\Editor\Editor` and `Yajra\DataTables\Html\Editor\Fields\Text` in the Quick Starter's `UsersDataTable`. Replace its `html()` method. The button references the default instance name `editor`.

```php
public function html(): HtmlBuilder
{
    return $this->builder()
        ->setTableId('users-table')
        ->columns($this->getColumns())
        ->minifiedAjax(route('users.index'))
        ->selectStyleSingle()
        ->layout(['topStart' => 'buttons'])
        ->editor(Editor::make()
            ->ajax(['url' => route('users.editor'), 'type' => 'POST'])
            ->fields([Text::make('name')]))
        ->buttons([Button::make('edit')->editor('editor')]);
}
```

<a name="step-6"></a>
## Step 6. Render in Blade

The builder initializes both Editor and the table. Select your row and click **Edit** to change your name.

```blade filename=resources/views/users/index.blade.php
@extends('layouts.app')

@section('content')
    {{ $dataTable->table() }}
@endsection

@push('scripts')
    {{ $dataTable->scripts(attributes: ['type' => 'module']) }}
@endpush
```

<a name="frontend-generator"></a>
## Frontend Generator

For a custom JavaScript setup, use the [Editor Generator](https://editor.datatables.net/generator/index). Initialize the table only once.

<a name="see-also"></a>
## See Also

[Editor Tutorial](editor-tutorial) · [Validation Rules](editor-rules) · [Event Hooks](editor-events) · [Editor Fields](editor-fields)
