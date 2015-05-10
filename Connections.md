### Default setup

Out of the box the database connections configured in `database.php` config are supported (`mysql`, `sqlite`, `pqsql`, `sqlsrv`). 
By simply changing the `database.default` setting you swap the database connection for Doctrine as well.
The additional settings per connection are applied by default.

### Extending connections

You can extend existing connections and return a custom array of settings 
```php
ConnectionManager::extend('mysql', function() {
    return [
        'driver' => 'pdo_mysql',
        // more settings
    ];
});
```

You can find the available connection parameters inside the Doctrine documentation: http://doctrine-dbal.readthedocs.org/en/latest/reference/configuration.html

### Adding custom connections

You can easily add custom connections:
```php
ConnectionManager::extend('pdo_oci', function() {
    return [
        'driver' => 'pdo_oci',
        // more settings
    ];
});
```

Alternatively you can return a class. This class should implement `Brouwers\LaravelDoctrine\Configuration\Connections\Connection`
```php
ConnectionManager::extend('pdo_oci', function() {
    return new OciConnection([
        'host' => 'host'
    ]);
});
```

Or you can pass the class as string. This class should implement `Connection` as well.
```php
ConnectionManager::extend('pdo_oci', 'OciConnection');
```

Now you can set `database.default` setting to `pdo_oci` to use this connection.
