---
description: Guide for mutation testing setup and analysis using PIT (Pitest)
---

# Mutation Test Command

Guide for setting up and running mutation testing to assess test quality.

## Instructions

Follow this systematic approach:

1. **Set Up Mutation Testing**
   - Add PITest Maven plugin or Gradle plugin to build configuration
   - Configure target classes to mutate (service and domain packages)
   - Configure target tests to run
   - Set mutation operators (use DEFAULTS or specific mutators)
   - Define coverage thresholds (mutationThreshold: 80%, coverageThreshold: 90%)
   - Configure exclusions (config classes, Application main, DTOs, generated code)

2. **Run Mutation Tests**
   - Execute mutation testing with Maven or Gradle command
   - Review HTML report generated in target/pit-reports or build/reports/pitest
   - Analyze mutation score (percentage of mutations killed by tests)
   - Compare mutation coverage to line coverage (high line coverage but low mutation = weak assertions)

3. **Understand Mutation Report**
   - Review summary: total mutations, killed mutations, survived mutations, mutation score
   - Check mutator effectiveness: which types of mutations are detected vs surviving
   - Identify surviving mutations that indicate weak tests

4. **Analyze Surviving Mutations**
   - Find boundary condition mutations (>= changed to >, < changed to <=)
   - Identify return value mutations (true changed to false) not caught
   - Locate math operator mutations (+changed to -, * changed to /) surviving
   - Find void method call removals not verified in tests

5. **Add Tests to Kill Mutations**
   - For boundary mutations: add tests at exact boundary values
   - For return values: add assertions checking return values (not just calling methods)
   - For math operators: add tests with non-zero values that would fail with wrong operator
   - For method calls: add verify() statements to ensure methods are called

6. **Optimize Performance**
   - Use multiple threads for faster execution
   - Configure timeouts appropriately
   - Enable history file for incremental analysis
   - Exclude slow integration tests from mutation testing
   - Target specific classes for focused analysis

7. **Integrate with CI/CD**
   - Add mutation testing to CI pipeline
   - Configure to fail build if mutation coverage below threshold
   - Upload mutation reports as artifacts
   - Set up alerts for mutation coverage drops

8. **Follow Best Practices**
   - Target 90%+ mutation coverage for critical code (business logic, security)
   - Target 80%+ for standard business logic
   - Target 70%+ for overall project
   - Exclude configuration, DTOs, generated code, and application entry points
   - Focus on meaningful improvements, don't chase 100%
   - Balance mutation testing with development velocity

9. **Generate Analysis Report**
   - Provide setup instructions for Maven/Gradle
   - Show current mutation score overall and by package/class
   - For each survived mutation: location, what changed, why it survived, recommended test
   - Prioritize improvements by: business criticality, security impact, bug likelihood
   - Include complete test code examples to kill surviving mutations