---
description: Write comprehensive JUnit/Mockito tests for Java classes
---

Generate comprehensive unit tests for the selected class:

## 1. Test Structure

### JUnit 5 Test Class
```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @Mock
    private EmailService emailService;

    @InjectMocks
    private UserService userService;

    @BeforeEach
    void setUp() {
        // Common setup if needed
    }

    @Test
    void shouldCreateUserSuccessfully() {
        // Test implementation
    }
}
```

## 2. Test Coverage Requirements

### Happy Path Tests
- Test normal, expected behavior
- Valid inputs and expected outputs
- Successful operations

### Edge Cases
- Boundary values (min, max, zero, empty)
- Null inputs
- Empty collections
- Special characters in strings

### Error Cases
- Invalid inputs
- Exceptions thrown
- Error conditions
- Validation failures

### Business Logic
- All conditional branches
- Loop iterations (none, one, many)
- State changes
- Side effects

## 3. AAA Pattern (Arrange-Act-Assert)

```java
@Test
void shouldReturnUserWhenFound() {
    // Arrange - Set up test data and mocks
    User expectedUser = new User(1L, "test@example.com");
    when(userRepository.findById(1L))
        .thenReturn(Optional.of(expectedUser));

    // Act - Execute the method under test
    UserDTO result = userService.findById(1L);

    // Assert - Verify the results
    assertNotNull(result);
    assertEquals("test@example.com", result.email());
    verify(userRepository).findById(1L);
}
```

## 4. Mockito Best Practices

### Mocking
```java
// Mock repository
@Mock
private UserRepository userRepository;

// Stub behavior
when(userRepository.findById(1L))
    .thenReturn(Optional.of(user));

// Throw exceptions
when(userRepository.save(any(User.class)))
    .thenThrow(new DataAccessException("Database error"));

// Argument matchers
when(userRepository.findByEmail(anyString()))
    .thenReturn(Optional.of(user));

// Argument captors
ArgumentCaptor<User> userCaptor = ArgumentCaptor.forClass(User.class);
verify(userRepository).save(userCaptor.capture());
User capturedUser = userCaptor.getValue();
```

### Verification
```java
// Verify method was called
verify(userRepository).save(any(User.class));

// Verify exact arguments
verify(emailService).sendEmail("test@example.com", "Welcome");

// Verify number of invocations
verify(userRepository, times(2)).findById(anyLong());
verify(userRepository, never()).delete(any(User.class));
verify(emailService, atLeastOnce()).sendEmail(anyString(), anyString());

// Verify no interactions
verifyNoInteractions(emailService);

// Verify no more interactions
verifyNoMoreInteractions(userRepository);
```

## 5. Assertions

### JUnit Assertions
```java
// Basic assertions
assertEquals(expected, actual);
assertNotEquals(expected, actual);
assertTrue(condition);
assertFalse(condition);
assertNull(value);
assertNotNull(value);

// Collection assertions
assertIterableEquals(expectedList, actualList);
assertArrayEquals(expectedArray, actualArray);

// Exception assertions
assertThrows(UserNotFoundException.class, () -> {
    userService.findById(999L);
});

Exception ex = assertThrows(ValidationException.class, () -> {
    userService.createUser(invalidRequest);
});
assertEquals("Invalid email", ex.getMessage());

// Multiple assertions
assertAll(
    () -> assertEquals("John", user.getName()),
    () -> assertEquals(30, user.getAge()),
    () -> assertTrue(user.isActive())
);
```

### AssertJ (Recommended)
```java
// More readable assertions
assertThat(user).isNotNull();
assertThat(user.getEmail()).isEqualTo("test@example.com");
assertThat(users).hasSize(3)
                 .extracting(User::getName)
                 .containsExactly("Alice", "Bob", "Charlie");

assertThat(result)
    .isInstanceOf(UserDTO.class)
    .hasFieldOrPropertyWithValue("id", 1L)
    .hasFieldOrPropertyWithValue("email", "test@example.com");
```

## 6. Test Scenarios to Cover

### Service Layer Tests
```java
// 1. Successful operations
@Test
void shouldCreateUserSuccessfully() {
    CreateUserRequest request = new CreateUserRequest("test@example.com", "password123");
    User savedUser = new User(1L, "test@example.com");

    when(userRepository.save(any(User.class))).thenReturn(savedUser);

    UserDTO result = userService.createUser(request);

    assertNotNull(result);
    assertEquals("test@example.com", result.email());
    verify(userRepository).save(any(User.class));
}

// 2. Not found scenarios
@Test
void shouldThrowExceptionWhenUserNotFound() {
    when(userRepository.findById(1L)).thenReturn(Optional.empty());

    assertThrows(UserNotFoundException.class, () -> {
        userService.findById(1L);
    });
}

// 3. Validation failures
@Test
void shouldThrowExceptionForInvalidEmail() {
    CreateUserRequest request = new CreateUserRequest("invalid-email", "password");

    assertThrows(ValidationException.class, () -> {
        userService.createUser(request);
    });
}

// 4. Side effects
@Test
void shouldSendWelcomeEmailAfterUserCreation() {
    CreateUserRequest request = new CreateUserRequest("test@example.com", "password123");
    when(userRepository.save(any(User.class)))
        .thenReturn(new User(1L, "test@example.com"));

    userService.createUser(request);

    verify(emailService).sendWelcomeEmail("test@example.com");
}

// 5. Transaction behavior
@Test
void shouldRollbackOnFailure() {
    when(userRepository.save(any(User.class)))
        .thenThrow(new DataAccessException("DB Error"));

    assertThrows(DataAccessException.class, () -> {
        userService.createUser(new CreateUserRequest("test@example.com", "pwd"));
    });

    verify(emailService, never()).sendWelcomeEmail(anyString());
}
```

### Repository Tests (Optional - Spring Data)
```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired
    private UserRepository userRepository;

    @Test
    void shouldFindUserByEmail() {
        User user = new User();
        user.setEmail("test@example.com");
        userRepository.save(user);

        Optional<User> found = userRepository.findByEmail("test@example.com");

        assertTrue(found.isPresent());
        assertEquals("test@example.com", found.get().getEmail());
    }
}
```

## 7. Parameterized Tests

```java
@ParameterizedTest
@ValueSource(strings = {"", "  ", "invalid", "test@", "@example.com"})
void shouldRejectInvalidEmails(String email) {
    assertFalse(emailValidator.isValid(email));
}

@ParameterizedTest
@CsvSource({
    "test@example.com, true",
    "invalid-email, false",
    "user@domain, false",
    "user@domain.com, true"
})
void shouldValidateEmailFormats(String email, boolean expected) {
    assertEquals(expected, emailValidator.isValid(email));
}

@ParameterizedTest
@MethodSource("provideUserTestData")
void shouldValidateUsers(User user, boolean expected) {
    assertEquals(expected, userValidator.isValid(user));
}

static Stream<Arguments> provideUserTestData() {
    return Stream.of(
        Arguments.of(new User("valid@email.com"), true),
        Arguments.of(new User(""), false),
        Arguments.of(null, false)
    );
}
```

## 8. Test Data Builders

```java
// Test data builder for complex objects
class UserTestBuilder {
    private Long id = 1L;
    private String email = "test@example.com";
    private String name = "Test User";
    private boolean active = true;

    public UserTestBuilder withId(Long id) {
        this.id = id;
        return this;
    }

    public UserTestBuilder withEmail(String email) {
        this.email = email;
        return this;
    }

    public UserTestBuilder inactive() {
        this.active = false;
        return this;
    }

    public User build() {
        User user = new User();
        user.setId(id);
        user.setEmail(email);
        user.setName(name);
        user.setActive(active);
        return user;
    }
}

// Usage in tests
@Test
void shouldDeactivateUser() {
    User user = new UserTestBuilder()
        .withId(1L)
        .withEmail("test@example.com")
        .build();

    userService.deactivate(user.getId());

    verify(userRepository).save(argThat(u -> !u.isActive()));
}
```

## 9. Testing Async Methods

```java
@Test
void shouldProcessAsyncTask() throws Exception {
    CompletableFuture<String> future = asyncService.processAsync();

    String result = future.get(5, TimeUnit.SECONDS);

    assertEquals("Processed", result);
}

@Test
void shouldHandleAsyncException() {
    CompletableFuture<String> future = asyncService.failingAsync();

    assertThrows(ExecutionException.class, () -> {
        future.get(5, TimeUnit.SECONDS);
    });
}
```

## 10. Test Naming Conventions

Use descriptive names:
- `shouldReturnUserWhenFound()`
- `shouldThrowExceptionWhenUserNotFound()`
- `shouldSendEmailAfterSuccessfulRegistration()`
- `shouldValidateEmailFormat()`

Or Given-When-Then:
- `givenUserExists_whenFindById_thenReturnUser()`
- `givenInvalidEmail_whenCreateUser_thenThrowException()`

## 11. Code Coverage Goals

Aim for:
- **Line Coverage**: >80%
- **Branch Coverage**: >75%
- **Method Coverage**: 100% for public methods

Don't just chase numbers - write meaningful tests.

## Output Format

For each class to test, generate:

1. **Test Class**: Complete test class with all necessary annotations
2. **Setup**: Mock setup and common test data
3. **Happy Path Tests**: Normal operation tests
4. **Edge Case Tests**: Boundary and special cases
5. **Error Tests**: Exception and error handling
6. **Verification**: Proper mocking verification
7. **Coverage Report**: Estimated coverage

Include:
- Proper test names
- AAA pattern
- Comprehensive assertions
- Mock verifications
- Test data builders (if needed)
- Parameterized tests (for multiple inputs)

Ensure tests are:
- Independent (can run in any order)
- Fast (no real DB/network calls)
- Repeatable (same result every time)
- Readable (clear intent)
- Maintainable (easy to update)
