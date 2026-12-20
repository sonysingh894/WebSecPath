# WebSecPath: Web Application VAPT & Attack-Path Analysis

A hands-on web application penetration test performed against OWASP Juice
Shop (a deliberately vulnerable training application), covering
reconnaissance, vulnerability discovery, validation, and attack-path
chaining, with a full professional report.

## What I Did

- Performed reconnaissance and enumeration using **Nmap** and **Gobuster**
- Discovered and validated 6 vulnerabilities using **Burp Suite**
- Chained 4 individually moderate/low findings into a single high-impact
  **attack path**, showing how an unauthenticated attacker could reach
  account compromise
- Risk-rated each finding and documented remediation recommendations
- Produced a full VAPT report, following the structure of a real
  professional penetration test

## Key Finding: Attack Path Analysis

The most significant result of this assessment wasn't any single bug,
it was that an attacker could chain 4 separate weaknesses together for
far greater impact than any one of them alone:

**Recon (robots.txt) → Exposed FTP files → Framework fingerprinting
(verbose errors) → DOM-based XSS steals a victim's session token →
IDOR exposes any user's private data**

![Attack Path Diagram](evidence/attack-path-diagram.png)

Full narrative: [`docs/attack-path-analysis.md`](docs/attack-path-analysis.md)

## Findings Summary

| # | Finding | Severity |
|---|---|---|
| 1 | DOM-based XSS via search parameter | High |
| 2 | IDOR on basket endpoint | High |
| 3 | JWT payload exposes password hash | Medium |
| 4 | Open FTP directory with confidential files | Medium |
| 5 | Verbose error disclosure on /api | Low |
| 6 | Stored XSS (product reviews) | Informational — tested, not vulnerable |

## Full Documentation

- [Scope & Rules of Engagement](docs/scope.md)
- [Attack Surface Map](docs/attack-surface.md)
- [Attack Path Analysis](docs/attack-path-analysis.md)
- [Full VAPT Report (PDF)](docs/VAPT-Report.pdf)

## Tools Used

Nmap, Gobuster, Burp Suite (Proxy, Repeater, Decoder), Docker, Kali Linux

## Environment & Ethics

All testing was performed against a self-hosted copy of OWASP Juice Shop
(an intentionally vulnerable application built for security training)
running in an isolated VirtualBox VM, bound to localhost only. No
external systems, networks, or commercial applications were tested, in
line with the documented [scope and rules of engagement](docs/scope.md).

## About Me

Final-year Computer Science Engineering student, completed a 3-month
cybersecurity training program, and built this project to apply VAPT
fundamentals hands-on. 
