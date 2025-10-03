---
description: Sync feature branch with main to resolve conflicts and stay up-to-date
---

# Sync Branch Command

Keep feature branch synchronized with main branch to avoid conflicts and stay current.

## Instructions

Follow this systematic approach:

1. **Check Current Branch Status**
   - Verify current branch: `git branch --show-current`
   - Check for uncommitted changes: `git status`
   - If changes exist, commit or stash them first
   - Review current branch history: `git log --oneline -5`

2. **Fetch Latest Changes**
   - Fetch all remote updates: `git fetch origin`
   - Check how far behind main: `git rev-list --count HEAD..origin/main`
   - Review what changed: `git log HEAD..origin/main --oneline`
   - Identify potential conflicts

3. **Choose Sync Strategy**

   **Option A: Rebase (Cleaner History - Recommended)**
   - Keeps linear history
   - Avoids merge commits
   - Better for feature branches
   - Use when: Branch not yet pushed or you control it

   **Option B: Merge (Safer)**
   - Preserves complete history
   - Creates merge commit
   - Safer for shared branches
   - Use when: Branch is shared with others

4. **Sync with Rebase (Recommended)**
   ```bash
   # Ensure on feature branch
   git checkout feature/your-feature

   # Fetch latest main
   git fetch origin

   # Rebase onto main
   git rebase origin/main

   # Or interactive rebase to clean up
   git rebase -i origin/main
   ```

5. **Sync with Merge (Alternative)**
   ```bash
   # Ensure on feature branch
   git checkout feature/your-feature

   # Fetch and merge main
   git fetch origin
   git merge origin/main

   # Or in one command
   git pull origin main
   ```

6. **Handle Rebase Conflicts**
   - If conflicts occur:
     ```bash
     # View conflicted files
     git status

     # Open conflicted files, look for:
     <<<<<<< HEAD (your changes)
     =======
     >>>>>>> commit-hash (main changes)

     # Resolve conflicts manually
     # Remove conflict markers
     # Keep necessary changes from both sides

     # After resolving each file
     git add <resolved-file>

     # Continue rebase
     git rebase --continue
     ```
   - If stuck: `git rebase --abort` to cancel

7. **Handle Merge Conflicts**
   - If conflicts occur:
     ```bash
     # View conflicted files
     git status

     # Resolve conflicts in each file
     # Remove conflict markers

     # Stage resolved files
     git add <resolved-files>

     # Complete merge
     git commit
     # Editor opens with merge message
     # Save and close
     ```

8. **Verify Sync**
   - Check history is clean: `git log --oneline --graph -10`
   - Ensure all changes are present
   - Verify main changes are incorporated
   - Test that everything works:
     ```bash
     mvn clean install
     mvn test
     ```

9. **Update Remote Branch**
   - If branch was already pushed:
     ```bash
     # After rebase (force push needed)
     git push --force-with-lease origin feature/your-feature

     # After merge (normal push)
     git push origin feature/your-feature
     ```

10. **Best Practices**
    - Sync regularly (daily or before each work session)
    - Sync before creating Pull Request
    - Resolve conflicts early when they're small
    - Test after every sync
    - Communicate with team about rebases
    - Never force push to shared branches

11. **When to Sync**
    - Daily if main is active
    - Before starting new work
    - Before creating Pull Request
    - After main gets important updates
    - When CI/CD fails due to base branch changes
    - Before requesting code review

12. **Common Scenarios**

    **Daily Sync:**
    ```bash
    # Morning routine
    git checkout main
    git pull origin main
    git checkout feature/my-feature
    git rebase main
    # Resolve any conflicts
    mvn clean install
    # Continue work
    ```

    **Pre-PR Sync:**
    ```bash
    # Before creating PR
    git fetch origin
    git rebase -i origin/main
    # Clean up commits, resolve conflicts
    mvn clean install
    mvn test
    git push --force-with-lease origin feature/my-feature
    # Now create PR
    ```

    **Emergency Hotfix Integrated:**
    ```bash
    # Hotfix was merged to main
    git fetch origin
    git rebase origin/main
    # Test with hotfix changes
    mvn test
    git push --force-with-lease origin feature/my-feature
    ```

13. **Troubleshooting**
    - **Too many conflicts**: Consider rebasing incrementally
    - **Lost commits**: Check `git reflog`, recover if needed
    - **Tests fail after sync**: Main introduced breaking changes, adapt feature
    - **Force push rejected**: Someone else pushed, fetch and rebase again

14. **Automated Sync Script**
    ```bash
    #!/bin/bash
    # sync-feature.sh

    FEATURE_BRANCH=$(git branch --show-current)

    echo "Syncing $FEATURE_BRANCH with main..."

    # Stash if needed
    if ! git diff-index --quiet HEAD --; then
        echo "Stashing changes..."
        git stash
        STASHED=true
    fi

    # Fetch and rebase
    git fetch origin
    git rebase origin/main

    if [ $? -eq 0 ]; then
        echo "Rebase successful!"

        # Pop stash if we stashed
        if [ "$STASHED" = true ]; then
            git stash pop
        fi

        # Run tests
        echo "Running tests..."
        mvn test
    else
        echo "Conflicts detected. Resolve and run 'git rebase --continue'"
    fi
    ```

Keep your feature branch in sync to minimize merge conflicts and integration issues.