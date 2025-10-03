---
description: Spring Boot specific best practices and patterns review
---

# Spring Boot Review Command

Review Spring Boot application for best practices, proper patterns, and optimal configurations.

## Instructions

Follow this systematic approach:

1. **Review Dependency Injection**
   - Verify constructor injection is used (not field injection)
   - Check @Autowired is omitted on single constructors
   - Ensure dependencies are final fields for immutability
   - Confirm testability with explicit dependencies
   - Check for God Classes with too many dependencies

2. **Validate Layered Architecture**
   - Verify proper separation: Controller handles HTTP, Service contains business logic, Repository manages data access
   - Check controllers only handle request/response and delegate to services
   - Ensure services contain @Transactional annotations and business logic
   - Validate repositories use Spring Data query methods or criteria API
   - Confirm DTOs are used for API responses (not entities)

3. **Review Configuration Management**
   - Check @ConfigurationProperties is used instead of multiple @Value annotations
   - Verify profile-specific configurations exist (dev, prod)
   - Ensure sensitive configuration is externalized (not in code)
   - Validate configuration validation with @Validated

4. **Check Transaction Management**
   - Verify @Transactional is at service layer (not controller or repository)
   - Check readOnly=true is set for read operations
   - Ensure proper transaction propagation and isolation levels
   - Validate exceptions cause rollback as expected

5. **Review DTO Pattern Usage**
   - Confirm entities are never exposed in API responses
   - Verify separate DTOs for requests and responses
   - Check mappers convert between entities and DTOs
   - Ensure sensitive fields (passwords) are excluded from DTOs

6. **Validate JPA Best Practices**
   - Check N+1 queries are prevented with JOIN FETCH or @EntityGraph
   - Verify lazy loading is default for collections
   - Ensure batch processing uses flush and clear for large datasets
   - Check cascade operations are appropriate

7. **Review REST API Patterns**
   - Verify correct HTTP methods (GET, POST, PUT, PATCH, DELETE)
   - Check appropriate status codes (200, 201, 204, 400, 404, 500)
   - Ensure @Valid is used for request validation
   - Validate proper exception handling with global @RestControllerAdvice

8. **Check Security Practices**
   - Verify BCrypt is used for password encoding
   - Ensure no sensitive data in responses or logs
   - Check authentication and authorization on protected endpoints
   - Validate proper CORS and CSRF configuration

9. **Review Testing Approach**
   - Check unit tests use @ExtendWith(MockitoExtension.class)
   - Verify integration tests use appropriate test slices (@WebMvcTest, @DataJpaTest)
   - Ensure @SpringBootTest is not overused
   - Validate MockMvc is used for controller testing

10. **Generate Review Report**
    - For each issue: category (DI, architecture, configuration, etc.), location, problem description, impact, fixed code, priority
    - Create checklist: constructor injection, layer separation, configuration properties, transactions, DTOs, N+1 prevention, HTTP methods, validation, exception handling, security, testing
    - Prioritize findings by impact on application quality and maintainability