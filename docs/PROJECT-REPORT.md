# DVWA Web Application Security Practical Report

## Student details
- Student: Mihir Radadiya
- Course: Bachelor of Computer Applications (BCA)
- Project: Web Application Security Testing with DVWA
- Environment: Kali Linux virtual machine
- Target: Local DVWA instance at `http://127.0.0.1/DVWA/`

## Abstract
This practical studies common web application security weaknesses using DVWA, an intentionally vulnerable training application. Testing was restricted to the local machine. Reconnaissance tools and DVWA modules were used to understand application behaviour, record observations, and identify defensive improvements.

## Objectives
1. Set up an isolated web security lab.
2. Identify the local web stack and exposed services.
3. Explore common vulnerability categories using DVWA.
4. Record evidence without exposing credentials or session secrets.
5. Recommend secure development and deployment practices.

## Environment and tools
Kali Linux, Apache 2.4.72, PHP 8.4.28, MariaDB 11.8.9, Nmap, WhatWeb, Nikto, curl, browser developer tools, and DVWA.

## Reconnaissance observations
- Local target: 127.0.0.1.
- HTTP service: Apache 2.4.72 on TCP/80.
- Database service: MariaDB 11.8.9 observed on TCP/3306.
- A PostgreSQL service was also observed on TCP/5432 during a local scan.
- WhatWeb identified Apache, Linux, and PHP-related technologies.
- Nikto reported missing security headers including X-Content-Type-Options. Scanner output requires manual validation and is not automatically a confirmed exploitable vulnerability.

## Practical observations
| Area | Observation | Assessment |
|---|---|---|
| SQL Injection | IDs 1–3 returned records; true and false conditions differed. | Basic behaviour demonstrated; full impact not assessed. |
| Blind SQL Injection | IDs 1 and 2 existed; ID 999 was missing. | Boolean response behaviour observed. |
| Brute Force | Valid local credentials displayed a welcome message. | Login works; automated brute force not demonstrated. |
| Command Injection | Local ping displayed packet statistics. | Basic command page observed; further impact not established. |
| CSRF | Page displayed “Password Changed”. | State change observed; cross-site exploit not independently verified. |
| File Upload | A normal image upload succeeded. | Upload function observed; executable upload not tested. |
| File Inclusion | Remote inclusion unavailable with observed PHP configuration. | Configuration limitation. |
| Insecure CAPTCHA | Missing reCAPTCHA API key message. | Feature blocked by configuration. |
| Reflected XSS | Input was reflected in greeting output. | Reflection observed; script execution not confirmed. |
| Stored XSS | Guestbook comment was stored and displayed. | Storage observed; script execution not confirmed. |
| DOM XSS | Module page opened. | No confirmed script execution recorded. |
| CSP Bypass | Policy-related page/header inspected. | Bypass not confirmed. |
| JavaScript | Invalid-token response displayed. | Incomplete. |
| Weak Session IDs | Sequential counter values were observed. | Predictability not established. |
| Authorization Bypass | A non-admin request returned a JSON list of user records. | Potential access-control/data-exposure issue; preserve only redacted evidence. |
| Open HTTP Redirect | Internal quote pages opened. | External redirect not confirmed. |
| Cryptography | Encode/decode interface opened. | Complete workflow not verified. |
| API Security | Composer-not-run warning displayed. | Setup blocked. |
| AI Assistant | PHP cURL was installed; request failed due missing/invalid API authorization. | Feature setup blocked. |

## Findings and interpretation
The lab demonstrated a range of application behaviours, but not every module produced a verified exploit. The authorization-bypass observation deserves particular attention because a non-admin request returned multiple user records. The result should be reproduced safely in the local lab and documented with all identifiers and personal data redacted before being treated as a finding.

## Conclusion
The exercise provided hands-on familiarity with reconnaissance, application input handling, authentication, session behaviour, file handling, and access-control concepts. The results highlight the importance of parameterized SQL, contextual output encoding, authorization checks on every request, secure session management, safe file handling, CSRF protections, and secure HTTP headers.

## Scope and ethics
Testing was performed only against the student's local DVWA instance. DVWA is intentionally vulnerable and must not be deployed publicly. This report is educational and is not a certification or a claim that every module was fully exploited.
