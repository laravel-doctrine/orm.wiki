### Default setup

Doctrine offers query, result and meta data caching. To utilise these, you should set a `cache.default` provider.

Out of the box the cache stores configured in `cache.php` config (except database cache) are supported (`acp`, `array`, `file`, `memcached`, `redis`). 
By simply changing the `cache.default` setting you swap the cache store for Doctrine as well.
The additional settings per connection are applied by default.

### Extending cache providers

You can extend existing cache providers
```php
ConnectionManager::extend('redis', function(Brouwers\LaravelDoctrine\Configuration\Cache\RedisCacheProvider $driver) {
    $redis = $driver->getCache();
    // Do stuff with redis
});
```

You can find more information about Caching in doctrine in their documentation: http://doctrine-orm.readthedocs.org/en/latest/reference/caching.html

### Adding custom cache drivers

You can easily add custom connections:
```php
ConnectionManager::extend('memcache', function() {
     $memcache = new \Memcache();
     $memcache->connect('memcache-host', 'memcache-port');
     $cache = new \Doctrine\Common\Cache\MemcacheCache();
     $cache->setMemcache($memcache);

     return $cache;
});
```

Alternatively you can return a class. This class should implement `Brouwers\LaravelDoctrine\Configuration\Cache\Cache`. Inside the `configure()` method you have to return an instance of `Doctrine\Common\Cache\Cache`
```php
ConnectionManager::extend('memcache', function() {
    return new MemcacheCacheProvider();
});
```

Or you can pass the class as string. This class should implement `Cache` as well.
```php
ConnectionManager::extend('memcache', 'MemcacheCacheProvider');
```

Now you can set `cache.default` setting to `memcache` to use this cache provider.
