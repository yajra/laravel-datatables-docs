---
title: Search Eloquent Relationships
description: Map DataTables columns to eager-loaded relationships and keep parent rows distinct when filtering and ordering.
---

# Search Eloquent Relationships

Use `data` for the value the browser displays and `name` for the relationship and database column the server should search or order.

<a name="setup-and-searching"></a>
## Setup and Searching

Suppose each user has many posts. Load the posts and select the user columns explicitly.

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;
use Yajra\DataTables\Facades\DataTables;

Route::get('user-data', function () {
    $users = User::with('posts')->select('users.*');

    return DataTables::eloquent($users)
        ->addColumn('titles', fn (User $user) => $user->posts->pluck('title')->implode(', '))
        ->toJson();
});
```

The browser displays `titles`, while `posts.title` tells the server which related column to use.

```javascript
new DataTable('#users-table', {
    serverSide: true,
    ajax: '/user-data',
    columns: [
        { data: 'id', name: 'users.id' },
        { data: 'name', name: 'users.name' },
        { data: 'titles', name: 'posts.title' }
    ]
});
```

<a name="to-many"></a>
## Filtering and Ordering Multiple Related Rows

In core 13.3.4, filtering a to-many column such as `posts.title` can match several posts while returning the user only once. For a query like the one above, ordering uses one non-NULL title per user. Ascending order uses the first title alphabetically and descending order uses the last.

For example, Ada has posts titled *Apple* and *Zebra*. Ben has one titled *Mango*. Ada comes first in either direction. If a **column search** matches only *Mango* and *Zebra*, ascending order puts Ben first because *Apple* no longer participates in the sort.

The ranked query respects eager-load constraints and uses the parent key to break ties across pages. It requires window functions. MySQL 5.7 and some query shapes, including grouped queries and unions, use a join fallback. If you need a specific aggregate or ordering rule, define an [orderColumn()](/docs/{{package}}/{{version}}/order-column) callback.

<a name="table-aliases"></a>
## Table Aliases

Keep `select('users.*')` when a search or sort can add a join. Otherwise, an `id` from the related table can overwrite the user's `id` in the response. If you only need a few fields, select them with qualified names such as `users.id` and `users.name`.

<a name="nested-relationships"></a>
## Nested Relationships

Declare the full path on the root query. For a post's author and their roles, use `Post::with('user.roles')->select('posts.*')` and set the column name to `user.roles.name`. Core also recognizes snake_case names for camelCase relationships, such as `author_profile.name` for `with('authorProfile')`.

Loading `roles` only inside the `user` eager-load callback can populate the display data while leaving the full path unavailable to automatic search. If results must be limited to a particular subset, apply the same condition explicitly in a [custom filter](/docs/{{package}}/{{version}}/filter-column). In particular, a nested eager-load constraint alone may not restrict global search.

```php
use App\Models\Post;
use Illuminate\Database\Eloquent\Builder;
use Yajra\DataTables\Facades\DataTables;

$posts = Post::with([
    'user.roles' => fn ($roles) => $roles->where('active', true),
])->select('posts.*');

return DataTables::eloquent($posts)
    ->filterColumn('user.roles.name', function (Builder $posts, string $keyword) {
        $posts->whereHas('user.roles', fn (Builder $roles) => $roles
            ->where('active', true)
            ->where('name', 'like', "%{$keyword}%"));
    })
    ->toJson();
```

The filter key must match the client column's `name`. For a polymorphic relationship, use `whereHasMorph()` if the condition depends on a specific model type.

<a name="see-also"></a>
## See Also

- [Eloquent Engine](/docs/{{package}}/{{version}}/engine-eloquent)
- [Enable Eager Join Aliases](/docs/{{package}}/{{version}}/enable-eager-join-aliases)
- [Manual Search](/docs/{{package}}/{{version}}/manual-search)
