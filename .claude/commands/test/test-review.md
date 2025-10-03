---
description: Review test quality, coverage, and identify testing gaps
---

# Test Review Command

Review existing tests for quality, completeness, and best practices.

## Instructions

Follow this systematic approach:

1. **Analyze Test Coverage**
   - Check line, branch, and method coverage using JaCoCo or IDE coverage tools
   - Identify untested methods, classes, and packages
   - Find uncovered conditional branches and exception paths
   - Set coverage goals: critical code 90-100%, standard code 80%+, infrastructure 60%+

2. **Detect Test Smells**
   - Find hard-to-understand tests with unclear names or structure
   - Identify multiple assertions without context that make debugging difficult
   - Locate commented-out or ignored tests without justification
   - Detect tests dependent on execution order (shared state between tests)
   - Find excessive mocking (too many mocks indicate poor design or integration test needed)
   - Locate Thread.sleep() in tests (brittle and slow)

3. **Verify Test Structure**
   - Check all tests follow AAA pattern (Arrange-Act-Assert)
   - Ensure one logical assertion per test (or use assertAll for related checks)
   - Validate tests are focused and test one thing
   - Confirm test names clearly describe what is being tested

4. **Review Mock Usage**
   - Verify proper mock verification (verify interactions happened)
   - Check correct argument matchers are used (not overly generic)
   - Ensure no over-stubbing (stubbing methods never called)
   - Validate verifications check call counts when relevant

5. **Check Test Data Management**
   - Verify complex objects use test data builders
   - Ensure no magic values (use named constants or builders)
   - Check test data is clear and meaningful

6. **Validate Test Naming**
   - Prefer descriptive names (shouldReturnUserWhenUserExists)
   - Avoid generic names (test1, testUser, testCase2)
   - Ensure names describe expected behavior

7. **Review Exception Testing**
   - Check exceptions are properly asserted with assertThrows
   - Verify exception messages are validated
   - Ensure both exception type and message are tested

8. **Verify Test Independence**
   - Ensure each test is independent (no shared state)
   - Check tests can run in any order
   - Validate proper @BeforeEach setup for fresh state

9. **Check Integration Test Quality**
   - Verify appropriate test slices used (@WebMvcTest, @DataJpaTest, not always @SpringBootTest)
   - Ensure integration tests are fast (seconds, not minutes)
   - Identify slow tests (>1 second) for optimization

10. **Generate Comprehensive Report**
    - Provide coverage summary: overall, line, branch, method percentages
    - List coverage gaps: untested classes, methods, branches, exception handlers
    - Detail test quality issues: location, smell type, problematic code, problem explanation, fix, priority
    - Identify missing scenarios: edge cases, error conditions, business logic gaps
    - Recommend new tests to write, tests to refactor, tests to remove, infrastructure improvements
    - Include metrics: total tests, tests per class, average execution time, slow tests, flaky tests