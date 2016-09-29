Package need:
* laravel 5
* PHP 5.4+

### 1. Package Configuration
  * Install via composer - edit your ```composer.json``` to require the package.

    ```json
"require": {
        "edmartabon/crust": "1.*"
}
```
    Then run ```composer update``` in your terminal to pull it in.

  * Install via terminal:

    ```composer require edmartabon/crust```

### 2. Laravel Configuration

1. Add service provider to the ```providers``` array in your ``config/app.php``
  
  ```php
    Crust\Providers\CrustServiceProvider::class
```

2. Also in the ``config/app.php`` config file, under the aliases array add ```Human``` facade.

  ```php
'Human' => Crust\Support\Facades\Human::class
```

3. Add middleware to the ```$routeMiddleware``` array in your ``app/Http/Kernel.php``

  ```php
'crust' => \Crust\Middlewares\Crust::class
```

4. Publish crust config using command:

  ```php artisan vendor:publish --tag=crust```

5. Remove ``2014_10_12_000000_create_users_table.php`` to your ``database/migrations``

6. Migrate crust migration using command:

  ```php artisan migrate```

7. Then add default crust user using command:

  ```php artisan crust:seed```

You can visit crust page using /login.

  username: 
``administrator``
  
  password: 
``1234``