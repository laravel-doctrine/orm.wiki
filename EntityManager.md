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

use Doctrine\ORM\EntityManagerInterface;

class ExampleController extends Controller
{
    protected $em;

    public function __construct(EntityManagerInterface $em)
    {
        $this->em = $em;
    }
}
```

### Multiple connections

If you are using multiple connections `EntityManagerInterface` will return the default connection. If you want to have control over which EnityManager you want, you'll have to inject `Doctrine\Common\Persistence\ManagerRegistry`

```php
use Doctrine\Common\Persistence\ManagerRegistry;

class ExampleController extends Controller
{
    protected $em;

    public function __construct(ManagerRegistry $em)
    {
        $this->em = $em->getManager('otherConnection');
    }
}
```