---
description: Scan dependencies for known security vulnerabilities (CVEs)
---

# Dependency Vulnerability Scan Command

Scan project dependencies for known vulnerabilities and security issues.

## Instructions

Follow this systematic approach:

1. **Set Up Vulnerability Scanning**
   - Configure OWASP Dependency-Check plugin for Maven or Gradle
   - Set up Snyk CLI or plugin for continuous scanning
   - Enable GitHub Dependabot with dependabot.yml configuration
   - Configure failBuildOnCVSS threshold (typically 7.0 for high severity)

2. **Run Vulnerability Scans**
   - Execute OWASP Dependency-Check to generate vulnerability report
   - Run Snyk test to identify vulnerabilities with fix recommendations
   - Review Dependabot pull requests for security updates
   - Check Maven versions plugin for available updates

3. **Analyze Vulnerability Reports**
   - Review CVE IDs and CVSS scores for each vulnerability
   - Understand severity levels: Critical (9.0-10.0), High (7.0-8.9), Medium (4.0-6.9), Low (0.1-3.9)
   - Check which dependencies are affected (direct or transitive)
   - Identify fixed versions available

4. **Check Common Vulnerabilities**
   - Verify no Log4Shell vulnerability (Log4j < 2.17.1)
   - Check for Spring4Shell (Spring < 5.3.18 or 5.2.20)
   - Find Jackson deserialization vulnerabilities
   - Identify any other high-profile CVEs

5. **Prioritize Remediation**
   - Critical vulnerabilities: immediate patching and emergency deployment
   - High vulnerabilities: patch within 7 days, deploy in next sprint
   - Medium/Low vulnerabilities: include in regular updates, may suppress with justification

6. **Apply Remediation Strategies**
   - Update dependency to fixed version directly
   - Exclude vulnerable transitive dependency and add fixed version explicitly
   - Replace vulnerable library with secure alternative
   - Apply temporary workaround if no fix available (with justification)

7. **Configure Suppressions**
   - Create dependency-check-suppressions.xml for false positives
   - Document reason for each suppression
   - Set expiration dates for temporary suppressions
   - Limit suppressions to test-only dependencies where appropriate

8. **Integrate with CI/CD**
   - Add vulnerability scanning to CI pipeline
   - Configure build to fail on high/critical vulnerabilities
   - Upload reports as artifacts
   - Set up email alerts for security team
   - Enable automated scanning on schedule (daily or weekly)

9. **Implement Best Practices**
   - Keep dependencies updated regularly (weekly or monthly check)
   - Use dependency management (BOM) for consistent versions
   - Minimize dependencies (only include necessary ones)
   - Pin versions to avoid unexpected updates
   - Subscribe to security advisories for major dependencies

10. **Generate Vulnerability Report**
    - Provide summary: total dependencies scanned, vulnerabilities by severity
    - List critical vulnerabilities requiring immediate action with: CVE ID, affected dependency, CVSS score, description, impact, fixed version, remediation command
    - Show remediation steps with Maven/Gradle commands or pom.xml/build.gradle changes
    - Recommend suppressions for false positives with justification
    - Create prioritized action plan: immediate (critical/high), planned (medium), monitoring (low)