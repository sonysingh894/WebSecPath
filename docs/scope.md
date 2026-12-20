# WebSecPath: Scope and Rules of Engagement

## 1. Title
WebSecPath: Web Application VAPT and Attack-Path Analysis

## 2. Purpose
Perform a structured vulnerability assessment and penetration test on a
deliberately vulnerable web application. The goal is to identify
vulnerabilities, validate them with evidence, chain them into attack paths,
and document the security impact and remediation recommendations.

## 3. Target
OWASP Juice Shop (version: 20.1.1), running as the Docker container
"juice-shop" on Kali Linux, bound to 127.0.0.1:3000 (localhost only).

## 4. In Scope
- The Juice Shop web application and its REST API at http://127.0.0.1:3000 only.

## 5. Out of Scope
- Windows host machine
- Home network and any other devices on it
- The internet and any external systems
- The Kali OS and Docker host itself (this is an application assessment,
  not an infrastructure test)
- The Metasploitable 2 VM and all other applications (WebGoat, DVWA, etc.)

## 6. Tools
- Nmap: port scanning and service enumeration
- Gobuster: directory and file enumeration
- Burp Suite: traffic interception, request manipulation, vulnerability testing
- Firefox: browser used with Burp proxy

## 7. Methodology
Reconnaissance -> Enumeration -> Vulnerability Discovery -> Validation ->
Attack-Path Analysis -> Reporting

## 8. Rules of Engagement
- Test only the self-hosted lab target that I own and control.
- Never test real systems or commercial applications.
- Take no actions outside the container (for example, no attacking the
  host through the application).
- All testing is performed inside the VirtualBox environment; the Windows
  host is never touched.
- The target is bound to localhost so the vulnerable app is never exposed
  to any network.

---
Author: user | Date: 16 Nov 2026

