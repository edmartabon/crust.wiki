### Use
Add ``Crust`` to your module by using ``Human`` facade or use namespace

```php
use Human;
```
Or 
```php
use Crust\Contracts\HumanInterface;
```

### Register new user
Add new user by using human or humaninterface
```php
public function store(HumanInterface $human, Request $request)
{
    return $human->add([
        'email'    => $request['email'],
        'username' => $request['username'],
        'password' => $request['secret word']
    ])
    ->modifyHumanRole([
        'administrator',
        'manager'
    ])
    ->modifyHumanPermit([
        'user.create',
        'user.update',
        'user.delete'
    ])
    ->modifyHumanBan([
        'user.delete'
    ])
    ->get();
}
```

### Get User
Get user by id
```php
public function show(HumanInterface $human, $id)
{
    return $human->get($id);
}
```
Get all user 
```php
public function index(HumanInterface $human)
{
    return $human->getAll($id);
}
```


### Modify User
To edit user information 

```php
public function update(HumanInterface $human, Request $request, $id)
{
    return $human->modify([
        'username' => $request['username'],
        'password' => $request['secret word']
    ], $id)->get();
}
```

### Delete User
Delete user account

```php
public function destroy(HumanInterface $human, $id)
{
    return $human->delete($id);
}
```

## Role

### Add Role
```php
public function store(HumanInterface $human, Request $request)
{
    return $human->addRole([
        'role_name'    => $request['role_name'],
        'permit_codes' => [
            'user.create',
            'user.view',
            'user.update',
            'user.delete'
        ]
    ])->getRole();
}
```

### Modify Role
```php
public function update(HumanInterface $human, Request $request, $id)
{
    return $human->modifyRole([
        'role_name'    => $request['role_name'],
        'permit_codes' => [
            'user.create',
            'user.update',
            'user.delete'
        ]
    ], $id)->getRole();
}
```

### get Role
Get All role
```php
public function index(HumanInterface $human)
{
    return $human->getAllRole();
}
```

Get role by id
```php
public function show(HumanInterface $human)
{
    return $human->getRole($id);
}
```

### Delete Role
```php

public function destroy(HumanInterface $human, $id)
{
    return $human->deleteRole($id);
}
```

## Permit

### Add Permit
```php
public function store(HumanInterface $human, Request $request)
    {
    return $human->addPermit([
        'permit_name' => $request['permit_name'],
        'permit_code' => $request['permit_code']
    ])->getPermit();
}
```

### Modify Permit
```php
public function update(HumanInterface $human, Request $request, $id)
    {
    return $human->modifyPermit([
        'permit_name' => $request['permit_name'],
        'permit_code' => $request['permit_code']
    ], $id)->getPermit();
}
```

### Get Permit
Get All Permit 
```php
public function index(HumanInterface $human)
{
    return $human->getAllPermit();
}
```

Get permit by Id
```php
public function show(HumanInterface $human, $id)
{
    return $human->getAllPermit($id);
}
```

## Delete permit
```php
public function destroy(HumanInterface $human, $id)
{
    return $human->deletePermit($id);
}
```