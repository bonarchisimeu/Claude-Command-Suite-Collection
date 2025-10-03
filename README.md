# Claude Command Suite Collection

A curated collection of environment-specific Claude Code command suites. Each environment contains specialized commands for professional development workflows.

## 🎯 Concept

This repository is a **library of reusable command suites** organized by programming environment. When starting a new project, simply copy the appropriate `.claude` directory into your project to instantly access all specialized commands for that technology stack.

### Example Workflow:

```bash
# Starting a new Spring Boot project
cp -r java/.claude my-spring-boot-project/.claude

# Starting a new Django project (future)
cp -r python/.claude my-django-project/.claude

# Starting a new React project (future)
cp -r javascript/.claude my-react-project/.claude
```

Each environment's `.claude/commands/` directory contains battle-tested commands tailored to that specific technology.

## 📚 Available Environments

### ✅ Java (41 commands)
**Status:** Complete
**Technologies:** Java 17+, Spring Boot, Maven, Gradle
**Path:** `java/.claude/commands/`

Complete suite for Java/Spring Boot development with commands for:
- Development & code quality (11)
- Testing & coverage (6)
- Security analysis (7)
- Performance optimization (6)
- Documentation (5)
- Git workflow (5)
- AI assistance (1)

### 🚧 Coming Soon

- **Python** - Django, Flask, FastAPI commands
- **JavaScript** - Node.js, React, Vue.js commands
- **Go** - Go-specific development commands
- **Rust** - Rust development and cargo commands
- **TypeScript** - TypeScript/Angular commands

## 🗂️ Repository Structure

```
.
├── java/                    # Java environment
│   └── .claude/
│       └── commands/
│           ├── dev/         # 11 commands
│           ├── test/        # 6 commands
│           ├── security/    # 7 commands
│           ├── perf/        # 6 commands
│           ├── docs/        # 5 commands
│           ├── git/         # 5 commands
│           └── help/        # 1 command
│
├── python/                  # (Future) Python environment
│   └── .claude/commands/
│
├── javascript/              # (Future) JavaScript environment
│   └── .claude/commands/
│
└── README.md               # This file
```

## 🚀 How to Use

### 1. Choose Your Environment

Browse available environments and select the one matching your project's technology stack.

### 2. Copy to Your Project

Copy the entire `.claude` directory from the environment to your project:

```bash
# For a Java/Spring Boot project
cd my-spring-boot-project
cp -r /path/to/Claude-Command-Suite/java/.claude .

# For a Python project (when available)
cd my-python-project
cp -r /path/to/Claude-Command-Suite/python/.claude .
```

### 3. Start Using Commands

Commands are immediately available in Claude Code:

```bash
/code-review          # Review your code
/write-test           # Generate tests
/security-scan        # Security analysis
/feature-worktree #123   # Complete feature workflow
```

## 📋 Java Environment Commands

### DEV - Development & Code Quality (11 commands)

| Command | Description |
|---------|-------------|
| `code-review` | Comprehensive code review (SOLID, DRY, clean code) |
| `debug-error` | Debug and diagnose errors systematically |
| `explain-code` | Explain complex code sections |
| `fix-issue` | Fix bugs with guided solutions |
| `refactor-suggest` | Identify refactoring opportunities |
| `smell-detect` | Detect code smells and anti-patterns |
| `cleanup-code` | Automated cleanup (imports, SonarQube issues) |
| `modernize-java` | Upgrade to modern Java features (Records, Pattern Matching) |
| `dependency-analyze` | Analyze Maven/Gradle dependencies |
| `exception-review` | Review exception handling |
| `spring-boot-review` | Spring Boot best practices |

### TEST - Testing & Coverage (6 commands)

| Command | Description |
|---------|-------------|
| `write-test` | Write JUnit/Mockito tests |
| `test-review` | Review test quality |
| `coverage-improve` | Improve code coverage |
| `integration-test-gen` | Generate Spring Boot integration tests |
| `test-data-builder` | Create test data builders |
| `mutation-test` | Setup mutation testing (PIT) |

### SECURITY - Security Analysis (7 commands)

| Command | Description |
|---------|-------------|
| `security-scan` | Comprehensive vulnerability scan |
| `owasp-check` | Check OWASP Top 10 |
| `dependency-vuln` | Scan for CVEs in dependencies |
| `sql-injection-check` | Detect SQL injection |
| `auth-review` | Review auth/authorization |
| `secrets-detect` | Find hardcoded secrets |
| `security-headers` | Configure HTTP security headers |

### PERF - Performance (6 commands)

| Command | Description |
|---------|-------------|
| `perf-analyze` | Analyze performance bottlenecks |
| `db-optimize` | Optimize database queries |
| `cache-suggest` | Suggest caching strategies |
| `memory-analyze` | Memory leak analysis |
| `async-opportunities` | Find async opportunities |
| `startup-optimize` | Optimize Spring Boot startup |

### DOCS - Documentation (5 commands)

| Command | Description |
|---------|-------------|
| `javadoc-generate` | Generate JavaDoc |
| `api-docs` | Create OpenAPI/Swagger docs |
| `readme-generate` | Generate README |
| `architecture-doc` | Document architecture |
| `code-explain` | Explain code sections |

### GIT - Git Workflow (5 commands)

| Command | Description |
|---------|-------------|
| `clean-commit` | Create clean commits |
| `feature-worktree` | **Complete feature workflow** (plan → code → test → commit → PR) |
| `worktree-helper` | Manage git worktrees |
| `interactive-rebase` | Clean commit history |
| `sync-branch` | Sync with main branch |

### HELP - AI Assistance (1 command)

| Command | Description |
|---------|-------------|
| `to-gpt` | Generate prompt for advanced AI |

## 🌟 Featured: feature-worktree

The **`feature-worktree`** command provides a complete automated development workflow:

```bash
/feature-worktree #123    # From GitHub issue
/feature-worktree !45     # From GitLab issue
/feature-worktree specs/feature.md   # From spec file
```

**Automated workflow:**
1. Fetches requirements from issue/file
2. Creates isolated git worktree
3. Plans implementation
4. Implements with tests
5. Runs quality checks
6. Creates clean commit
7. Opens Pull/Merge Request

Everything from requirements to PR in one command!

## 🔧 Requirements

**For Java environment:**
- Claude Code
- Java 17+
- Maven or Gradle
- Git
- GitHub CLI (`gh`) or GitLab CLI (`glab`) for PR/MR commands

**For future environments:**
- Specific requirements will be documented per environment

## 🤝 Contributing New Environments

Want to add a new environment? Follow these steps:

1. **Create environment directory:**
   ```bash
   mkdir -p your-env/.claude/commands
   ```

2. **Organize commands by category:**
   ```
   your-env/.claude/commands/
   ├── dev/          # Development commands
   ├── test/         # Testing commands
   ├── security/     # Security commands
   └── ...
   ```

3. **Follow command format:**
   ```markdown
   ---
   description: Brief description
   ---

   # Command Name

   Description

   ## Instructions

   1. **Step 1**
      - Instruction
      - Instruction

   2. **Step 2**
      - Instruction
   ```

4. **Test thoroughly** in real projects

5. **Document** in README

## 📈 Roadmap

- [x] Java/Spring Boot environment (41 commands)
- [ ] Python environment (Django, Flask, FastAPI)
- [ ] JavaScript environment (Node.js, React, Vue.js)
- [ ] TypeScript environment (Angular, NestJS)
- [ ] Go environment
- [ ] Rust environment
- [ ] Docker/DevOps commands (cross-environment)

## 💡 Philosophy

**Instruction-based, not code-heavy:**
- Clear, actionable steps
- Systematic approaches
- Easy to follow and adapt
- Focus on WHAT to do, not overwhelming HOW

**Environment-specific:**
- Commands tailored to specific tech stacks
- Best practices for each environment
- Technology-specific tools and patterns

**Reusable:**
- Copy once, use in any project
- No configuration needed
- Instant access to all commands

## 📄 License

MIT License - Use freely in your projects.

## 🙏 Acknowledgments

Built with [Claude Code](https://claude.com/claude-code) by Anthropic.

---

**Current Environments**: 1 (Java)
**Total Commands**: 41
**Last Updated**: 2025-01-03
**Version**: 1.0.0

🤖 Generated with Claude Code

Co-Authored-By: Claude <noreply@anthropic.com>
