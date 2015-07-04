For Softdeletes we are using the DoctrineExtension.

Inside the config, you'll have to set `gedmo_extensions.enabled` to `true`. Next you'll have to enable `Brouwers\LaravelDoctrine\Extensions\SoftDeletes\SoftDeleteableExtension::class` inside the `extensions` array in the config.

To enable softdeleting on your entity, you'll have to use `@Gedmo\SoftDeleteable(fieldName="deletedAt")` as annotation.

```php
<?php

use Gedmo\Mapping\Annotation as Gedmo;
use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity
 * @Gedmo\SoftDeleteable(fieldName="deletedAt")
 */
class Article
{
    /**
     * @ORM\Column(name="deletedAt", type="datetime", nullable=true)
     */
    protected $deletedAt;
}

More information about this extension: https://github.com/Atlantic18/DoctrineExtensions/blob/master/doc/softdeleteable.md