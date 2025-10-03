# Code Review Command

Perform comprehensive code review focusing on clean code, SOLID principles, DRY, and Java best practices

## Instructions

Follow this systematic approach for code review:

1. **Clean Code Assessment**
   - Check for meaningful and descriptive names (classes, methods, variables)
   - Verify methods follow Single Responsibility Principle
   - Identify code duplication (DRY violations)
   - Assess code readability and simplicity
   - Check function sizes (should be small and focused)
   - Review comment usage (code should be self-documenting)

2. **SOLID Principles Review**
   - Single Responsibility: Each class has one reason to change
   - Open/Closed: Open for extension, closed for modification
   - Liskov Substitution: Subtypes can replace base types
   - Interface Segregation: No unused method dependencies
   - Dependency Inversion: Depend on abstractions, not concretions

3. **Design Patterns Analysis**
   - Identify missing or misused design patterns
   - Suggest appropriate patterns (Factory, Strategy, Observer, etc.)
   - Check for anti-patterns
   - Verify pattern implementation correctness

4. **Code Smells Detection**
   - Long methods (>20 lines) or classes (>500 lines)
   - Long parameter lists (>3-4 parameters)
   - Feature envy and data clumps
   - Primitive obsession
   - Duplicate code blocks
   - Inappropriate intimacy between classes

5. **Java Best Practices**
   - Proper exception handling (try-with-resources)
   - Null safety (Optional usage, null checks)
   - Immutability where appropriate (final keyword)
   - Stream API for collection processing
   - Proper resource management
   - Correct use of generics
   - Enum usage instead of constants

6. **Spring Boot Specific Checks** (if applicable)
   - Proper annotation usage (@Service, @Repository, @Component)
   - Bean lifecycle and scope management
   - Configuration management best practices
   - Layered architecture (Controller → Service → Repository)
   - REST API best practices
   - Transaction management
   - Dependency injection patterns

7. **Report Generation**
   - List issues by location (file and line number)
   - Explain what's wrong and why it matters
   - Provide actionable recommendations
   - Include before/after examples for major improvements
   - Prioritize findings (Critical/High/Medium/Low)
   - Estimate effort for each fix

Focus on high-impact improvements that enhance maintainability and reduce technical debt.