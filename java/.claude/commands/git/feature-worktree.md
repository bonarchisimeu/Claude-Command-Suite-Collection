---
description: Develop a feature in isolated worktree with automated workflow (plan → code → test → commit → PR/MR)
---

# Feature Worktree Command

Develop a complete feature in an isolated git worktree with automated workflow from planning to Pull Request creation.

## Arguments

**$ARGUMENTS** - Can be:
- **File path**: Path to a file containing feature instructions/specifications
- **Issue number**: GitHub issue number (e.g., `#123`) or GitLab issue number (`!45`)
- **Issue URL**: Full URL to GitHub or GitLab issue

## Instructions

### Phase 1: Setup & Information Gathering

1. **Parse Arguments and Fetch Information**
   - If $ARGUMENTS is a file path:
     - Read the file content to get feature specifications
     - Extract requirements, acceptance criteria, and technical details
   - If $ARGUMENTS is an issue number or URL:
     - Detect if GitHub (use `gh`) or GitLab (use `glab`)
     - Fetch issue details: `gh issue view <number>` or `glab issue view <number>`
     - Extract title, description, labels, assignees, and comments
     - Parse acceptance criteria and technical requirements
   - Store feature name, description, and requirements

2. **Verify Git Repository State**
   - Check current repository is clean: `git status`
   - Ensure on main/master branch or appropriate base branch
   - Pull latest changes: `git pull origin main`
   - Verify no uncommitted changes in main workspace
   - Check if feature branch already exists

3. **Create Worktree for Feature**
   - Generate branch name from feature (e.g., `feature/add-user-authentication`)
   - Create worktree directory: `git worktree add ../project-feature-name feature/branch-name`
   - Navigate to worktree: `cd ../project-feature-name`
   - Verify worktree is on correct branch
   - Confirm clean working directory

### Phase 2: Planning

4. **Analyze Codebase for Feature Implementation**
   - Search for related files and components
   - Identify files that need modification:
     - Domain models/entities
     - Services and business logic
     - Controllers/REST endpoints
     - Repositories/DAOs
     - Configuration files
     - Tests
   - Check for existing similar features or patterns
   - Review dependencies that might be needed
   - Identify potential conflicts or integration points

5. **Create Implementation Plan**
   - Break down feature into logical steps
   - Order tasks by dependency (what must be done first)
   - Plan file structure:
     - New files to create
     - Existing files to modify
     - Configuration changes needed
   - Identify testing strategy:
     - Unit tests required
     - Integration tests needed
     - Manual testing scenarios
   - Consider edge cases and error handling
   - Plan for backward compatibility if needed

6. **Validate Plan**
   - Review plan against requirements
   - Check if all acceptance criteria are covered
   - Verify no critical files are missed
   - Confirm approach follows project patterns
   - Identify any risky changes that need extra care

### Phase 3: Implementation

7. **Implement Feature Step-by-Step**
   - Follow the plan sequentially
   - For each step:
     - Make focused, incremental changes
     - Write/update code following project conventions
     - Add JavaDoc and comments where needed
     - Implement error handling
     - Consider performance implications
   - Track progress through plan steps

8. **Write Tests as You Go**
   - Write unit tests for new methods/classes
   - Create integration tests for new endpoints
   - Add test data builders if needed
   - Ensure tests cover:
     - Happy path scenarios
     - Edge cases
     - Error conditions
     - Boundary values

9. **Continuous Validation**
   - After each significant change:
     - Run compilation: `mvn compile` or `./gradlew compileJava`
     - Fix any compilation errors immediately
     - Run relevant tests: `mvn test -Dtest=ClassName` or `./gradlew test --tests ClassName`
     - Address test failures before proceeding

### Phase 4: Quality Assurance

10. **Run Complete Build**
    - Execute full build: `mvn clean install` or `./gradlew build`
    - Ensure zero compilation errors
    - Verify all tests pass (including existing ones)
    - Check for any warnings and address critical ones
    - Run static analysis if configured (SonarQube, SpotBugs)

11. **Code Quality Checks**
    - Remove all debug code and System.out.println statements
    - Delete commented-out code
    - Clean up unused imports
    - Verify code formatting matches project style
    - Check for TODO comments and address or document them
    - Ensure no sensitive data (passwords, keys) in code

12. **Security and Best Practices Review**
    - Check for SQL injection vulnerabilities
    - Verify input validation
    - Ensure proper exception handling
    - Review authentication/authorization if applicable
    - Check for hardcoded secrets
    - Validate logging (no sensitive data logged)

13. **Test Feature End-to-End**
    - If Spring Boot application, start it: `mvn spring-boot:run`
    - Test all new endpoints/functionality manually
    - Verify feature works as specified
    - Test error scenarios
    - Check logs for any issues
    - Stop application

### Phase 5: Commit

14. **Prepare Clean Commit**
    - Review all changes: `git diff`
    - Stage related files only: `git add <specific-files>`
    - Verify staged changes: `git diff --staged`
    - Ensure no unintended files are staged

15. **Write Detailed Commit Message**
    - Format: `feat: Brief feature description`
    - Include comprehensive body:
      ```
      feat: Add JWT-based user authentication

      Implement secure authentication system using JWT tokens to replace
      session-based authentication. This improves scalability and enables
      stateless API authentication.

      Changes:
      - Add JwtTokenProvider service for token generation/validation
      - Create AuthController with login/register endpoints
      - Implement JwtAuthenticationFilter for request authentication
      - Add UserDetailsService implementation
      - Configure Spring Security with JWT support
      - Add authentication configuration properties

      Testing:
      - All existing tests pass (mvn test)
      - Added 15 unit tests for JwtTokenProvider
      - Added 8 integration tests for auth endpoints
      - Manually tested login/logout flows
      - Tested token expiration and refresh

      Security:
      - JWT secret stored in environment variable
      - Passwords hashed with BCrypt (cost factor 12)
      - Tokens expire after 1 hour
      - Refresh tokens implemented with rotation

      Fixes #123
      ```

16. **Commit Changes**
    - Execute commit: `git commit` (opens editor with prepared message)
    - Or use heredoc for message
    - Verify commit was created: `git log -1`
    - Check commit includes all intended changes

### Phase 6: Pull/Merge Request

17. **Push Feature Branch**
    - Push to remote: `git push origin feature/branch-name`
    - Or set upstream: `git push -u origin feature/branch-name`
    - Verify push succeeded

18. **Create Pull Request (GitHub) or Merge Request (GitLab)**

    **For GitHub:**
    ```bash
    gh pr create \
      --title "feat: Add JWT-based user authentication" \
      --body "$(cat <<'EOF'
    ## Summary
    Implements JWT-based authentication to replace session-based auth, improving scalability and enabling stateless API authentication.

    ## Changes
    - ✅ JWT token generation and validation service
    - ✅ Authentication endpoints (login, register, refresh)
    - ✅ JWT authentication filter
    - ✅ Spring Security configuration
    - ✅ Comprehensive test coverage

    ## Testing
    - [x] All unit tests pass (15 new tests)
    - [x] All integration tests pass (8 new tests)
    - [x] Manual testing completed
    - [x] Security review performed
    - [x] Build succeeds: `mvn clean install`

    ## Security Considerations
    - JWT secret externalized to environment variable
    - BCrypt password hashing (cost 12)
    - Token expiration: 1 hour
    - Refresh token rotation implemented

    ## Checklist
    - [x] Code follows project conventions
    - [x] Tests added and passing
    - [x] Documentation updated
    - [x] No sensitive data in code
    - [x] Security best practices followed

    Closes #123
    EOF
    )"
    ```

    **For GitLab:**
    ```bash
    glab mr create \
      --title "feat: Add JWT-based user authentication" \
      --description "$(cat <<'EOF'
    ## Summary
    [Same content as GitHub]
    EOF
    )" \
      --label "feature,enhancement" \
      --assignee @me
    ```

19. **Link to Issue**
    - Ensure PR/MR references the original issue
    - Use keywords: `Closes #123`, `Fixes #123`, `Resolves #123`
    - Add related issues: `Relates to #456`

20. **Post-Creation Verification**
    - Verify PR/MR was created successfully
    - Check CI/CD pipeline starts automatically
    - Review PR/MR in browser to ensure formatting is correct
    - Confirm issue is linked
    - Add reviewers if not auto-assigned

### Phase 7: Cleanup (Optional)

21. **Return to Main Workspace**
    - Navigate back: `cd <original-workspace>`
    - Verify main workspace is still clean
    - Continue other work or wait for review

22. **After PR/MR is Merged**
    - Delete worktree: `git worktree remove ../project-feature-name`
    - Delete local branch: `git branch -d feature/branch-name`
    - Update main branch: `git pull origin main`
    - Verify feature is in main

## Error Handling

- **If build fails**: Fix errors, re-run tests, don't commit until green
- **If tests fail**: Debug and fix, ensure all tests pass before commit
- **If worktree creation fails**: Check if branch exists, try different name
- **If PR/MR creation fails**: Check gh/glab authentication, verify remote access
- **If conflicts exist**: Resolve conflicts in worktree before PR/MR

## Notes

- Worktree keeps main workspace clean and available
- All work is isolated until ready to merge
- Automated workflow ensures quality at each step
- PR/MR is created only after all validations pass
- Easy to abandon feature by deleting worktree without affecting main

## Example Usage

```bash
# With issue number
/feature-worktree #123

# With issue URL
/feature-worktree https://github.com/user/repo/issues/123

# With spec file
/feature-worktree docs/features/user-auth-spec.md
```

This command automates the entire feature development lifecycle in an isolated, professional workflow.