## Doctrine2 behavioral extensions

Start by requiring the package in your `composer.json` and running `composer update`.

```
"gedmo/doctrine-extensions": "~2.4.1"
```

Next you will have to enable this package inside the config: set `gedmo_extensions.enabled` to true. 

Now you can uncomment every Extension you want to use. Supported by this package are:

* Timestampable
* SoftDeleteable
* Sluggable
* Sortable
* Tree
* Loggable
* Blameable
* IpTraceable
* Translatable

You can find more information and documentation over at the package's github: https://github.com/Atlantic18/DoctrineExtensions

## Doctrine2 query/type extensions