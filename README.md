# Laravel Policies - Complete Guide (All-in-One)

This document explains how to work with Laravel Policies from creation to usage in controllers, views, and middleware.
---

## 1. What is a policy?

A policy is a class that groups authorization rules for a specific model.

Examples:
- `RestaurantPolicy` -> authorization logic for `Restaurant`
- `PostPolicy` -> authorization logic for `Post`

Policies centralize authorization and keep controllers and views clean.

---

## 2. Create a policy

Assuming a model named `Restaurant`:

```bash
php artisan make:policy RestaurantPolicy --model=Restaurant
```

This generates:

```
app/Policies/RestaurantPolicy.php
```

---

## 3. Register the policy (if required)

Laravel 11+: policies are auto-discovered. For older versions, register manually:

```php
// app/Providers/AuthServiceProvider.php

use App\Models\Restaurant;
use App\Policies\RestaurantPolicy;

protected $policies = [
    Restaurant::class => RestaurantPolicy::class,
];
```

---

## 4. Define authorization rules

Open `app/Policies/RestaurantPolicy.php`.

Example rule: only the owner of the restaurant can update or delete it.

```php
<?php

namespace App\Policies;

use App\Models\Restaurant;
use App\Models\User;

class RestaurantPolicy
{
    public function view(User $user, Restaurant $restaurant): bool
    {
        return true;
    }

    public function create(User $user): bool
    {
        return true;
    }

    public function update(User $user, Restaurant $restaurant): bool
    {
        return $user->id === $restaurant->user_id;
    }

    public function delete(User $user, Restaurant $restaurant): bool
    {
        return $user->id === $restaurant->user_id;
    }
}
```

Each method name corresponds to an ability (`view`, `create`, `update`, `delete`, etc.).

---

## 5. Use policies in controllers

### 5.1 Using `$this->authorize()`

```php
use App\Models\Restaurant;

class RestaurantController extends Controller
{
    public function edit(Restaurant $restaurant)
    {
        $this->authorize('update', $restaurant);

        return view('restaurants.edit', compact('restaurant'));
    }

    public function update(Request $request, Restaurant $restaurant)
    {
        $this->authorize('update', $restaurant);

        $restaurant->update($request->all());

        return redirect()->route('restaurants.show', $restaurant);
    }

    public function destroy(Restaurant $restaurant)
    {
        $this->authorize('delete', $restaurant);

        $restaurant->delete();

        return redirect()->route('restaurants.index');
    }
}
```

If the user is not authorized, Laravel automatically throws a 403 Forbidden.

### 5.2 Using `authorizeResource()` (optional)

```php
use App\Models\Restaurant;

class RestaurantController extends Controller
{
    public function __construct()
    {
        $this->authorizeResource(Restaurant::class, 'restaurant');
    }
}
```

Automatic mapping:

| Controller method | Policy method |
| --- | --- |
| index | viewAny |
| show | view |
| create | create |
| store | create |
| edit | update |
| update | update |
| destroy | delete |

---

## 6. Use policies in Blade views

### 6.1 `@can`

```blade
@can('update', $restaurant)
    <a href="{{ route('restaurants.edit', $restaurant) }}">
        Edit
    </a>
@endcan
```

### 6.2 `@cannot`

```blade
@cannot('delete', $restaurant)
    <p>You are not allowed to delete this restaurant.</p>
@endcannot
```

### 6.3 `@canany`

```blade
@canany(['update', 'delete'], $restaurant)
    <div>
        @can('update', $restaurant)
            <a href="{{ route('restaurants.edit', $restaurant) }}">Edit</a>
        @endcan

        @can('delete', $restaurant)
            <form method="POST" action="{{ route('restaurants.destroy', $restaurant) }}">
                @csrf
                @method('DELETE')
                <button>Delete</button>
            </form>
        @endcan
    </div>
@endcanany
```

---

## 7. Use policies with middleware

### 7.1 Route middleware (`can`)

```php
use App\Http\Controllers\RestaurantController;

Route::middleware('auth')->group(function () {
    Route::get('/restaurants/{restaurant}/edit', [RestaurantController::class, 'edit'])
        ->middleware('can:update,restaurant');

    Route::delete('/restaurants/{restaurant}', [RestaurantController::class, 'destroy'])
        ->middleware('can:delete,restaurant');
});
```

The second argument (`restaurant`) must match the route parameter name.

### 7.2 Controller middleware

```php
class RestaurantController extends Controller
{
    public function __construct()
    {
        $this->middleware('can:update,restaurant')->only(['edit', 'update']);
        $this->middleware('can:delete,restaurant')->only('destroy');
    }
}
```