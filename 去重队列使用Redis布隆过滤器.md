- 通过 Redis 官方接入布隆过滤器
- **布隆过滤器只有 Redis 爬虫可以使用！！！**
- [为 Redis 加载 RedisBloom 模块](https://github.com/LZC6244/scrapy_ddiy/wiki/%E4%B8%BA-Redis-%E5%8A%A0%E8%BD%BD-RedisBloom-%E6%A8%A1%E5%9D%97)
- settings 配置
    ```python
    SCHEDULER = 'scrapy_ddiy.utils.scheduler.SchedulerDdiy'
    DUPEFILTER_CLASS = 'scrapy_ddiy.utils.dupefilter.RedisBloomDupeFilter''
    REDIS_BLOOM_CAPACITY = 1000
    REDIS_BLOOM_ERROR_RATE = 0.01
    ```
  
布隆过滤器默认是自动扩容的 ...

##### 官方相关资料
- https://redis.io/modules
- https://github.com/RedisBloom/RedisBloom
- https://github.com/RedisBloom/redisbloom-py