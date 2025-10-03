---
description: Manage git worktrees for parallel development workflows
---

# Worktree Helper Command

Manage multiple git worktrees for parallel development, testing, and hotfix workflows.

## Instructions

Follow this systematic approach:

1. **List All Worktrees**
   - Show all active worktrees: `git worktree list`
   - Display branch, path, and commit for each
   - Identify main workspace and additional worktrees
   - Check for stale or abandoned worktrees

2. **Create New Worktree**
   - For new feature branch:
     ```bash
     git worktree add ../project-feature-name feature/feature-name
     ```
   - For existing branch:
     ```bash
     git worktree add ../project-branch-name existing-branch
     ```
   - For hotfix from main:
     ```bash
     git worktree add ../project-hotfix hotfix/issue-description
     ```
   - For testing specific commit:
     ```bash
     git worktree add ../project-test-commit commit-hash
     ```

3. **Navigate Between Worktrees**
   - Use cd to switch: `cd ../project-worktree-name`
   - Each worktree is independent working directory
   - Can have different branches checked out simultaneously
   - Changes in one don't affect others

4. **Use Cases**

   **Parallel Feature Development:**
   - Work on multiple features without switching branches
   - Keep build artifacts separate
   - Test different implementations side by side

   **Urgent Hotfix:**
   - Create hotfix worktree from production branch
   - Fix critical bug without disrupting current work
   - Test and deploy hotfix independently
   - Continue feature work in original worktree

   **Code Review:**
   - Create worktree for PR branch
   - Build and test the PR locally
   - Review code without affecting your work
   - Easy comparison with your branch

   **CI/CD Testing:**
   - Create worktree for main branch
   - Run production build while developing
   - Verify feature doesn't break main
   - Test integration before merging

5. **Best Practices for Java Projects**
   - Each worktree has own `target/` or `build/` directory
   - Can run different Spring Boot profiles simultaneously
   - Compile and test in parallel
   - Independent Maven/Gradle cache per worktree
   - Different database connections per worktree

6. **Remove Worktree**
   - When done with feature:
     ```bash
     git worktree remove ../project-feature-name
     ```
   - Or with force if changes exist:
     ```bash
     git worktree remove --force ../project-feature-name
     ```
   - Clean up stale worktrees:
     ```bash
     git worktree prune
     ```

7. **Lock/Unlock Worktree**
   - Lock to prevent accidental removal:
     ```bash
     git worktree lock ../project-important
     ```
   - Unlock when ready to remove:
     ```bash
     git worktree unlock ../project-important
     ```

8. **Move Worktree**
   - Move to different location:
     ```bash
     git worktree move ../project-feature ../new-location/project-feature
     ```
   - Update your IDE workspace accordingly

9. **Repair Worktrees**
   - If worktree paths are broken:
     ```bash
     git worktree repair
     ```
   - Run from main repository
   - Fixes administrative files

10. **Common Workflow Examples**

    **Feature Development:**
    ```bash
    # Create feature worktree
    git worktree add ../myapp-auth feature/user-auth
    cd ../myapp-auth
    # Develop feature
    mvn clean install
    # Commit and push
    git push origin feature/user-auth
    # Back to main
    cd ../myapp
    # Remove when merged
    git worktree remove ../myapp-auth
    ```

    **Hotfix Workflow:**
    ```bash
    # In middle of feature development
    cd myapp  # main workspace

    # Create hotfix worktree
    git worktree add ../myapp-hotfix main
    cd ../myapp-hotfix
    git checkout -b hotfix/critical-bug

    # Fix bug
    # Test: mvn test
    # Commit and push
    git push origin hotfix/critical-bug

    # Create PR, get it merged

    # Back to feature work
    cd ../myapp

    # Clean up after merge
    git worktree remove ../myapp-hotfix
    ```

    **PR Review:**
    ```bash
    # Fetch PR branch
    git fetch origin pull/123/head:pr-123

    # Create worktree for review
    git worktree add ../myapp-pr-123 pr-123
    cd ../myapp-pr-123

    # Build and test
    mvn clean install
    mvn test

    # Review code, leave comments

    # Remove after review
    cd ../myapp
    git worktree remove ../myapp-pr-123
    ```

11. **Troubleshooting**
    - **"already exists" error**: Worktree path or branch already in use
    - **"not a valid object" error**: Branch doesn't exist, create it first
    - **Permission errors**: Check file system permissions
    - **Stale worktrees**: Run `git worktree prune` to clean up

12. **Naming Conventions**
    - Use descriptive names: `project-feature-name`
    - Include issue number: `project-issue-123`
    - For hotfixes: `project-hotfix-description`
    - Keep names short but meaningful
    - Use consistent prefix (project name)

Worktrees enable efficient parallel workflows without branch switching overhead.