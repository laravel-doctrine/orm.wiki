### Default setup

Doctrine offers query, result and meta data caching. To utilise these, you should set a provider.

Out of the box the cache stores configured in `cache.php` config (except database cache) are supported (`acp`, `array`, `file`, `memcached`, `redis`). 
By simply changing the `cache.default` setting you swap the cache store for Doctrine as well.
The additional settings per connection are applied by default.

### Extending the resolved driver

The closure gets fired when the selected driver is resolved. 

```php
CacheManager::extend('redis', function(Doctrine\Common\Cache\RedisCache $driver) {
    // Do stuff with redis
});
```

You can find more information about Caching in doctrine in their documentation: http://doctrine-orm.readthedocs.org/en/latest/reference/caching.html

### Adding custom cache drivers

You can easily add custom connections:
```php
CacheManager::extend('memcache', function() {
     $memcache = new \Memcache();
     $memcache->connect('memcache-host', 'memcache-port');
     $cache = new \Doctrine\Common\Cache\MemcacheCache();
     $cache->setMemcache($memcache);

     return $cache;
});
```

Or you can pass the class as string. This class should implement `Brouwers\LaravelDoctrine\Configuration\Cache\CacheProvider`.
```php
CacheManager::extend('memcache', 'MemcacheCacheProvider');
```

Now you can set `cache.default` setting to `memcache` to use this cache provider.
