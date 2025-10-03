---
description: Modernize Java code to use latest language features (Records, Pattern Matching, Switch Expressions, etc.)
---

# Modernize Java Command

Modernize Java code using modern language features and best practices.

## Instructions

Follow this systematic approach:

1. **Apply Java 17+ Features**
   - Replace data classes with Records (immutable DTOs, value objects)
   - Use pattern matching for instanceof to eliminate casts
   - Convert traditional switch statements to switch expressions
   - Replace multi-line string concatenation with text blocks
   - Apply sealed classes for controlled type hierarchies where appropriate

2. **Utilize Java 11-16 Features**
   - Use var for local variable type inference where type is obvious
   - Replace HttpURLConnection with modern HTTP Client API
   - Convert to collection factory methods (List.of, Set.of, Map.of)
   - Use Stream API for collection processing instead of loops
   - Apply Optional for null safety instead of null checks

3. **Modernize with Java 8 Essentials**
   - Replace anonymous classes with lambdas or method references
   - Use Stream API for filtering, mapping, and collecting
   - Apply Optional.ofNullable() and map/orElse chains for null handling
   - Replace Date/Calendar with LocalDate, LocalDateTime, Instant

4. **Prioritize Changes**
   - High priority: Records for data classes, switch expressions, pattern matching, text blocks, Optional
   - Medium priority: Streams, var, collection factory methods, method references
   - Low priority: Sealed classes, HTTP Client, private interface methods

5. **Verify Compatibility**
   - Check minimum Java version requirements for each feature
   - Ensure Spring Boot and framework compatibility
   - Verify build and runtime work correctly after changes

6. **Modernize Spring Boot Code**
   - Use Records with @ConfigurationProperties for configuration
   - Replace @Value annotations with @ConfigurationProperties classes
   - Consider functional endpoints for WebFlux applications
   - Apply modern reactive patterns where applicable

7. **Document Modernizations**
   - For each change: show current code, minimum Java version required, modernized code, benefits, considerations, and testing approach
   - Prioritize by impact on readability, safety improvements, performance benefits, ease of implementation
   - Provide summary of all modernizations with recommended priority and effort estimation