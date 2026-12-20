# Attack Path Analysis: WebSecPath (OWASP Juice Shop)

This document chains individually confirmed findings into a single attack
narrative, showing how an attacker could combine lower-severity issues to
reach a higher-impact outcome than any single finding suggests on its own.

See diagram: `../evidence/attack-path-diagram.png`

## Step 1: Reconnaissance reveals a hidden path
An attacker requests `/robots.txt`, a file site owners use to tell search
engines which paths not to crawl. Here it explicitly lists `/ftp` as
disallowed. Ironically, this tells the attacker exactly where to look,
since robots.txt is not an access control, it is only a polite request
to well-behaved crawlers.

## Step 2: Unauthenticated access exposes sensitive files
The attacker browses to `/ftp` directly. No login is required. The
directory listing reveals several files, including `incident-support.kdbx`
(a password database) and `acquisitions.md`, a document explicitly marked
"CONFIDENTIAL! Do not distribute!". A file-extension filter blocks most
non-.md/.pdf files, but the .kdbx file was still retrievable, showing the
filter is inconsistently enforced. The attacker now holds material that
could support credential attacks or social engineering.

## Step 3: Information disclosure aids further attack planning
Requesting `/api` returns a verbose 500 error page revealing the exact
backend framework and version (Express ^4.22.1) along with internal file
paths. This does not grant access by itself, but it lets the attacker
check for known vulnerabilities tied to that specific version and
understand the application's internal structure, informing which attacks
to try next.

## Step 4: Client-side exploitation enables session theft
The application's search feature is vulnerable to DOM-based XSS: a
crafted URL (e.g. shared via email, chat, or a malicious link) executes
attacker-controlled JavaScript in the victim's browser when they click
it, because the frontend reads the search term from the URL and inserts
it into the page without sanitization. If a logged-in victim clicks such
a link, the attacker's script could extract and exfiltrate the victim's
JWT authentication token, which the application stores accessibly in the
browser.

## Step 5: Broken access control turns one stolen token into many
Two further weaknesses compound the impact of a stolen token:
- The JWT's payload is only Base64-encoded, not encrypted, so decoding it
  directly reveals the victim's password hash.
- The basket endpoint (`/rest/basket/<id>`) does not verify that the
  requested basket belongs to the authenticated user. With any valid
  token (the victim's stolen one, or even the attacker's own), simply
  changing the numeric ID in the URL returns another user's basket
  contents in full.

## Overall impact
Individually, these findings range from low to medium severity. Chained
together, an attacker who starts with zero credentials can: discover
sensitive files, fingerprint the backend, compromise a victim's session
via a single clicked link, extract that victim's password hash, and
enumerate other users' private basket data, all without ever needing
valid login credentials of their own.

## Remediation recommendations
1. Remove or properly restrict the `/ftp` route; it should require
   authentication and least-privilege access, or be removed entirely in
   production.
2. Return generic error messages to clients; log detailed stack traces
   server-side only.
3. Sanitize and encode all user-controllable data before it is inserted
   into the DOM (use safe APIs like `textContent` instead of `innerHTML`,
   or a trusted sanitization library).
4. Do not store sensitive data (such as password hashes) inside JWT
   payloads; keep tokens minimal (e.g., user ID and role only).
5. Enforce object-level authorization on every request: verify the
   authenticated user owns the requested resource (basket, order, etc.)
   before returning data, rather than trusting client-supplied IDs.
