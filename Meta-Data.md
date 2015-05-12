### Annotations

This package supports Doctrine annotations meta data and can be enabled inside the config. 

### XML

This package supports Doctrine xml meta data and can be enabled inside the config. 

### YAML

This package supports Doctrine yml meta data and can be enabled inside the config. 

### Extending meta data

You can extend existing meta data configurations
```php
MetaDataManager::extend('annotations', function(Doctrine\ORM\Configuration $driver) {
    $driver->setAutoGenerateProxyClasses(true);

    return $driver;
});
```

### Adding custom meta data configurations

You can easily add custom meta data configurations, this should implement `Doctrine\ORM\Configuration`
```php
MetaDataManager::extend('custom', function() {
    return Setup::createAnnotationMetadataConfiguration([
        app_path(),
        // more settings
    ]);
});
```

Alternatively you can extend using a class, this should implement `Brouwers\LaravelDoctrine\Configuration\MetaData\MetaData`
```php
MetaDataManager::extend('custom', CustomMetaData::class);
```