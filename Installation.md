Require this package in your `composer.json` and run `composer update`.

```php
"brouwers/laravel-doctrine": "~1.0.0"
```

After updating composer, add the ServiceProvider to the providers array in `config/app.php`

```php
'Brouwers\LaravelDoctrine\DoctrineServiceProvider',
```

Optionally you can register the EntityManager facade:

```php
'EntityManager' => 'Brouwers\LaravelDoctrine\Facades\EntityManager'
```

To publish the config use:

```php
php artisan vendor:publish --tag="config"
```