If you wish to migrate your existing configuration for doctrine from another package (mitchellvanw or atrauzzi) you can use this command to do so.

You must have artisan installed in your project in order to use this command.

From the commandline usage is the following:

`php artisan doctrine:config:convert author [--source-file] [--dest-path]`

* `author` -- The author of the package migrating from. Available authors are:
 * [mitchellvanw](https://github.com/mitchellvanw/laravel-doctrine)
 * [atrauzzi](https://github.com/atrauzzi/laravel-doctrine)
* `--source-file` -- Path to your existing configuration file from the root dir of your project. If not provided defaults to `config/doctrine.php`
* `--dest-path` -- Path where the migrated configuration should be created. If not provided defaults to `config/`

If migration is successful the file `doctrine.generated.php` is created in the `dest-path` specified.