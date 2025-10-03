---
description: Create test data builders and fixtures for easier test writing
---

# Test Data Builder Command

Generate test data builders, factories, and fixtures to simplify test data creation.

## Instructions

Follow this systematic approach:

1. **Create Fluent Test Builders**
   - Generate builder class for each domain entity
   - Provide sensible defaults for all fields
   - Include withX() methods for each field that return builder for chaining
   - Add convenience methods (inactive(), active(), withRole())
   - Implement build() method that constructs the object
   - Add static factory methods (aUser(), anAdmin()) for readability

2. **Generate Test Data Factories**
   - Create factory class with static creation methods
   - Implement createX() methods with default values
   - Use AtomicLong for unique ID generation
   - Provide specialized factory methods (createAdminUser(), createInactiveUser())
   - Add methods for creating related objects (createOrder(user, products...))
   - Include DTO creation methods matching entities

3. **Implement Object Mothers**
   - Create mother classes with standard() factory method
   - Provide named scenarios (admin(), inactive(), expensive(), outOfStock())
   - Use builder pattern internally for flexibility
   - Allow method chaining with modifications (standard().toBuilder().withEmail()...)

4. **Create JSON Fixtures**
   - Generate helper class to load fixture files from resources
   - Provide loadFixture(filename) for raw JSON strings
   - Implement loadFixtureAs(filename, Class) for deserialization
   - Add loadFixtureAsList(filename, Class) for collections
   - Create sample JSON fixture files in src/test/resources/fixtures/

5. **Add Randomized Data Generators**
   - Use Faker library for realistic random data
   - Create randomEmail(), randomName(), randomString() methods
   - Implement randomInt(min, max), randomPrice(), randomDateTime()
   - Add randomEnum(Class) for random enum values
   - Integrate with builders (randomUser(), randomProduct())

6. **Generate Database Fixtures**
   - Create SQL fixture files in src/test/resources/
   - Provide setup SQL (INSERT statements for test data)
   - Include cleanup SQL (DELETE or TRUNCATE)
   - Use with @Sql annotation for test methods

7. **Build Persistent Builders**
   - Create @Component builder that auto-persists to database
   - Inject repositories and required services
   - Provide create() method that saves and returns persisted entity
   - Add createAndFlush() for immediate persistence

8. **Create Centralized Test Utilities**
   - Build TestDataUtils class combining all approaches
   - Organize by entity (Users.builder(), Users.standard(), Users.random())
   - Include Fixtures.load() and Fixtures.loadAs() methods
   - Provide convenient access to all test data creation strategies

9. **Generate Complete Usage Examples**
   - Show how to use builders in tests
   - Demonstrate factory methods for quick creation
   - Illustrate object mothers for standard scenarios
   - Provide examples of fixture loading
   - Show randomized data for property-based testing