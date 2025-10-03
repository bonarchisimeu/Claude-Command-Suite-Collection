---
description: Optimize database queries and schema for better performance
---

# Database Optimize Command

Optimize database queries and schema for better performance.

## Instructions

Follow this systematic approach:

1. **Identify Slow Queries**
   - Enable Hibernate SQL logging to see all queries
   - Find queries taking >100ms to execute
   - Use database slow query log
   - Analyze query execution plans with EXPLAIN
   - Identify full table scans

2. **Detect N+1 Query Problems**
   - Enable Hibernate statistics to count queries
   - Find entity associations causing multiple queries
   - Look for queries in loops
   - Check for lazy loading triggering additional queries
   - Verify collections are eagerly fetched when needed

3. **Optimize Query Execution**
   - Use JOIN FETCH for eagerly loading associations
   - Apply @EntityGraph to fetch associations in single query
   - Add @BatchSize for collection fetching
   - Replace lazy loading with explicit fetching where appropriate
   - Use DTO projections instead of full entities when only few fields needed

4. **Review Database Indexes**
   - Find queries with WHERE clauses on unindexed columns
   - Add indexes for frequently queried columns
   - Create composite indexes for multi-column queries
   - Check for missing foreign key indexes
   - Remove unused indexes that slow down writes

5. **Optimize Pagination**
   - Use keyset pagination instead of offset for large datasets
   - Verify LIMIT/OFFSET queries are indexed
   - Check for count queries that can be cached or avoided
   - Use cursor-based pagination for better performance at scale

6. **Review Connection Pooling**
   - Verify HikariCP configuration is optimal
   - Check connection pool size (formula: connections = (core_count * 2) + effective_spindle_count)
   - Monitor connection wait times
   - Ensure connection timeout is appropriate
   - Check for connection leaks (connections not returned to pool)

7. **Optimize Batch Operations**
   - Use batch inserts for multiple records (hibernate.jdbc.batch_size)
   - Implement flush and clear in batches to prevent OutOfMemoryError
   - Use JDBC batch updates instead of individual inserts
   - Consider bulk operations for large updates
   - Verify batch size is appropriate (typically 20-50)

8. **Review Transaction Management**
   - Check transaction boundaries are appropriate
   - Verify readOnly=true for read operations
   - Ensure transactions are as short as possible
   - Look for unnecessary transactions
   - Check transaction isolation level is appropriate

9. **Optimize Schema Design**
   - Review table normalization vs denormalization trade-offs
   - Consider materialized views for complex queries
   - Check for appropriate column data types
   - Verify appropriate constraints (not null, unique, foreign keys)
   - Look for partitioning opportunities for large tables

10. **Generate Database Optimization Report**
    - List slow queries with execution time and optimization recommendation
    - Identify N+1 problems with location and fix (JOIN FETCH, @EntityGraph)
    - Recommend indexes to create with CREATE INDEX commands
    - Show connection pool metrics and recommended configuration
    - Provide before/after performance metrics for each optimization
    - Prioritize by: query frequency, current execution time, improvement potential
    - Include implementation examples for each recommendation