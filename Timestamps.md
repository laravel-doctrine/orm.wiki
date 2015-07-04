For Timestamps we are using the DoctrineExtension Timestampable.

Inside the config, you'll have to set `gedmo_extensions.enabled` to `true`. Next you'll have to enable `Brouwers\LaravelDoctrine\Extensions\Timestamps\TimestampableExtension::class` inside the `extensions` array in the config.

To make things easier you can import `Brouwers\LaravelDoctrine\Extensions\Timestamps\Timestamps` as trait. This trait will add a `createdAt` en `updatedAt` property and will automatically be set on each persist/flush.

```php
<?php

use Doctrine\ORM\Mapping as ORM;
use Gedmo\Mapping\Annotation as Gedmo;
use Brouwers\LaravelDoctrine\Extensions\Timestamps\Timestamps;

/**
 * @ORM\Entity
 */
class Article
{
    use Timestamps;
}
```

More information about this extension: https://github.com/Atlantic18/DoctrineExtensions/blob/master/doc/timestampable.md