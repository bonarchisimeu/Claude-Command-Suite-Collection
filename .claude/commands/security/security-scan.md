---
description: Comprehensive security vulnerability scan for Java applications
---

# Security Scan Command

Perform a comprehensive security scan to identify vulnerabilities and security risks.

## Instructions

Follow this systematic approach:

1. **Check Input Validation**
   - Detect SQL injection vulnerabilities (string concatenation in queries)
   - Find command injection risks (Runtime.exec with user input)
   - Identify LDAP, XPath, and expression language injection vulnerabilities
   - Verify all user inputs are validated before use

2. **Review Authentication and Authorization**
   - Find endpoints missing authentication checks
   - Identify broken access control (missing ownership verification)
   - Detect weak password policies
   - Check for session management issues
   - Verify authorization checks before resource access
   - Look for privilege escalation opportunities

3. **Detect Sensitive Data Exposure**
   - Find passwords or secrets in logs
   - Identify sensitive data in error messages
   - Check for unencrypted data transmission (missing HTTPS enforcement)
   - Locate hardcoded credentials or API keys in code
   - Find PII (personally identifiable information) in logs

4. **Check XML Security**
   - Detect XXE (XML External Entity) vulnerabilities in XML parsers
   - Verify XML parsers have external entity processing disabled
   - Check DTD processing is disabled where not needed

5. **Review Access Control**
   - Find path traversal vulnerabilities (user input in file paths)
   - Detect IDOR (Insecure Direct Object References) - accessing resources without ownership check
   - Verify CORS configuration is not overly permissive
   - Check directory listing is disabled

6. **Validate Cryptography**
   - Find weak encryption algorithms (DES, RC4, MD5, SHA-1)
   - Detect hardcoded encryption keys
   - Check for use of insecure Random instead of SecureRandom
   - Verify BCrypt or Argon2 is used for password hashing with appropriate cost factor

7. **Check Deserialization**
   - Find dangerous use of ObjectInputStream with untrusted data
   - Detect polymorphic deserialization risks in JSON (Jackson)
   - Verify deserialization is avoided or strictly controlled

8. **Detect SSRF (Server-Side Request Forgery)**
   - Find user-controllable URLs in HTTP requests
   - Verify URL host validation and whitelisting
   - Check for protection against internal IP access

9. **Review Security Headers**
   - Verify X-Content-Type-Options: nosniff is set
   - Check X-Frame-Options: DENY is configured
   - Ensure X-XSS-Protection is enabled
   - Validate Content-Security-Policy is defined
   - Confirm Strict-Transport-Security for HTTPS

10. **Generate Security Report**
    - For each vulnerability: severity (critical/high/medium/low), type, location, vulnerable code, risk description, secure fix, references (CWE/OWASP)
    - Group findings by severity and exploitability
    - Provide immediate remediation steps for critical and high findings
    - Include security checklist results