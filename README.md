# Claude Command Suite for Java

A comprehensive collection of Claude Code commands for professional Java/Spring Boot development, organized by environment and functionality.

## 📚 Overview

This repository contains **41 specialized commands** designed to streamline Java development workflows through Claude Code. Each command provides structured, instruction-based guidance for common development tasks, from code review to security scanning, performance optimization to automated git workflows.

## 🗂️ Repository Structure

```
java/.claude/commands/
├── dev/          # Development & Code Quality (11 commands)
├── test/         # Testing & Coverage (6 commands)
├── security/     # Security Analysis (7 commands)
├── perf/         # Performance Optimization (6 commands)
├── docs/         # Documentation (5 commands)
├── git/          # Git Workflow (5 commands)
└── help/         # AI Assistance (1 command)
```

### 🌍 Environment-Based Organization

Commands are organized by programming environment at the root level:
- **`java/`** - Java/Spring Boot specific commands
- *(Future)* `python/`, `javascript/`, `go/`, etc.

This structure allows easy expansion to other programming environments while keeping commands logically separated.

## 🛠️ Command Categories

### DEV - Development & Code Quality (11 commands)

| Command | Description |
|---------|-------------|
| `code-review` | Comprehensive code review (SOLID, DRY, clean code principles) |
| `debug-error` | Debug and diagnose errors with systematic approach |
| `explain-code` | Explain complex code sections and algorithms |
| `fix-issue` | Fix bugs with guided, step-by-step solutions |
| `refactor-suggest` | Identify refactoring opportunities |
| `smell-detect` | Detect code smells and anti-patterns |
| `cleanup-code` | Automated cleanup (imports, variables, SonarQube issues) |
| `modernize-java` | Upgrade to modern Java features (Records, Pattern Matching) |
| `dependency-analyze` | Analyze and optimize Maven/Gradle dependencies |
| `exception-review` | Review exception handling practices |
| `spring-boot-review` | Spring Boot specific best practices |

### TEST - Testing & Coverage (6 commands)

| Command | Description |
|---------|-------------|
| `write-test` | Write comprehensive JUnit/Mockito tests |
| `test-review` | Review test quality and coverage |
| `coverage-improve` | Suggest tests for uncovered code paths |
| `integration-test-gen` | Generate Spring Boot integration tests |
| `test-data-builder` | Create test data builders and fixtures |
| `mutation-test` | Setup and analyze mutation testing (PIT) |

### SECURITY - Security Analysis (7 commands)

| Command | Description |
|---------|-------------|
| `security-scan` | Comprehensive security vulnerability scan |
| `owasp-check` | Check against OWASP Top 10 vulnerabilities |
| `dependency-vuln` | Scan dependencies for CVEs |
| `sql-injection-check` | Detect SQL injection vulnerabilities |
| `auth-review` | Review authentication/authorization |
| `secrets-detect` | Find hardcoded secrets and credentials |
| `security-headers` | Configure HTTP security headers |

### PERF - Performance Optimization (6 commands)

| Command | Description |
|---------|-------------|
| `perf-analyze` | Analyze performance bottlenecks |
| `db-optimize` | Optimize database queries and schema |
| `cache-suggest` | Suggest caching strategies |
| `memory-analyze` | Memory leak and optimization analysis |
| `async-opportunities` | Find async/parallel processing opportunities |
| `startup-optimize` | Optimize Spring Boot startup time |

### DOCS - Documentation (5 commands)

| Command | Description |
|---------|-------------|
| `javadoc-generate` | Generate comprehensive JavaDoc |
| `api-docs` | Create OpenAPI/Swagger documentation |
| `readme-generate` | Generate comprehensive README |
| `architecture-doc` | Document architecture and design decisions |
| `code-explain` | Explain complex code sections |

### GIT - Git Workflow (5 commands)

| Command | Description |
|---------|-------------|
| `clean-commit` | Create clean commits with detailed messages |
| `feature-worktree` | **Complete feature workflow** (plan → code → test → commit → PR) |
| `worktree-helper` | Manage git worktrees for parallel development |
| `interactive-rebase` | Clean up commit history before merging |
| `sync-branch` | Sync feature branch with main |

### HELP - AI Assistance (1 command)

| Command | Description |
|---------|-------------|
| `to-gpt` | Generate structured prompt for advanced AI models |

## 🚀 Usage

### Basic Command Execution

In Claude Code, use commands with a forward slash:

```bash
/code-review          # Review current code
/write-test           # Generate tests for selected code
/security-scan        # Scan for security vulnerabilities
/clean-commit         # Create a clean commit
```

### Command with Arguments

Some commands accept arguments:

```bash
/feature-worktree #123                          # Create feature from GitHub issue
/feature-worktree docs/feature-spec.md          # Create feature from spec file
/to-gpt "NullPointerException in UserService"   # Get help with error
```

## 🌟 Featured Command: feature-worktree

The **`feature-worktree`** command is a complete automated workflow for developing features in isolation:

### What it does:
1. **Fetches requirements** from GitHub/GitLab issue or spec file
2. **Creates isolated worktree** for development
3. **Plans implementation** by analyzing codebase
4. **Implements feature** step-by-step with tests
5. **Runs quality checks** (build, tests, security)
6. **Creates clean commit** with detailed message
7. **Opens Pull/Merge Request** automatically

### Example:

```bash
# From GitHub issue
/feature-worktree #123

# From spec file
/feature-worktree specs/user-authentication.md

# From GitLab issue
/feature-worktree !45
```

This single command handles the entire feature lifecycle from requirements to PR!

## 📋 Command Format

All commands follow a consistent instruction-based format:

```markdown
---
description: Brief command description
---

# Command Name

One-line description of what the command does.

## Arguments (if applicable)

**$ARGUMENTS** - Description of arguments

## Instructions

Follow this systematic approach:

1. **Step Name**
   - Instruction point
   - Instruction point

2. **Next Step**
   - Instruction point
   - Instruction point
```

This format ensures:
- ✅ Clear, actionable guidance
- ✅ Systematic approach
- ✅ No overwhelming code examples
- ✅ Easy to follow and adapt

## 🔧 Requirements

- **Claude Code** - AI-powered CLI for software development
- **Java 17+** (for Java-specific commands)
- **Maven or Gradle** (for build commands)
- **Git** (for version control commands)
- **GitHub CLI (`gh`)** or **GitLab CLI (`glab`)** (for PR/MR creation)

## 📦 Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/Claude-Command-Suite-For-Java.git
```

2. Navigate to the Java environment:
```bash
cd Claude-Command-Suite-For-Java/java
```

3. Commands in `.claude/commands/` are automatically available in Claude Code

## 🎯 Use Cases

### Daily Development
- **Morning**: `/sync-branch` to update with main
- **Coding**: `/code-review`, `/smell-detect`, `/refactor-suggest`
- **Testing**: `/write-test`, `/coverage-improve`
- **Commit**: `/clean-commit` for professional commits

### Feature Development
- **Start**: `/feature-worktree #123` (automated workflow)
- **Debug**: `/debug-error`, `/explain-code`
- **Quality**: `/cleanup-code`, `/modernize-java`
- **Finish**: Auto-creates PR with comprehensive description

### Security & Performance
- **Security**: `/security-scan`, `/owasp-check`, `/secrets-detect`
- **Performance**: `/perf-analyze`, `/db-optimize`, `/cache-suggest`
- **Dependencies**: `/dependency-analyze`, `/dependency-vuln`

### Documentation
- **Code docs**: `/javadoc-generate`
- **API docs**: `/api-docs`
- **Project docs**: `/readme-generate`, `/architecture-doc`

## 🤝 Contributing

This is a personal command suite, but suggestions are welcome! To add new commands:

1. Follow the existing command format
2. Place in appropriate category
3. Keep instructions clear and actionable
4. Test thoroughly before committing

## 📈 Future Environments

Planned expansions:
- `python/.claude/commands/` - Python/Django/Flask commands
- `javascript/.claude/commands/` - JS/Node/React commands
- `go/.claude/commands/` - Go-specific commands
- `rust/.claude/commands/` - Rust development commands

## 📄 License

MIT License - Feel free to use and adapt for your own projects.

## 🙏 Acknowledgments

Built with [Claude Code](https://claude.com/claude-code) by Anthropic.

---

**Total Commands**: 41
**Last Updated**: 2025-01-03
**Version**: 1.0.0

🤖 Generated with Claude Code

Co-Authored-By: Claude <noreply@anthropic.com>
