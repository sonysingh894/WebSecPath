Check CORS wildcard, X-Recruiting header, missing security headers (CSP, HSTS)

## Added Day 2: candidates to test on Days 3-4
- Search input reflected on page: test for XSS
- /ftp directory listing: check which files are downloadable (kdbx, .bak, .pyc)
- Complaint form file upload: test for unrestricted file upload
- Weak password policy and security-question recovery
- Verbose 500 error pages (stack trace, file paths)
- Unauthenticated /rest/admin/application-version (version disclosure)
- CORS wildcard with PUT/PATCH/DELETE allowed
- Missing CSP, HSTS, Referrer-Policy headers
- Basket and order endpoints: check access control (IDOR) with Burp
- Login form: test for SQL injection

## Day 3 shortlist (confirmed via Burp)
1. JWT payload exposes password hash (Base64-decoded, not encrypted)
2. Unescaped HTML in product description JSON (Apple Pomace item) - stored XSS lead
3. Search input reflected on page - reflected XSS lead
4. Basket accessed via sequential ID /rest/basket/6 - IDOR candidate
5. Verbose /api error page - information disclosure
6. Open /ftp listing with sensitive file names - to test actual access on Day 4

## Day 4 validation notes
- Candidate 2 (stored XSS via product review): TESTED, NOT VULNERABLE. 
  Payload <img src=x onerror=alert(...)> displayed as escaped plain text. 
  Review input is properly sanitized.
