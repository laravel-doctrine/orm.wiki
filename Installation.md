Require this package in your `composer.json` and run `composer update`.

```php
"laravel-doctrine/orm": "@dev"
```

After updating composer, add the ServiceProvider to the providers array in `config/app.php`

```php
'LaravelDoctrine\ORM\DoctrineServiceProvider',
```

Optionally you can register the EntityManager facade:

```php
'EntityManager' => 'LaravelDoctrine\ORM\Facades\EntityManager'
```

To publish the config use:

```php
php artisan vendor:publish --tag="config"
```