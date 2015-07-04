If you want your tables to be prefixed, you can enable the `Brouwers\LaravelDoctrine\Extensions\TablePrefix\ TablePrefixExtension` in the `extensions` array in the config.

This will automatically prepend the `prefix` setting in your current connection (`config/database.php`) to the table name.