# WebSecPath: Web Application VAPT Report

**Target:** OWASP Juice Shop (Docker, localhost:3000)
**Tester:** <your name>
**Date:** 17 December 2026
**Scope:** See `scope.md`

---

## 1. Executive Summary

This assessment identified 5 confirmed security weaknesses in the OWASP
Juice Shop web application, ranging from Low to High severity. Two
findings, a DOM-based Cross-Site Scripting (XSS) vulnerability and an
Insecure Direct Object Reference (IDOR) on the shopping basket endpoint,
were individually rated High severity and, when chained together, allow
an unauthenticated attacker to compromise a victim's session and access
other users' private data. One additional area (product reviews) was
tested for Stored XSS and found to be properly protected.

## 2. Methodology

Testing followed a structured approach: reconnaissance and enumeration
(Nmap, Gobuster), vulnerability discovery and validation using Burp
Suite, attack-path analysis connecting individual findings, and
documentation of impact and remediation. Full methodology and rules of
engagement are documented in `scope.md`.

## 3. Findings Summary

| # | Finding | Severity | Status |
|---|---|---|---|
| 1 | DOM-based XSS via search parameter | High | Confirmed |
| 2 | IDOR on basket endpoint | High | Confirmed |
| 3 | JWT payload exposes password hash | Medium | Confirmed |
| 4 | Open FTP directory with confidential files | Medium | Confirmed |
| 5 | Verbose error disclosure on /api | Low | Confirmed |
| 6 | Stored XSS (product reviews) | Informational | Tested, not vulnerable |

## 4. Detailed Findings

### 4.1 DOM-based XSS via Search Parameter — High

**Description:** The search feature reads the `q` parameter from the URL
and inserts it into the page without sanitization, allowing arbitrary
JavaScript execution in the victim's browser.

**Evidence:** `GET /#/search?q=<iframe src="javascript:alert('xss')">`
triggers script execution (see `evidence/screenshots/xss-search-alert.png`).
A parallel test via Burp Repeater confirmed the vulnerability is purely
client-side: the raw API response contained no reflected input
(`{"data":[]}`), proving the flaw exists in frontend JavaScript, not the
backend.

**Impact:** An attacker can craft a malicious link that, when clicked by
an authenticated victim, executes code capable of exfiltrating the
victim's JWT token (stored in the browser), enabling session hijacking.

**Remediation:** Sanitize and encode all user-controllable data before
inserting it into the DOM. Use safe rendering methods (e.g.,
`textContent`) instead of methods that interpret HTML/JavaScript.

---

### 4.2 Insecure Direct Object Reference (IDOR) on Basket Endpoint — High

**Description:** The endpoint `GET /rest/basket/<id>` returns basket
contents based solely on the ID in the URL, without verifying that the
basket belongs to the authenticated user making the request.

**Evidence:** Logged in as a test account (basket ID 6), changing the
request to `/rest/basket/1` in Burp Repeater returned another user's
full basket contents (see `evidence/idor-basket-evidence.txt` and
`evidence/screenshots/idor-basket-1.png`).

**Impact:** Any registered user can view any other user's private basket
data by iterating IDs, without needing elevated privileges or a stolen
token.

**Remediation:** Enforce object-level authorization: verify the
requested resource's owner matches the authenticated user's ID on every
request, server-side.

---

### 4.3 JWT Payload Exposes Password Hash — Medium

**Description:** The JWT issued at login contains the user's password
hash in its payload. JWTs are signed (integrity-protected) but not
encrypted, so the payload is readable by simply Base64-decoding it.

**Evidence:** Decoding the login token in Burp Decoder revealed
`"password":"<hash>"` in plain JSON (see
`evidence/screenshots/jwt-decoded-password-hash.png`).

**Impact:** Anyone who intercepts or stores the token (proxies, browser
history, logs) can read the password hash without breaking the
signature, increasing exposure if the hash is weak or reused.

**Remediation:** Exclude sensitive fields (passwords, hashes) from JWT
payloads. Include only the minimum data needed (e.g., user ID, role).

---

### 4.4 Open FTP Directory with Confidential Files — Medium

**Description:** The `/ftp` directory is accessible without
authentication and lists files including a password database
(`incident-support.kdbx`) and a document marked confidential
(`acquisitions.md`). A file-extension filter blocks most non-.md/.pdf
files, but was bypassed for the `.kdbx` file.

**Evidence:** See `evidence/ftp-access-evidence.txt` and
`evidence/screenshots/ftp-directory-listing.png`.

**Impact:** Sensitive files are exposed to any unauthenticated visitor,
and the protective filter can be bypassed.

**Remediation:** Require authentication for this directory, or remove it
from production entirely. Fix the extension filter to apply consistently
to all requested files.

---

### 4.5 Verbose Error Disclosure on /api — Low

**Description:** Requesting `/api` returns a 500 error page containing
the full technology stack (Express ^4.22.1), internal file paths, and
call stack.

**Evidence:** See `evidence/verbose-error-evidence.txt` and
`evidence/screenshots/verbose-error-api.png`.

**Impact:** Reveals exact framework version (useful for matching known
CVEs) and internal code structure, aiding further attack planning.

**Remediation:** Return generic error messages to clients; log detailed
errors server-side only.

---

### 4.6 Stored XSS via Product Reviews — Informational (Not Vulnerable)

**Description:** The product review field was tested with the payload
`<img src=x onerror=alert('stored-xss')>`.

**Evidence:** The payload was displayed as escaped plain text, not
executed (see `evidence/screenshots/review-xss-not-vulnerable.png`).

**Conclusion:** This input is properly sanitized before rendering. Noted
for completeness, as validating secure areas is part of a thorough
assessment.

---

## 5. Attack Path Analysis

Findings 4.1 through 4.4 were chained into a single attack narrative
showing cumulative impact greater than any finding alone. See
`attack-path-analysis.md` and `evidence/attack-path-diagram.png` for the
full walkthrough: reconnaissance (robots.txt) leads to sensitive file
exposure (FTP), which combines with framework fingerprinting (verbose
errors) and session theft (XSS) to enable full exploitation of the
basket IDOR against a targeted victim.

## 6. Conclusion

This assessment confirmed 5 vulnerabilities of varying severity in OWASP
Juice Shop, a deliberately vulnerable training application. The most
significant risk arises not from any single finding, but from the
ability to chain them, demonstrating the importance of defense in depth
rather than treating vulnerabilities in isolation.
