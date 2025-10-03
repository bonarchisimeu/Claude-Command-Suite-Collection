---
description: Optimize Spring Boot application startup time
---

# Startup Optimize Command

Optimize Spring Boot application startup time.

## Instructions

Follow this systematic approach:

1. **Measure Current Startup Time**
   - Record total application startup duration
   - Identify slow phases (component scan, bean creation, auto-configuration)
   - Use Spring Boot startup actuator to see timing breakdown
   - Enable debug logging to see bean initialization times
   - Measure time to first request readiness

2. **Optimize Component Scanning**
   - Limit @ComponentScan to specific packages
   - Avoid scanning entire classpath
   - Use explicit @Import instead of auto-discovery where possible
   - Configure basePackages explicitly in @SpringBootApplication
   - Exclude unnecessary packages from scanning

3. **Review Bean Initialization**
   - Change beans to lazy initialization with @Lazy
   - Use spring.main.lazy-initialization=true for all beans (consider carefully)
   - Identify beans created but never used
   - Defer expensive initialization to first use
   - Use @Conditional to skip beans not needed in certain profiles

4. **Optimize Auto-Configuration**
   - Exclude unnecessary auto-configurations with @EnableAutoConfiguration(exclude={...})
   - Review spring.autoconfigure.exclude in application.properties
   - Identify auto-configurations taking significant time
   - Disable unused starters
   - Use conditional properties to skip configurations

5. **Reduce Classpath Scanning**
   - Remove unused dependencies to reduce classpath size
   - Avoid fat JARs with unnecessary libraries
   - Use Spring Boot thin launcher for separate lib directory
   - Configure proper dependency scopes (runtime, provided)
   - Exclude transitive dependencies not needed

6. **Optimize Database Initialization**
   - Disable Hibernate DDL auto if not needed (spring.jpa.hibernate.ddl-auto=none)
   - Skip schema validation on startup if possible
   - Defer connection pool initialization
   - Use lazy connection creation
   - Optimize Flyway/Liquibase migrations (run once, not every startup)

7. **Configure Connection Pools**
   - Reduce initial HikariCP connection pool size
   - Use minimumIdle=0 for connection pools
   - Enable connection validation on checkout, not startup
   - Defer pool initialization with lazy initialization
   - Use appropriate timeout settings

8. **Optimize Logging Configuration**
   - Reduce logging verbosity during startup
   - Defer log file creation
   - Use async logging appenders
   - Disable unnecessary logging frameworks
   - Configure appropriate log levels

9. **Use Spring Native or GraalVM**
   - Consider Spring Native compilation for instant startup
   - Use GraalVM native-image for AOT compilation
   - Build native executable for production
   - Test compatibility with native compilation
   - Measure startup time improvement (typically <100ms)

10. **Generate Startup Optimization Report**
    - Show current startup metrics: total time, bean creation time, auto-configuration time, component scan time
    - List slow beans with initialization time and optimization recommendation
    - Identify unnecessary auto-configurations to exclude
    - Provide configuration changes with before/after comparison
    - Show dependency removals that reduce startup time
    - Recommend lazy initialization candidates
    - Estimate startup time improvement for each optimization
    - Prioritize by: time saved, implementation effort, risk
    - Include Spring Boot configuration examples
    - Provide measurement commands to verify improvements