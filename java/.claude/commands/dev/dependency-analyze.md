---
description: Analyze and optimize Maven/Gradle dependencies
---

# Dependency Analyze Command

Analyze project dependencies to identify issues, optimize, and improve maintainability.

## Instructions

Follow this systematic approach:

1. **Detect Dependency Issues**
   - Identify unused dependencies (declared but never imported in code)
   - Find duplicate dependencies (same library with different versions)
   - Locate outdated dependencies with newer versions available
   - Detect vulnerable dependencies with known CVEs
   - Check for scope mismatches (test dependencies in main code)

2. **Analyze Dependency Structure**
   - Review dependency tree for deep transitive dependencies
   - Identify conflicting versions in transitive dependencies
   - Find unexpected dependencies brought in transitively
   - Check if dependency management (BOM) is properly used

3. **Optimize Scopes**
   - Verify compile/implementation for compile and runtime needs
   - Check provided/compileOnly for container-provided dependencies
   - Confirm runtime/runtimeOnly for runtime-only needs (JDBC drivers)
   - Validate test/testImplementation for test dependencies only

4. **Review Spring Boot Dependencies**
   - Identify opportunities to consolidate with Spring Boot starters
   - Verify Spring Boot BOM is used for version management
   - Check that starters are preferred over individual Spring dependencies
   - Ensure proper use of spring-boot-starter-parent or BOM import

5. **Manage Transitive Dependencies**
   - Recommend exclusions for unnecessary transitive dependencies
   - Suggest forcing specific versions when conflicts occur
   - Identify opportunities to reduce dependency tree depth

6. **Check Security**
   - Run vulnerability scanning (OWASP Dependency-Check, Snyk)
   - Prioritize security updates: patch versions immediately, minor versions after testing, major versions with evaluation
   - Identify dependencies with known security advisories

7. **Recommend Optimizations**
   - Suggest removing unused dependencies
   - Recommend lightweight alternatives to heavy libraries
   - Propose version property extraction for consistent versioning
   - Identify candidates for repository manager usage (Nexus, Artifactory)

8. **Generate Report**
   - List issues found: unused dependencies, outdated versions, vulnerabilities, scope problems, duplicates
   - Provide optimization opportunities: starters to use, dependencies to remove, scopes to fix, versions to align
   - Highlight security concerns with recommended updates
   - Show before/after pom.xml or build.gradle with explanations
   - Create prioritized action items: critical (security), high (unused/scope), medium (outdated), low (optimize structure)