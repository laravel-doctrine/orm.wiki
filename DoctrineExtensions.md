## DoctrineExtensions behavioral extensions [Gedmo Extensions](https://packagist.org/packages/gedmo/doctrine-extensions)

Start by requiring the package in your `composer.json` and running `composer update`.

```
"larvel-doctrine/extensions": "@dev"
```

Next add the Gedmo Extensions service provider to your `app.php` configuration.

```
...
'LaravelDoctrine\ORM\GedmoExtensionsServiceProvider'
...
```

Now you can add and use any of the supported extensions in your `doctrine.php` configuration in the `'extensions'` section.

* Timestampable
* SoftDeleteable
* Sluggable
* Sortable
* Tree
* Loggable
* Blameable
* IpTraceable
* Translatable

Here is an example for implementing the Timestampable extension in your project.

```
// config/doctrine.php

...
'extensions' => [
  LaravelDoctrine\ORM\Extensions\Timestamps\TimestampableExtension::class
],
...
```

You can find more information and documentation over at the package's github: https://github.com/Atlantic18/DoctrineExtensions