---
description: Identify refactoring opportunities for cleaner, more maintainable code
---

# Refactor Suggest Command

Analyze code and suggest refactoring opportunities to improve quality and maintainability.

## Instructions

Follow this systematic approach:

1. **Analyze Method-Level Issues**
   - Identify methods longer than 20 lines that need extraction
   - Find methods with more than 3-4 parameters (introduce parameter objects)
   - Detect complex conditional logic that can be simplified with guard clauses or polymorphism
   - Locate magic numbers and hardcoded values that should be named constants

2. **Evaluate Class Structure**
   - Find classes with too many responsibilities (God Classes over 500 lines or 10+ public methods)
   - Identify classes that only contain getters/setters with no behavior (Data Classes)
   - Detect feature envy where methods use other classes more than their own
   - Look for opportunities to extract interfaces for concrete dependencies

3. **Review Data Handling**
   - Find primitive obsession (using primitives where value objects would be better)
   - Identify null checks that could use Optional or Null Object pattern
   - Look for type codes or enums used for behavior switching (replace with Strategy pattern)

4. **Apply Java-Specific Improvements**
   - Replace anonymous classes with lambdas or method references
   - Suggest streams for collection processing where appropriate
   - Recommend Records for simple data classes (Java 14+)
   - Identify opportunities for pattern matching and switch expressions (Java 16+)

5. **Optimize Spring Boot Patterns**
   - Recommend constructor injection over field injection
   - Verify proper layering (Controller → Service → Repository)
   - Extract hardcoded values to @ConfigurationProperties
   - Suggest DTOs for data transfer between layers

6. **Improve Code Organization**
   - Recommend better package structure (feature-based vs layer-based)
   - Identify unused code (methods, fields, imports, commented code)
   - Suggest more descriptive naming following Java conventions
   - Look for duplicated code that can be extracted

7. **Format Output**
   - For each refactoring, provide: current code location, specific issue, suggested refactoring, refactored example, benefits, and priority level
   - Prioritize by impact on quality, effort required, risk level, and business value
   - Start with high-impact, low-effort refactorings