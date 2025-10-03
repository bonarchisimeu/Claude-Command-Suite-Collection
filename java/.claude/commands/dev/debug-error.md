# Debug Error Command

Debug and diagnose errors, exceptions, and runtime issues

## Instructions

Follow this systematic debugging approach:

1. **Error Analysis**
   - Read and interpret the complete stack trace
   - Identify the exception type and what it means
   - Parse error messages for clues
   - Pinpoint the exact line where the error occurs
   - Identify the root cause vs symptoms

2. **Common Java Errors Recognition**
   - NullPointerException: Identify null safety issues
   - ClassCastException: Find type casting problems
   - ConcurrentModificationException: Detect collection modification issues
   - OutOfMemoryError: Analyze memory leaks
   - StackOverflowError: Find infinite recursion
   - IllegalArgumentException/IllegalStateException: Check invalid inputs or states

3. **Spring Boot Specific Errors** (if applicable)
   - BeanCreationException: Debug dependency injection
   - NoSuchBeanDefinitionException: Fix missing configurations
   - DataAccessException: Resolve database issues
   - Port binding errors: Check port availability
   - Circular dependencies: Refactor bean dependencies
   - Missing properties: Verify configuration files

4. **Debugging Strategy**
   - Reproduce the error consistently
   - Isolate the problematic code section
   - Inspect variable values and object states
   - Trace the execution flow
   - Test assumptions with temporary logging
   - Check recent code changes

5. **Root Cause Analysis**
   - Determine what triggered the error
   - Compare expected vs actual behavior
   - Check for upstream issues
   - Identify if it's a symptom of a deeper problem
   - Review related logs for patterns

6. **Solution Development**
   - Provide immediate quick fix to unblock
   - Develop proper long-term solution
   - Explain prevention strategies
   - Include testing approach to verify fix
   - Document lessons learned

7. **Additional Checks**
   - Review recent code changes
   - Verify configuration files
   - Check dependency versions
   - Examine database state
   - Review API/network calls
   - Check environment variables

8. **Solution Documentation**
   - Summarize the error clearly
   - Explain the root cause
   - Provide immediate workaround
   - Show complete fix with code
   - List prevention measures
   - Describe testing strategy

Always verify the fix resolves the issue without introducing new problems.
