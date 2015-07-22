For Timestamps we are using the [DoctrineExtensions Timestampable](https://github.com/Atlantic18/DoctrineExtensions/blob/master/doc/timestampable.md).

First, you must setup [DoctrineExtensions](https://github.com/laravel-doctrine/orm/wiki/DoctrineExtensions) to use this trait.

Once you have the extensions configured you can add the trait to your entity by including the trait or by using the
Timestampable extension.

```php
<?php

use Doctrine\ORM\Mapping as ORM;
use LaravelDoctrine\ORM\Extensions\Timestamps\Timestamps;

/**
 * @ORM\Entity
 */
class Article
{
    use Timestamps;
}
```

More information about this extension: https://github.com/Atlantic18/DoctrineExtensions/blob/master/doc/timestampable.md