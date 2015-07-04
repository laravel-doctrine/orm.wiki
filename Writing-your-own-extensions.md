### Behavioural extensions

If you want to add your own extensions to Doctrine, you can easily create a new class which implements `Brouwers\LaravelDoctrine\Extensions\Extension`

Inside the `addSubscribers()` method, you can add subscribers and listeners to the `EventManager`.
Inside the `getFilters()` method you can optionally pass through the filters that should be enabled.


```php
<?php

use Brouwers\LaravelDoctrine\Extensions\Extension;
use Doctrine\Common\Annotations\Reader;
use Doctrine\Common\EventManager;
use Doctrine\ORM\EntityManagerInterface;

class RevisionableExtension implements Extension
{

    public function addSubscribers(EventManager $manager, EntityManagerInterface $em, Reader $reader)
    {
        $subscriber = new RevisionableSubscriber();
        $subscriber->setAnnotationReader($reader);
        $manager->addEventSubscriber($subscriber);
    }

    public function getFilters()
    {
        return [
             'revisionable' => RevisionableFilter::class
        ];
    }
}
```