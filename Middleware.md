## Important
All route must require to wrap with middleware group ``web``

```php
Route::group(['middleware' => ['web']], function() {
   // include all route here
});
```

### Middleware Role

set your route with role permission.


```php
Route::group(['middleware' => ['web']], function() {
   Route::get('/manager', 'managerController@index')->middleware('crust:manager');
});
```

### Middleware Permit
Set route to specific user only. use tilde ``~`` to set permit code to the middleware.

```php
Route::group(['middleware' => ['web']], function() {
   Route::get('/manager', 'managerController@index')->middleware('crust:~user.update');
});
```

### Role and Permit Middleware
You can use role and permit in the same middleware.

```php
Route::group(['middleware' => ['web']], function() {
   Route::get('/manager', 'managerController@index')->middleware('crust:manager,~user.create');
});
```

### Multiple Permission

```php
Route::group(['middleware' => ['web']], function() {
   Route::get('/manager', 'managerController@index')->middleware('crust:manager,assistant,~user.create,~user.update');
});
```

### Group Permission
```php
Route::group(['middleware' => ['web', 'crust:manager,assistant,~user.create,~user.update']], function() {
   Route::get('/manager', 'managerController@index');
});
```