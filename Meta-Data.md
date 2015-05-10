### Annotations

This package supports Doctrine annotations meta data and can be enabled inside the config. 

### XML

This package supports Doctrine xml meta data and can be enabled inside the config. 

### YAML

This package supports Doctrine yml meta data and can be enabled inside the config. 

### Extending meta data

You can extend existing meta data configurations
```php
MetaDataManager::extend('annotations', function($driver) {
    $config = $driver->getConfig();

    // manipulate the annotation config

    return $driver;
});
```

### Adding custom meta data configurations

You can easily add custom meta data configurations:
```php
MetaDataManager::extend('custom', function() {
    return Setup::createAnnotationMetadataConfiguration([
        app_path()
    ]);
});
```