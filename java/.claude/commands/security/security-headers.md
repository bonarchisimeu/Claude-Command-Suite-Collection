---
description: Review and configure HTTP security headers
---

# Security Headers Command

Review and configure HTTP security headers for web application protection.

## Instructions

Follow this systematic approach:

1. **Configure Strict-Transport-Security (HSTS)**
   - Add header: Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
   - Enforce HTTPS for all requests (minimum 1 year)
   - Include subdomains in HSTS policy
   - Consider HSTS preload list submission for maximum protection

2. **Set X-Content-Type-Options**
   - Add header: X-Content-Type-Options: nosniff
   - Prevent MIME type sniffing
   - Protect against drive-by download attacks
   - Ensure content-type is correctly set on all responses

3. **Configure X-Frame-Options**
   - Add header: X-Frame-Options: DENY or SAMEORIGIN
   - Prevent clickjacking attacks
   - Use DENY to disallow all framing
   - Use SAMEORIGIN if framing within same origin is needed
   - Consider Content-Security-Policy frame-ancestors as modern alternative

4. **Enable X-XSS-Protection**
   - Add header: X-XSS-Protection: 1; mode=block
   - Enable browser XSS filtering
   - Use mode=block to prevent rendering if XSS detected
   - Note: Primarily for older browsers, CSP is preferred

5. **Implement Content-Security-Policy**
   - Start with restrictive policy: default-src 'self'
   - Allow specific sources for scripts: script-src 'self' trusted-cdn.com
   - Restrict object sources: object-src 'none'
   - Control frame ancestors: frame-ancestors 'none' or 'self'
   - Enable reporting: report-uri /csp-report-endpoint
   - Use nonce or hash for inline scripts if needed

6. **Set Referrer-Policy**
   - Add header: Referrer-Policy: strict-origin-when-cross-origin
   - Control referrer information sent with requests
   - Prevent leaking sensitive URLs to third parties
   - Use strict-origin-when-cross-origin for balance of security and functionality

7. **Configure Permissions-Policy**
   - Add header: Permissions-Policy: geolocation=(), microphone=(), camera=()
   - Disable unnecessary browser features
   - Prevent third-party access to sensitive APIs
   - Customize based on application needs

8. **Set Cache-Control for Sensitive Pages**
   - Add header: Cache-Control: no-store, no-cache, must-revalidate
   - Prevent caching of sensitive information
   - Apply to authentication pages, user profile pages, payment forms
   - Include Pragma: no-cache for HTTP/1.0 compatibility

9. **Configure CORS Headers Securely**
   - Avoid Access-Control-Allow-Origin: * in production
   - Whitelist specific origins: Access-Control-Allow-Origin: https://trusted-domain.com
   - Set Access-Control-Allow-Credentials: true only if needed
   - Restrict Access-Control-Allow-Methods to necessary HTTP methods
   - Limit Access-Control-Allow-Headers to required headers

10. **Implement in Spring Boot**
    - Configure headers in SecurityFilterChain bean
    - Use http.headers() for header configuration
    - Set headers in @Bean SecurityFilterChain method
    - Test headers using browser developer tools or curl
    - Verify headers in production deployment

11. **Generate Security Headers Report**
    - List current headers with values
    - Identify missing security headers
    - Flag misconfigured headers (e.g., overly permissive CORS)
    - Provide Spring Boot configuration examples for each header
    - Include testing instructions (curl commands, online tools like securityheaders.com)
    - Recommend header values based on application type
    - Create priority list: critical (HSTS, CSP), high (X-Frame-Options, X-Content-Type-Options), medium (Referrer-Policy, Permissions-Policy)