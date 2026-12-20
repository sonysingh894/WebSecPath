# Attack Surface Map: OWASP Juice Shop (Day 2)

Target: http://127.0.0.1:3000 (Docker container, localhost only)
Date: 8 Dec 2026

## 1. Network and service
| Item | Result |
|---|---|
| Open port | 3000/tcp (only port in scope) |
| Nmap label | `ppp?` (misidentified) |
| Actual service | HTTP web server, Node.js / Express (confirmed from the raw banner and error page) |

Note: Nmap's service guess was wrong, so the banner was verified manually.

## 2. Discovered paths (Gobuster, filtered by response length 9903)
| Path | Status | Notes |
|---|---|---|
| /ftp | 200 | Open directory listing, no authentication |
| /robots.txt | 200 | Disallows /ftp, which advertises it |
| /promotion | 200 | Promotional video page, low risk |
| /video | 200 | Media file, low risk |
| /assets, /media | 301 | Static content folders |
| /api, /rest, /profile | 500 | Path exists, server error returned |

The app returns 200 with the same page for any unknown path (single-page app),
so Gobuster needed `--exclude-length 9903`.

## 3. Exposed files in /ftp
acquisitions.md, announcement_encrypted.md, coupons_2013.md.bak,
eastere.gg, encrypt.pyc, incident-support.kdbx, legal.md,
package-lock.json.bak, package.json.bak, suspicious_errors.yml, quarantine/

Sensitive-looking: incident-support.kdbx (password database), *.bak backups,
encrypt.pyc (compiled code), acquisitions.md (business document).
Not downloaded yet.

## 4. Input points (user-controlled)
| Feature | Fields | Observation |
|---|---|---|
| Search | search text | Input is reflected on the page ("Search Results - apple") |
| Registration | email, password (5-40 chars), repeat password, security question, answer | Weak password policy, security-question recovery |
| Login | email, password | Session shows email after login |
| Customer Feedback | author, comment, rating, CAPTCHA | CAPTCHA is a simple maths question |
| Complaint | customer (prefilled with email), message, invoice file upload | File upload feature |
| Basket / Checkout | checkout button, no coupon field | Basket tied to logged-in user |
| AI Chat | message | Not configured (returns an error), out of scope |

## 5. Information disclosure
- /api error page reveals the framework (Express ^4.22.1), internal file paths
  and the middleware stack.
- Response headers: `Access-Control-Allow-Origin: *`, custom `X-Recruiting`
  header, no Content-Security-Policy, no HSTS.
- CORS preflight allows GET, HEAD, PUT, PATCH, POST, DELETE.

## 6. Authenticated areas (after login)
Orders and Payments, Privacy and Security, Customer Feedback, Complaint,
Photo Wall, Deluxe Membership, About Us.
