---
description: Analyze application performance and identify bottlenecks
---

# Performance Analyze Command

Analyze application performance and identify bottlenecks.

## Instructions

Follow this systematic approach:

1. **Profile Application Performance**
   - Use Java profiler (VisualVM, JProfiler, YourKit) to identify hotspots
   - Analyze CPU usage to find expensive methods
   - Review memory allocation patterns
   - Identify thread contention and blocking
   - Check garbage collection frequency and duration

2. **Analyze Response Times**
   - Measure endpoint response times under load
   - Identify slow API endpoints (>1 second response time)
   - Review database query execution times
   - Check external API call latencies
   - Analyze impact of N+1 queries

3. **Review Database Performance**
   - Enable Hibernate statistics to see query counts
   - Identify missing database indexes
   - Find full table scans in query execution plans
   - Detect slow queries (>100ms)
   - Check connection pool size and wait times

4. **Check Memory Usage**
   - Analyze heap memory consumption over time
   - Identify memory leaks (increasing memory without GC recovery)
   - Review object retention in heap dumps
   - Check for large object allocations
   - Verify appropriate JVM heap size settings

5. **Analyze Thread Usage**
   - Review thread pool configurations (Tomcat, HikariCP)
   - Identify thread pool exhaustion
   - Check for thread deadlocks
   - Monitor thread wait times
   - Verify appropriate thread pool sizes for workload

6. **Review Caching Effectiveness**
   - Check cache hit/miss ratios
   - Identify frequently accessed data not cached
   - Review cache eviction rates
   - Verify cache size is appropriate
   - Check for cache stampede scenarios

7. **Identify Synchronization Issues**
   - Find unnecessary synchronized blocks
   - Detect lock contention
   - Review use of concurrent collections
   - Check for blocking I/O in critical paths
   - Identify opportunities for async processing

8. **Analyze Serialization Performance**
   - Review JSON serialization/deserialization overhead
   - Check for inefficient object mapping
   - Identify large DTOs that could be optimized
   - Verify lazy loading is properly configured

9. **Check Application Startup Time**
   - Measure Spring Boot startup duration
   - Identify slow component initialization
   - Review eager vs lazy bean initialization
   - Check classpath scanning overhead

10. **Generate Performance Report**
    - Provide performance metrics: average response time, p95/p99 latency, throughput (requests/sec), error rate
    - List bottlenecks by impact: critical (>5 seconds), high (1-5 seconds), medium (500ms-1 second), low (<500ms)
    - For each bottleneck: location, current metric, target metric, optimization recommendation, estimated improvement
    - Prioritize by: user impact, frequency of execution, optimization effort
    - Include quick wins (low effort, high impact) and long-term improvements