---
description: Analyze memory usage and detect memory leaks
---

# Memory Analyze Command

Analyze memory usage and detect memory leaks in Java applications.

## Instructions

Follow this systematic approach:

1. **Profile Heap Memory Usage**
   - Use VisualVM, JProfiler, or YourKit to monitor heap
   - Analyze heap growth over time
   - Identify memory usage by class
   - Check for unexpected large object allocations
   - Monitor memory usage under different load conditions

2. **Detect Memory Leaks**
   - Look for continuously increasing heap usage without recovery
   - Identify objects not garbage collected over time
   - Find accumulating collections that never shrink
   - Check for listeners/observers not unregistered
   - Detect thread-local variables not cleared

3. **Analyze Heap Dumps**
   - Generate heap dump when memory is high
   - Use Eclipse MAT (Memory Analyzer Tool) to analyze dump
   - Find dominator tree to see largest memory consumers
   - Identify leak suspects with MAT leak detection
   - Review retained heap size for suspicious objects

4. **Review Object Retention**
   - Find objects with unexpected long lifetimes
   - Identify static collections holding references
   - Check for caches without eviction policies
   - Detect closed connections still referenced
   - Review finalization queue for objects waiting to be finalized

5. **Check Collection Usage**
   - Find large collections (ArrayList, HashMap with many entries)
   - Identify collections never cleared or reduced
   - Check for duplicate objects in collections
   - Review map key objects for proper equals/hashCode
   - Detect collections growing without bounds

6. **Analyze String Memory**
   - Find excessive String duplication
   - Check for large String concatenation in loops
   - Identify String intern pool issues
   - Review StringBuilder/StringBuffer usage
   - Look for opportunities to use String.valueOf() or intern()

7. **Review Cache Configurations**
   - Check cache size limits are set
   - Verify eviction policies are active (LRU, LFU)
   - Identify caches without TTL
   - Find caches with too many entries
   - Review soft/weak reference usage in caches

8. **Check Resource Management**
   - Find unclosed InputStreams, OutputStreams
   - Identify database connections not returned to pool
   - Check for HTTP clients not properly closed
   - Verify file handles are released
   - Look for threads not properly stopped

9. **Optimize Object Creation**
   - Find unnecessary object allocations in hot paths
   - Identify object pooling opportunities
   - Check for primitive boxing that could be avoided
   - Review DTO creation overhead
   - Look for object reuse opportunities

10. **Generate Memory Analysis Report**
    - Provide current memory metrics: heap used, heap max, GC frequency, GC pause time
    - List memory leaks with: object type, retention path, leak rate (MB/hour), fix recommendation
    - Identify largest memory consumers: class name, instance count, retained size, optimization suggestion
    - Show GC analysis: young gen size, old gen size, GC algorithm, pause times, recommendation
    - Recommend JVM settings: -Xms, -Xmx, GC algorithm (-XX:+UseG1GC), GC tuning parameters
    - Provide code fixes for leaks and optimizations
    - Estimate memory savings for each recommendation
    - Prioritize by: memory saved, leak severity, fix complexity