The EntityManager is the central access point to ORM functionality. It can be used to find, persist, flush and remove entities.

## Using the EntityManager

### Facade

You can use the facade to access the `EntityManager` methods

```php
EntityManager::flush();
```

### Container

```php
app('em');
app('Doctrine\ORM\EntityManagerInterface');
```

### Dependency injection

```php
<?php

use Doctrine\ORM\EntityManagerInterface

class ExampleController extends Controller
{
    protected $em;

    public function __construct(EntityManagerInterface $em)
    {
        $this->em = $em;
    }
}
```