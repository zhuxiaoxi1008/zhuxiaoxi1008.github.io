https://github.com/josiahcarlson/redis-in-action

Redisson API	对应的本地概念	分布式用途
RLock / RReadWriteLock	Lock	分布式锁（最常用⭐）
RMap	HashMap	分布式缓存/共享 Map
RQueue / RBlockingQueue	Queue	分布式队列（削峰、异步任务）
RDelayedQueue	—	延迟队列（订单 30 分钟未支付自动取消⭐）
RRateLimiter	—	分布式限流（接口每秒最多 100 次）
RBloomFilter	—	布隆过滤器（缓存穿透防护、判断“是否已注册”）
RSemaphore	Semaphore	分布式信号量
RReadWriteLock	ReadWriteLock	读写锁

---

Bearer 的字面意思是“持有者”，它是一种HTTP认证方案（RFC 6750），核心逻辑是：谁持有（Bear）这个令牌，谁就有权访问资源
