/---
description: Generate Spring Boot integration tests for REST APIs and components
---

# Integration Test Gen Command

Generate comprehensive integration tests for Spring Boot applications.

## Instructions

Follow this systematic approach:

1. **Generate REST API Tests**
   - Create tests for all CRUD operations (GET, POST, PUT, PATCH, DELETE)
   - Add tests for each endpoint returning appropriate status codes
   - Include validation tests for required fields and format constraints
   - Test error responses (400, 404, 500)
   - Verify authentication and authorization rules
   - Use @SpringBootTest and @AutoConfigureMockMvc with MockMvc

2. **Create Database Integration Tests**
   - Generate repository tests using @DataJpaTest
   - Test custom query methods
   - Verify relationships and joins work correctly
   - Test cascade operations
   - Add tests to prevent N+1 queries using JOIN FETCH or @EntityGraph
   - Use TestEntityManager for test data setup

3. **Build Service Layer Integration Tests**
   - Create tests with real dependencies using @SpringBootTest
   - Test business logic with actual database interactions
   - Verify transaction behavior and rollback on errors
   - Test exception handling propagates correctly
   - Confirm side effects (emails sent, events published)

4. **Add Security Integration Tests**
   - Test public endpoints allow access without authentication
   - Verify protected endpoints deny access without authentication
   - Test role-based access control (user vs admin)
   - Verify authentication flows (login, token validation)
   - Use @WithMockUser for authenticated test contexts

5. **Create External Service Tests**
   - Use WireMock to mock external HTTP APIs
   - Test successful API responses
   - Add timeout and error scenario tests
   - Verify retry logic with scenario-based mocking
   - Test circuit breaker behavior if applicable

6. **Generate Testcontainers Tests**
   - Create tests using real databases with Testcontainers
   - Configure @DynamicPropertySource for container connection details
   - Test actual SQL queries against real database
   - Verify data persistence and retrieval

7. **Implement Test Data Management**
   - Create test data factories and builders for easy object creation
   - Use @BeforeEach for consistent test data setup
   - Implement cleanup with @AfterEach or @DirtiesContext
   - Provide helper methods for common test scenarios

8. **Configure Test Profiles**
   - Create application-test.yml with test-specific settings
   - Use in-memory H2 database for fast tests
   - Configure minimal logging for cleaner output
   - Set up appropriate test data initialization

9. **Generate Complete Test Classes**
   - Provide full test class structure with annotations
   - Include setup and teardown methods
   - Add comprehensive assertions using MockMvc matchers
   - Follow naming conventions (shouldDoSomethingWhenCondition)
   - Ensure tests are runnable and independent