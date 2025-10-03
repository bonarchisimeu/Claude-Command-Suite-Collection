---
description: Clean up commit history with interactive rebase before merging
---

# Interactive Rebase Command

Clean up and organize commit history using interactive rebase before creating Pull Requests.

## Instructions

Follow this systematic approach:

1. **When to Use Interactive Rebase**
   - Before creating a Pull Request
   - To squash "WIP" or "fix typo" commits
   - To reorder commits logically
   - To edit commit messages for clarity
   - To split large commits into smaller ones
   - To remove debugging or experimental commits

2. **Safety First**
   - NEVER rebase commits already pushed to shared branches (main, develop)
   - ONLY rebase your own feature branches
   - Create backup branch: `git branch backup-feature-name`
   - Ensure working directory is clean: `git status`
   - Commit or stash any changes first

3. **Start Interactive Rebase**
   - Rebase last N commits:
     ```bash
     git rebase -i HEAD~5  # Last 5 commits
     ```
   - Rebase from specific commit:
     ```bash
     git rebase -i <commit-hash>
     ```
   - Rebase from main branch:
     ```bash
     git rebase -i main
     ```

4. **Interactive Rebase Commands**
   - **pick**: Keep commit as is (default)
   - **reword**: Change commit message
   - **edit**: Modify commit content
   - **squash**: Combine with previous commit, keep both messages
   - **fixup**: Combine with previous commit, discard this message
   - **drop**: Remove commit entirely
   - **exec**: Run shell command after commit

5. **Common Scenarios**

   **Squash "WIP" commits:**
   ```
   pick a1b2c3d feat: Add user authentication
   fixup d4e5f6g WIP: debug auth
   fixup g7h8i9j fix typo
   fixup j0k1l2m update tests
   pick m3n4o5p feat: Add password validation
   ```

   **Reorder commits logically:**
   ```
   pick a1b2c3d feat: Add User entity
   pick d4e5f6g feat: Add UserRepository
   pick g7h8i9j feat: Add UserService
   pick j0k1l2m test: Add User tests
   # Reorder to group related changes
   ```

   **Split commits with edit:**
   ```
   edit a1b2c3d feat: Add user auth and validation
   # Git will stop at this commit
   # Reset to unstage: git reset HEAD~
   # Stage and commit separately
   git add src/auth/
   git commit -m "feat: Add user authentication"
   git add src/validation/
   git commit -m "feat: Add input validation"
   git rebase --continue
   ```

6. **Reword Commit Messages**
   - Change `pick` to `reword` for commits
   - Save and close the rebase file
   - Editor opens for each reword commit
   - Update message following conventions:
     ```
     feat: Add comprehensive user authentication

     Implement JWT-based authentication with refresh tokens.
     Replace session-based auth for better scalability.
     ```

7. **Handle Conflicts**
   - If conflicts occur during rebase:
     ```bash
     # View conflicted files
     git status

     # Resolve conflicts in files
     # Edit files, remove conflict markers

     # Stage resolved files
     git add <resolved-files>

     # Continue rebase
     git rebase --continue
     ```
   - To abort rebase: `git rebase --abort`

8. **After Interactive Rebase**
   - Review new history: `git log --oneline`
   - Verify commits are clean and logical
   - Check if all intended changes are present
   - Test to ensure nothing broke:
     ```bash
     mvn clean install
     mvn test
     ```

9. **Force Push (Carefully)**
   - If branch was already pushed:
     ```bash
     git push --force-with-lease origin feature-branch
     ```
   - Use `--force-with-lease` instead of `--force` (safer)
   - Warn team members if they pulled your branch
   - Never force push to main/develop/shared branches

10. **Best Practices**
    - Keep each commit focused on one logical change
    - Write clear, conventional commit messages
    - Squash fixup/WIP commits before PR
    - Aim for 1-5 well-structured commits per PR
    - Each commit should compile and pass tests
    - Rebase early and often (daily if needed)

11. **Example Workflow**
    ```bash
    # You have messy commits
    git log --oneline
    # a1b2c3d WIP
    # d4e5f6g fix tests
    # g7h8i9j feat: Add authentication
    # j0k1l2m debug
    # k3l4m5n feat: Add User service

    # Create backup
    git branch backup-auth-feature

    # Start interactive rebase
    git rebase -i HEAD~5

    # In editor, clean up:
    pick k3l4m5n feat: Add User service
    pick g7h8i9j feat: Add authentication
    fixup j0k1l2m debug
    fixup a1b2c3d WIP
    fixup d4e5f6g fix tests

    # Save and close
    # Git squashes commits

    # Review result
    git log --oneline
    # k3l4m5n feat: Add User service
    # g7h8i9j feat: Add authentication (includes all fixup commits)

    # Test everything works
    mvn clean install

    # Force push to update remote
    git push --force-with-lease origin feature/auth
    ```

12. **Advanced: Autosquash**
    - Create fixup commits automatically:
      ```bash
      git commit --fixup=<commit-hash>
      ```
    - Rebase with autosquash:
      ```bash
      git rebase -i --autosquash main
      ```
    - Git automatically marks commits for squashing

Interactive rebase creates clean, reviewable Pull Request history.