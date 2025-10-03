---
description: Review authentication and authorization implementation
---

# Auth Review Command

Review authentication and authorization implementation for security best practices.

## Instructions

Follow this systematic approach:

1. **Review Authentication Configuration**
   - Verify Spring Security is properly configured with SecurityFilterChain
   - Check password encoding uses BCrypt with cost factor 12 or higher
   - Ensure HTTPS is enforced for all endpoints
   - Validate session management is secure (HttpOnly, Secure, SameSite flags)
   - Confirm session fixation protection is enabled

2. **Check Password Security**
   - Verify strong password policy (minimum 8 characters, complexity requirements)
   - Ensure passwords are never logged or exposed in responses
   - Check password reset flow is secure (token-based, time-limited)
   - Validate password history prevents reuse of recent passwords
   - Confirm account lockout after failed login attempts

3. **Review Authentication Endpoints**
   - Check login endpoint validates credentials securely
   - Verify failed login attempts are logged
   - Ensure timing attacks are mitigated (constant-time comparison)
   - Validate logout properly invalidates session
   - Check remember-me functionality is secure if implemented

4. **Validate Authorization Checks**
   - Verify @PreAuthorize or @Secured annotations on sensitive endpoints
   - Check method-level security is enabled (@EnableGlobalMethodSecurity)
   - Ensure authorization checks happen before business logic
   - Validate ownership checks for resource access (IDOR prevention)
   - Confirm proper role hierarchy if roles are hierarchical

5. **Review JWT Implementation (if used)**
   - Check JWT signing algorithm is strong (RS256 or HS256, not none)
   - Verify JWT secret key is long and randomly generated (not hardcoded)
   - Ensure JWT expiration time is reasonable (15-60 minutes for access tokens)
   - Validate refresh token mechanism is secure
   - Check JWT validation includes signature, expiration, and issuer

6. **Check Multi-Factor Authentication**
   - Verify MFA is available for sensitive operations
   - Check TOTP or SMS-based verification implementation
   - Ensure MFA bypass is not possible
   - Validate backup codes are securely generated and stored

7. **Review Session Management**
   - Check session timeout is appropriate (15-30 minutes of inactivity)
   - Verify maximum concurrent sessions per user is limited
   - Ensure session IDs are cryptographically random
   - Validate session data doesn't contain sensitive information
   - Confirm sessions are invalidated on logout

8. **Validate OAuth2/OpenID Connect (if used)**
   - Check OAuth2 flow is implemented correctly (authorization code flow preferred)
   - Verify state parameter is used to prevent CSRF
   - Ensure PKCE is implemented for public clients
   - Validate redirect URIs are whitelisted
   - Check token storage is secure

9. **Review Authorization Model**
   - Verify principle of least privilege (users only have necessary permissions)
   - Check default deny (whitelist approach, not blacklist)
   - Ensure horizontal privilege escalation is prevented (user can't access other users' data)
   - Validate vertical privilege escalation is prevented (user can't elevate to admin)
   - Confirm admin functions require admin role

10. **Generate Authentication Security Report**
    - For each finding: category (password, session, JWT, OAuth, authorization), location, issue, security risk, fix recommendation, priority
    - Create checklist: BCrypt password encoding, HTTPS enforcement, session security, authorization checks, IDOR prevention, MFA availability
    - Prioritize by risk: critical (no authentication, weak passwords), high (missing authorization), medium (session issues)
    - Provide remediation examples for each vulnerability