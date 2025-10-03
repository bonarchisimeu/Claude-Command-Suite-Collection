---
description: Detect and prevent SQL injection vulnerabilities
---

# SQL Injection Check Command

Detect SQL injection vulnerabilities and ensure secure database queries.

## Instructions

Follow this systematic approach:

1. **Detect Vulnerable Patterns**
   - Find string concatenation in SQL queries (query = "SELECT * FROM users WHERE id = '" + userId + "'")
   - Identify dynamic query building with user input
   - Locate String.format() or StringBuilder used for SQL construction
   - Find user input directly in WHERE, ORDER BY, or other SQL clauses

2. **Verify Secure Query Methods**
   - Check JdbcTemplate uses positional parameters (?) not string concatenation
   - Verify NamedParameterJdbcTemplate with :paramName is used
   - Ensure JPA @Query uses @Param annotations for parameters
   - Confirm Spring Data JPA method names generate safe queries
   - Validate native queries use parameters, not string concatenation

3. **Review Dynamic Queries**
   - Check Criteria API is used for complex dynamic queries
   - Verify QueryDSL or similar type-safe query builder if used
   - Ensure no raw SQL concatenation in dynamic conditions

4. **Handle Special Cases Safely**
   - Find ORDER BY clauses with user input (can't be parameterized)
   - Verify column names are whitelisted (Set of allowed values or enum)
   - Check table names are never from user input
   - Ensure LIMIT/OFFSET use parameters

5. **Validate Input Before Queries**
   - Check email validation with regex pattern
   - Verify numeric ID validation (positive numbers only)
   - Ensure alphanumeric validation where appropriate
   - Confirm Bean Validation (@Email, @Pattern, @Min, @Max) on DTOs

6. **Review ORM-Specific Security**
   - For Hibernate HQL: verify named parameters (:param) not string concatenation
   - For MyBatis XML: check #{param} is used, not ${param} which does string substitution
   - Ensure dynamic SQL in MyBatis uses if/where tags with parameters

7. **Create Security Tests**
   - Write tests with SQL injection payloads (' OR '1'='1, '; DROP TABLE users--)
   - Verify payloads return empty or throw validation exception, not all records
   - Add parameterized tests for common injection patterns
   - Ensure database tables still exist after injection attempts

8. **Apply Database Security**
   - Verify application database user has minimal permissions (no DROP, CREATE, ALTER)
   - Check principle of least privilege (only SELECT, INSERT, UPDATE, DELETE on necessary tables)
   - Ensure no GRANT or SUPER privileges

9. **Review Security Checklist**
   - Confirm no string concatenation in SQL
   - Verify all user inputs use parameterized queries
   - Check column/table names are whitelisted, not from user input
   - Ensure input validation before queries
   - Validate ORM security features are enabled
   - Confirm database user has minimal permissions
   - Check SQL injection tests exist

10. **Generate Security Report**
    - For each SQL injection risk: location, severity (critical), vulnerable code, attack vector example, impact description, secure code fix, test case
    - Provide immediate remediation for all findings (SQL injection is always critical)
    - Include before/after examples for each vulnerability
    - Show how to verify fix with test