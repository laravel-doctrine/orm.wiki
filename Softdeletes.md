For Softdeletes we are using the DoctrineExtension.

Inside the config, you'll have to set `gedmo_extensions.enabled` to `true`. Next you'll have to enable `Brouwers\LaravelDoctrine\Extensions\SoftDeletes\SoftDeleteableExtension::class` inside the `extensions` array in the config.

To enable softdeleting on your entity, you'll have to use `@Gedmo\SoftDeleteable(fieldName="deletedAt")` as annotation.

To make things easier you can import `Brouwers\LaravelDoctrine\Extensions\SoftDeletes\SoftDeletes` as trait. This trait provides the `deletedAt` property, `getDeletedAt()` en `setDeletedAt()` and a check if the entity `isDeleted()`.

```php
<?php

use Doctrine\ORM\Mapping as ORM;
use Gedmo\Mapping\Annotation as Gedmo;
use Brouwers\LaravelDoctrine\Extensions\SoftDeletes\SoftDeletes;

/**
 * @ORM\Entity
 * @Gedmo\SoftDeleteable(fieldName="deletedAt")
 */
class Article
{
    use Softdeletes;
}
```

More information about this extension: https://github.com/Atlantic18/DoctrineExtensions/blob/master/doc/softdeleteable.md