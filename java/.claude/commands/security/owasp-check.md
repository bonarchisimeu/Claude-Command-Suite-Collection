---
description: Check application against OWASP Top 10 vulnerabilities
---

# OWASP Check Command

Analyze the application against OWASP Top 10 2021 security risks.

## Instructions

Follow this systematic approach:

1. **A01: Broken Access Control**
   - Check all endpoints require authentication
   - Verify authorization checks before resource access (ownership validation)
   - Find IDOR vulnerabilities (direct object references without checks)
   - Detect path traversal risks
   - Review CORS configuration for overly permissive settings
   - Test privilege escalation possibilities

2. **A02: Cryptographic Failures**
   - Find weak encryption algorithms (DES, RC4, MD5, SHA-1)
   - Detect hardcoded encryption keys or secrets
   - Verify sensitive data transmitted over HTTPS only
   - Check password hashing uses BCrypt or Argon2 with cost factor 12+
   - Ensure TLS/HTTPS is enforced everywhere
   - Verify SecureRandom is used instead of Random for security-critical operations

3. **A03: Injection**
   - Check for SQL injection (string concatenation in queries)
   - Verify parameterized queries or ORM is used
   - Find command injection risks (Runtime.exec, ProcessBuilder with user input)
   - Detect NoSQL injection in MongoDB queries
   - Check for LDAP injection
   - Verify input validation on all user inputs

4. **A04: Insecure Design**
   - Review security requirements exist
   - Check threat modeling has been performed
   - Verify principle of least privilege is applied
   - Ensure defense in depth strategy
   - Validate fail-secure approach (fail closed, not open)
   - Check separation of duties where applicable

5. **A05: Security Misconfiguration**
   - Verify no default credentials exist
   - Check error messages don't leak system information
   - Ensure security headers are configured
   - Verify unnecessary features are disabled (H2 console in production)
   - Check latest security patches are applied
   - Validate stack traces are not exposed in production

6. **A06: Vulnerable and Outdated Components**
   - Run dependency vulnerability scans (OWASP Dependency-Check, Snyk)
   - Check all dependencies are up to date
   - Verify no known CVEs in dependencies
   - Ensure unused dependencies are removed
   - Validate regular security scanning is performed

7. **A07: Identification and Authentication Failures**
   - Verify strong password policy (8+ characters, complexity requirements)
   - Check account lockout after failed login attempts
   - Ensure session fixation protection (newSession on login)
   - Verify secure session management (HttpOnly, Secure flags)
   - Check credentials are never in URLs
   - Validate MFA for sensitive operations
   - Ensure session IDs are cryptographically random

8. **A08: Software and Data Integrity Failures**
   - Check for insecure deserialization vulnerabilities
   - Verify CI/CD has security checks
   - Ensure code/artifacts are signed
   - Validate auto-updates verify signatures
   - Check dependency integrity (checksums, signatures)

9. **A09: Security Logging and Monitoring Failures**
   - Verify security events are logged (login attempts, access denials, privileged operations)
   - Check suspicious patterns trigger alerts (brute force, privilege escalation)
   - Ensure sensitive data is never logged (passwords, tokens)
   - Validate log retention meets compliance requirements
   - Check centralized logging and monitoring exists

10. **A10: Server-Side Request Forgery (SSRF)**
    - Find user-controllable URLs in HTTP requests
    - Verify URL validation and host whitelisting
    - Check HTTPS is enforced for external requests
    - Ensure internal IP addresses are blocked
    - Validate network segmentation prevents internal access

11. **Generate OWASP Compliance Report**
    - For each OWASP category: risk level, findings, locations, vulnerable code, impact, remediation with examples, verification steps
    - Prioritize critical and high findings for immediate remediation
    - Provide checklist of all OWASP Top 10 items with pass/fail status
    - Include references to OWASP and CWE documentation