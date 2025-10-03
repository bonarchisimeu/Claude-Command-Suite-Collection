---
description: Suggest tests for uncovered code paths and improve test coverage
---

# Coverage Improve Command

Analyze code coverage and suggest specific tests to improve coverage.

## Instructions

Follow this systematic approach:

1. **Identify Uncovered Code**
   - Find lines never executed in tests
   - Locate uncovered conditional branches (if/else, switch, ternary)
   - Identify untested methods (public, private never called, static utilities)
   - Find uncovered exception paths (try/catch blocks never triggered)

2. **Prioritize Coverage Areas**
   - High priority: business logic, validation rules, security-sensitive code
   - Medium priority: data transformations, API controllers, utility methods
   - Low priority: configuration classes, simple getters/setters

3. **Generate Branch Coverage Tests**
   - Create tests for each if/else branch not covered
   - Add tests for switch statement cases
   - Generate tests for ternary operator both paths
   - Include boundary value tests (min, max, zero, edge values)

4. **Cover Exception Paths**
   - Write tests that trigger each catch block
   - Test multiple exception types in multi-catch scenarios
   - Verify exception handling behavior (logging, translation, rethrowing)

5. **Test Loop Variations**
   - Create tests for zero iterations (empty collections)
   - Add tests for single iteration
   - Include tests for multiple iterations
   - Verify loop boundary conditions

6. **Handle Null and Edge Cases**
   - Generate tests for null inputs where allowed
   - Test empty collections and strings
   - Add boundary value tests (min/max values)
   - Include special characters in string tests

7. **Cover Integration Points**
   - Test repository custom queries
   - Add tests for external API error scenarios (timeouts, failures)
   - Verify database cascade operations
   - Test N+1 query prevention

8. **Generate Complete Test Code**
   - For each gap: provide happy path test, error path tests, edge case tests, integration tests
   - Follow AAA pattern (Arrange-Act-Assert)
   - Include proper assertions and mock verifications
   - Use parameterized tests for multiple inputs
    - Create ready-to-use test methods that can be copied directly

9. **Provide Coverage Improvement Plan**
   - Show current coverage (line, branch, method percentages)
   - List gaps by priority (high/medium/low)
   - For each gap: class, method, coverage percentage, missing scenarios, suggested tests with code
   - Create branch coverage map showing which branches are covered/uncovered
   - Estimate total new tests needed, expected coverage increase, effort level