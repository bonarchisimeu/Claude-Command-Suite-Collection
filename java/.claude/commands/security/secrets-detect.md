---
description: Detect hardcoded secrets, API keys, and credentials in code
---

# Secrets Detect Command

Detect hardcoded secrets, API keys, passwords, and credentials in code and configuration.

## Instructions

Follow this systematic approach:

1. **Scan for Hardcoded Passwords**
   - Find strings like "password", "pwd", "passwd" assigned to variables
   - Detect password patterns (combinations of letters, numbers, special characters)
   - Locate default passwords (admin, password123, root)
   - Check for passwords in test code that might leak to production

2. **Detect API Keys and Tokens**
   - Find AWS access keys (AKIA followed by 16 characters)
   - Locate Google API keys (AIza followed by 35 characters)
   - Detect GitHub tokens (ghp_, gho_, ghs_, ghr_ prefixes)
   - Identify Stripe API keys (sk_live_, pk_live_)
   - Find JWT tokens in code

3. **Check Database Credentials**
   - Find JDBC connection strings with embedded credentials
   - Locate database passwords in application.properties or application.yml
   - Detect MongoDB connection strings with credentials
   - Check for Redis passwords in configuration

4. **Identify Encryption Keys**
   - Find hardcoded AES, RSA, or other encryption keys
   - Detect initialization vectors (IVs) hardcoded in code
   - Locate salts for password hashing
   - Check for private keys embedded in code

5. **Review Configuration Files**
   - Scan application.properties and application.yml for secrets
   - Check environment-specific config files (application-prod.yml)
   - Review .env files that might be committed
   - Examine XML configuration for credentials

6. **Check Code Comments and Documentation**
   - Find secrets in commented code
   - Detect credentials in TODO or FIXME comments
   - Check documentation files for example credentials that are real
   - Scan README files for exposed secrets

7. **Review Version Control History**
   - Check git history for previously committed secrets
   - Use git-secrets or similar tools to scan commit history
   - Identify files that should be in .gitignore but aren't
   - Review .gitignore for proper secret file exclusions

8. **Verify Proper Secret Management**
   - Ensure environment variables are used for secrets
   - Check Spring @Value or @ConfigurationProperties load from environment
   - Verify secrets management service is used (AWS Secrets Manager, HashiCorp Vault)
   - Confirm secrets are not in Docker images or containers

9. **Check for Secret Patterns**
   - Detect generic secret patterns (32+ character random strings)
   - Find base64-encoded credentials
   - Identify OAuth client secrets
   - Locate webhook signing secrets

10. **Generate Secrets Detection Report**
    - For each finding: type (password, API key, database credential, etc.), location, actual value (truncated), severity, remediation
    - Categorize by: immediate action required (production secrets), high priority (development/test secrets in production code), low priority (test-only code)
    - Provide remediation steps: move to environment variables, use secrets manager, rotate compromised secrets
    - Recommend tools: git-secrets, truffleHog, detect-secrets for continuous monitoring
    - Create .gitignore recommendations to prevent future commits
    - Include instructions for removing secrets from git history if needed