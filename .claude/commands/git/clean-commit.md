---
description: Create clean commits for Java projects with detailed commit messages
---

# Clean Commit Command

Create clean, atomic commits for Java projects with detailed commit messages and proper validation.

## Instructions

Follow this systematic approach:

1. **Pre-Commit Verification**
   - Run Maven build: `mvn clean compile` or Gradle: `./gradlew build`
   - Ensure all tests pass: `mvn test` or `./gradlew test`
   - Verify no compilation errors or warnings
   - Check code formatting is correct
   - Confirm application starts successfully if applicable

2. **Review Changes**
   - Run `git status` to see all modified files
   - Run `git diff` to review all changes in detail
   - Verify no debug code, System.out.println, or TODO comments added
   - Check no commented-out code is being committed
   - Ensure no sensitive data (passwords, API keys, connection strings)
   - Confirm no IDE-specific files (.iml, .idea folders unless intentional)

3. **Clean Up Code**
   - Remove unused imports
   - Delete commented-out code blocks
   - Remove System.out.println and debug statements
   - Clean up unnecessary TODO comments
   - Verify code follows project formatting standards

4. **Verify Major Changes**
   - Before committing breaking changes, review impact
   - Check if database migrations are needed
   - Verify backward compatibility
   - Confirm configuration changes are documented
   - Test with different profiles (dev, prod) if applicable

5. **Stage Related Changes Only**
   - Stage only files related to this specific change
   - Use `git add <specific-files>` not `git add .`
   - Split unrelated changes into separate commits
   - Review staged changes: `git diff --staged`

6. **Write Commit Message - Subject**
   - Format: `type: Brief description (max 50 chars)`
   - Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`
   - Use imperative mood: "Add feature" not "Added feature"
   - Be specific: "Fix NPE in UserService.validateEmail()" not "Fix bug"
   - Examples:
     - `feat: Add JWT authentication to REST API`
     - `fix: Prevent NPE when user email is null`
     - `refactor: Extract order validation to separate service`
     - `test: Add integration tests for payment processing`

7. **Write Commit Body**
   - Leave blank line after subject
   - Explain WHAT and WHY (not HOW)
   - Include:
     - Problem being solved
     - Why this approach was chosen
     - Any important technical decisions
     - Impact on existing functionality
   - Wrap at 72 characters

8. **Add Java-Specific Details**
   - Maven/Gradle dependency changes
   - Spring Boot configuration updates
   - Database schema changes or migrations
   - API endpoint changes (breaking or new)
   - Performance implications
   - Thread safety considerations

9. **Include Testing Info**
   - Confirm all tests pass
   - List new tests added
   - Describe test scenarios covered
   - Note manual testing performed

10. **Add Footer**
    - Reference issues: `Fixes #123`, `Closes #456`
    - Note breaking changes: `BREAKING CHANGE: description`
    - Add co-authors if pair programming

11. **Example Commit**
    ```
    feat: Add email validation in user registration

    Implement comprehensive email validation to prevent invalid
    email addresses from being registered. Uses regex pattern
    to validate format and checks against disposable email domains.

    Changes:
    - Add EmailValidator utility class
    - Update UserService.registerUser() to validate email
    - Add validation exception handling in UserController
    - Create EmailValidationException for invalid emails

    Testing:
    - All existing tests pass (mvn test)
    - Added 8 new unit tests for EmailValidator
    - Tested with various valid/invalid email formats

    Fixes #234
    ```

12. **Final Verification Before Commit**
    - Build succeeds: `mvn clean install` or `./gradlew build`
    - All tests pass
    - No compilation warnings
    - Code is properly formatted
    - Commit message is clear and complete

13. **Important Changes Warning**
    - Before committing changes to:
      - Database schema or migrations
      - API contracts (breaking changes)
      - Security configurations
      - Dependency versions (major updates)
    - Inform team/reviewer about the impact
    - Document migration steps if needed
    - Consider feature flags for risky changes

Create professional commits that make Java project history clear and maintainable.