---
description: Automated code cleanup - remove unused imports, variables, duplicated literals, fix formatting, and resolve SonarQube issues
---

# Cleanup Code Command

Perform comprehensive automated code cleanup to improve code quality.

## Instructions

Follow this systematic approach:

1. **Remove Unused Elements**
   - Remove all unused import statements and organize remaining imports
   - Delete unused local variables, parameters, and fields
   - Remove unused private methods, commented-out code, unreachable code
   - Clean up empty blocks (if, try, catch)

2. **Extract Duplicated Literals**
   - Find repeated string literals and extract to named constants
   - Replace magic numbers with meaningful constant names
   - Extract complex boolean conditions to named constants
   - Group related constants together

3. **Fix Formatting Issues**
   - Correct indentation (consistent spaces or tabs)
   - Fix spacing around operators and between methods
   - Break lines longer than 120 characters
   - Apply consistent naming conventions (camelCase for methods/variables, PascalCase for classes, UPPER_SNAKE_CASE for constants)

4. **Apply Java Conventions**
   - Order modifiers correctly (public protected private abstract static final...)
   - Add missing @Override annotations
   - Remove redundant modifiers (public in interfaces)
   - Use appropriate exception handling (don't catch and ignore)

5. **Resolve SonarQube Issues**
   - Fix blocker issues (null pointer risks, resource leaks, security vulnerabilities)
   - Address critical issues (empty catch blocks, synchronization problems)
   - Resolve major issues (high cognitive complexity, too many parameters)
   - Clean up code smells (long methods, nested if depth, deprecated APIs)
   - Review and resolve TODO comments

6. **Optimize Code**
   - Replace lambdas with method references where simpler
   - Use diamond operator instead of explicit types
   - Remove unnecessary type casts
   - Simplify boolean expressions
   - Convert try-finally to try-with-resources for AutoCloseable resources

7. **Clean Spring Boot Specifics**
   - Remove redundant @Autowired (on single constructors)
   - Use composed annotations where appropriate
   - Remove unused @Bean definitions and properties
   - Organize configuration classes

8. **Generate Summary**
   - Report counts of: unused imports removed, unused variables deleted, constants extracted, formatting fixes
   - List SonarQube issues resolved by severity (blocker, critical, major, code smells)
   - Show before/after examples for significant changes with reasons
   - Provide total files modified and improvement metrics
