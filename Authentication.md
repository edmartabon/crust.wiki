### Authentication
Add ``Crust`` to your module by using ``Human`` facade or use namespace

```php
use Crust\Contracts\HumanInterface;
```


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


### Successful Login

In your ``redirect`` array found in ``config/crust.php`` You can redirect the user to the specific page base of his role after successful login

```php
'redirect' => [
    'administrator' => '/crust',
    'manager'       => '/manager',
],