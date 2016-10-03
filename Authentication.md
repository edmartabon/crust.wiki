### Use
Add ``Crust`` to your module by using ``Human`` facade or use namespace

```php
use Human;
```
Or 
```php
use Crust\Contracts\HumanInterface;
```

### Authentication
Example authentication
```php
public function authenticate(HumanInterface $human, Request $request)
{
    return $human->auth([
        'username' => $request['username'],
        'password' => $request['password']
    ]);
}
```

to get the result of authentication

```php
public function authenticate(HumanInterface $human, Request $request)
{
    $human = $human->auth([
        'username' => $request['username'],
        'password' => $request['password']
    ], false);

    if($human){
        // Do something
    }
}
```

To check if user is authenticated 
```php
if (Human::isAuth()) {
   // Do Something
}
```

### Successful Login

In your ``redirect`` array found in ``config/crust.php``. After successful login you can navigate user to specific page base on it's role.

```php
'redirect' => [
    'administrator' => '/crust',
    'manager'       => '/manager',
],
```

### Logout

To logout user 

```php
Human::logout();
```