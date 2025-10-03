---
description: Identify opportunities for asynchronous processing
---

# Async Opportunities Command

Identify opportunities for asynchronous processing to improve responsiveness and throughput.

## Instructions

Follow this systematic approach:

1. **Find I/O Bound Operations**
   - Identify blocking database queries that could be async
   - Locate external API calls executed synchronously
   - Find file I/O operations blocking request threads
   - Detect email sending in synchronous flow
   - Identify notification services called synchronously

2. **Detect Independent Operations**
   - Find operations that don't depend on each other
   - Locate multiple external service calls in sequence
   - Identify parallel data fetching opportunities
   - Detect batch processing that could be parallelized
   - Find report generation blocking user requests

3. **Identify Long-Running Tasks**
   - Locate operations taking >2 seconds in request flow
   - Find data exports and imports executed synchronously
   - Detect image/video processing in request path
   - Identify bulk operations executed inline
   - Locate scheduled tasks that could be event-driven

4. **Review Spring @Async Opportunities**
   - Find methods that could be annotated with @Async
   - Identify void methods with no return value needed
   - Locate methods returning Future or CompletableFuture
   - Check for appropriate @EnableAsync configuration
   - Verify thread pool configuration for async tasks

5. **Suggest Event-Driven Architecture**
   - Identify operations suitable for event publishing
   - Recommend Spring ApplicationEvent for internal events
   - Suggest message queues (RabbitMQ, Kafka) for decoupling
   - Find audit logging that could be async
   - Detect analytics tracking that blocks requests

6. **Recommend CompletableFuture Usage**
   - Find operations that could use CompletableFuture.supplyAsync()
   - Identify chaining opportunities with thenApply, thenCompose
   - Suggest parallel execution with allOf or anyOf
   - Locate exception handling that could use exceptionally
   - Find operations that could use thenAcceptAsync for side effects

7. **Propose Reactive Programming**
   - Identify streaming data that could use Reactor or RxJava
   - Suggest Mono for single async values
   - Recommend Flux for multiple async values
   - Find database operations that could use R2DBC
   - Detect opportunities for backpressure handling

8. **Optimize Background Processing**
   - Recommend job queues for long-running tasks
   - Suggest Spring @Scheduled for periodic tasks
   - Propose Quartz for complex scheduling
   - Identify batch processing that could be async
   - Find cleanup tasks that could run in background

9. **Implement Non-Blocking Patterns**
   - Replace blocking I/O with NIO or async I/O
   - Suggest WebClient instead of RestTemplate
   - Recommend async database drivers
   - Propose non-blocking cache operations
   - Find servlet code that could use async servlets

10. **Generate Async Opportunities Report**
    - List synchronous operations with async potential: location, current execution time, async benefit (reduced latency, improved throughput)
    - Provide Spring @Async examples with configuration
    - Show CompletableFuture implementation for parallel operations
    - Recommend message queue integration for decoupling
    - Include reactive programming examples for streaming data
    - Estimate performance improvements: response time reduction, increased concurrent users
    - Show thread pool configuration recommendations
    - Prioritize by: user experience impact, throughput improvement, implementation complexity
    - Include error handling strategies for async operations