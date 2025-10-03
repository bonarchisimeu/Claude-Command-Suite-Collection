---
description: Review exception handling practices and suggest improvements
---

# Exception Review Command

Review exception handling to ensure robust error management.

## Instructions

Follow this systematic approach:

1. **Identify Anti-Patterns**
   - Find empty catch blocks (swallowing exceptions)
   - Detect overly broad exception catching (catching Exception instead of specific types)
   - Locate exception swallowing (logging message only without stack trace)
   - Identify throwing raw exceptions (throw new Exception) instead of custom types
   - Find exceptions used for flow control instead of conditionals

2. **Review Best Practices**
   - Check for specific exception types instead of generic ones
   - Verify proper exception hierarchy with base domain exception
   - Ensure try-with-resources is used for AutoCloseable resources
   - Confirm context is included in exception messages
   - Validate proper exception translation at architectural boundaries

3. **Evaluate Checked vs Unchecked Usage**
   - Verify unchecked exceptions for programming errors and unrecoverable conditions
   - Check checked exceptions are only for truly recoverable conditions
   - Review if modern approach (prefer unchecked) is followed appropriately

4. **Review Spring Boot Exception Handling**
   - Verify global @RestControllerAdvice exists for REST APIs
   - Check @ExceptionHandler methods map exceptions to appropriate HTTP status codes
   - Ensure proper error response DTOs are returned
   - Validate controller-level handlers where needed

5. **Check Logging Practices**
   - Verify appropriate log levels (ERROR for errors, WARN for warnings, INFO for events)
   - Ensure exceptions are logged with full stack traces
   - Check that sensitive data is not logged in exceptions
   - Validate that logging and rethrowing doesn't happen (log OR rethrow, not both)

6. **Review Exception Translation**
   - Check repository/DAO layer translates SQLException to domain exceptions
   - Verify external API calls wrap exceptions in domain-specific exceptions
   - Ensure exceptions at boundaries provide meaningful context

7. **Verify Testing**
   - Check that exception scenarios have tests using assertThrows
   - Verify exception messages are validated in tests
   - Ensure Spring Boot integration tests validate HTTP error responses

8. **Generate Checklist Results**
   - Report on: empty catch blocks, specific exception types, proper logging, try-with-resources usage, exception swallowing, exception hierarchy, context in messages, flow control misuse
   - For each issue: provide location, anti-pattern name, problematic code, explanation, fixed code, why fix is better, severity
   - Group by severity and provide ready-to-implement refactored code