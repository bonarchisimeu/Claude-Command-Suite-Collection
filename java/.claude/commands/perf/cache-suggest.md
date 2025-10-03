---
description: Suggest caching strategies to improve application performance
---

# Cache Suggest Command

Suggest caching strategies to improve application performance.

## Instructions

Follow this systematic approach:

1. **Identify Caching Opportunities**
   - Find frequently accessed data that rarely changes
   - Locate expensive computations repeated multiple times
   - Identify database queries executed frequently with same parameters
   - Find external API calls that could be cached
   - Detect static or reference data loaded repeatedly

2. **Recommend Spring Cache Abstraction**
   - Enable caching with @EnableCaching
   - Use @Cacheable on methods returning cacheable data
   - Apply @CacheEvict for cache invalidation
   - Use @CachePut for cache updates
   - Configure appropriate cache names for different data types

3. **Suggest Application-Level Caching**
   - Cache query results for frequently accessed entities
   - Store computed values to avoid recalculation
   - Cache user sessions and preferences
   - Store configuration data in memory
   - Cache authentication and authorization decisions

4. **Recommend Database-Level Caching**
   - Enable Hibernate second-level cache for entities
   - Configure query cache for repeated queries
   - Use @Cache annotation on entities with appropriate CacheConcurrencyStrategy
   - Set up collection caching for entity associations
   - Configure cache regions for different entity types

5. **Propose HTTP Caching**
   - Set Cache-Control headers for static resources
   - Use ETag for conditional requests
   - Configure Last-Modified headers
   - Apply appropriate max-age for different resource types
   - Implement browser caching for assets (CSS, JS, images)

6. **Select Cache Provider**
   - Recommend Redis for distributed caching
   - Suggest Caffeine for local in-memory caching
   - Consider Hazelcast for clustered environments
   - Use Ehcache for simple on-heap caching
   - Compare providers based on: performance, features, scalability, complexity

7. **Define Cache Strategies**
   - Implement cache-aside (lazy loading) for most data
   - Use write-through for critical data consistency
   - Apply write-behind for high-write scenarios
   - Consider refresh-ahead for predictably accessed data
   - Set appropriate TTL (time to live) for each cache

8. **Handle Cache Invalidation**
   - Implement event-based invalidation on data updates
   - Use time-based expiration for rarely changing data
   - Apply manual invalidation for user actions
   - Set up cache warming for frequently accessed data
   - Handle cache stampede with locking or refresh-ahead

9. **Configure Cache Sizing**
   - Set maximum cache size to prevent memory issues
   - Configure eviction policies (LRU, LFU, FIFO)
   - Monitor cache hit/miss ratios
   - Adjust cache size based on usage patterns
   - Consider separate caches for different data types

10. **Generate Caching Recommendations**
    - List caching opportunities with: method/query, access frequency, computation cost, cache TTL recommendation
    - Provide Spring Cache configuration examples (@Cacheable, @CacheEvict)
    - Show cache provider setup (Redis, Caffeine)
    - Include cache key design recommendations
    - Estimate performance improvement (expected speedup, reduced database load)
    - Recommend monitoring metrics (hit ratio, eviction rate, memory usage)
    - Prioritize by: performance impact, implementation complexity, risk of stale data