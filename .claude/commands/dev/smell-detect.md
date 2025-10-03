---
description: Detect code smells and anti-patterns in Java code
---

# Smell Detect Command

Scan for code smells and anti-patterns that indicate design or implementation problems.

## Instructions

Follow this systematic approach:

1. **Check Method-Level Smells**
   - Find long methods (over 20 lines) with too many responsibilities
   - Detect long parameter lists (more than 3-4 parameters)
   - Identify complex conditional logic with deep nesting (over 3 levels)
   - Locate duplicate code sections violating DRY principle
   - Find temporary fields used in only some methods

2. **Identify Class-Level Smells**
   - Detect God Classes (over 500 lines or 10+ public methods)
   - Find data classes with only getters/setters and no behavior
   - Identify feature envy (methods using other classes more than their own)
   - Locate inappropriate intimacy between classes (too tightly coupled)
   - Find lazy classes doing very little
   - Detect refused bequest (subclasses not using inherited methods)

3. **Review Architecture-Level Issues**
   - Identify cyclic dependencies between packages/classes
   - Find missing abstractions (direct dependencies on concrete classes)
   - Detect shotgun surgery (one change requiring changes in many classes)
   - Locate hidden dependencies (Service Locator anti-pattern)

4. **Find Java-Specific Smells**
   - Detect use of raw types instead of generics
   - Identify overuse of instanceof instead of polymorphism
   - Find empty catch blocks swallowing exceptions
   - Locate string concatenation in loops (performance issue)
   - Detect mutable static fields (thread safety issues)
   - Find missing @Override annotations
   - Identify primitive obsession (using primitives for domain concepts)

5. **Check Spring Boot Patterns**
   - Find field injection instead of constructor injection
   - Identify business logic in controllers (should be in services)
   - Detect too many @Autowired dependencies (God Class smell)
   - Find missing @Transactional annotations
   - Identify N+1 query problems

6. **Detect Common Anti-Patterns**
   - Find magic numbers (unexplained numeric literals)
   - Identify commented-out code
   - Detect copy-paste programming (duplicated code blocks)
   - Find God objects knowing/doing too much
   - Identify spaghetti code with no clear structure
   - Locate lava flow (dead code never removed)

7. **Generate Report**
   - For each smell: provide location, smell type, code example, why it's bad, how to fix, fixed example, and severity
   - Group by severity (critical first), type (method/class/architecture), and file/package
   - Prioritize fixes by maximum benefit with minimal risk