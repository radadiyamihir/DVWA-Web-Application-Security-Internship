# DVWA Web Application Security Internship

A local-lab web application security practical using Damn Vulnerable Web Application (DVWA) on Kali Linux.

## Student and lab
- Student: Mihir Radadiya
- Program: BCA
- Target: `http://127.0.0.1/DVWA/` (localhost only)
- Environment observed: Kali Linux, Apache 2.4.72, PHP 8.4.28, MariaDB 11.8.9
- Tools: Nmap, WhatWeb, Nikto, curl, Firefox Developer Tools

## Documentation
- [Project report](docs/PROJECT-REPORT.md)
- [Lab setup](docs/LAB-SETUP.md)
- [Practical observations](docs/PRACTICAL-OBSERVATIONS.md)
- [Security recommendations](docs/SECURITY-RECOMMENDATIONS.md)
- [Evidence register](evidence/README.md)

## Observed results and limitations
- SQL Injection: user IDs 1–3 returned records; true/false condition behaviour observed. Basic demonstration only.
- Blind SQL Injection: existing IDs returned “exists”; ID 999 returned “missing”.
- Brute Force: valid local login succeeded; automated brute-force was not demonstrated.
- Command Injection: local ping returned packet statistics; exploit impact was not fully characterized.
- CSRF: page showed “Password Changed”; cross-site request exploitation was not independently verified.
- File Upload: normal image upload succeeded; executable upload not tested.
- File Inclusion: remote URL inclusion unavailable under observed PHP configuration.
- Insecure CAPTCHA: missing reCAPTCHA API key message.
- Reflected/Stored XSS: reflection and comment storage observed; script execution not confirmed.
- DOM XSS: page opened; execution not confirmed.
- CSP Bypass: CSP header inspected; bypass not confirmed.
- JavaScript Attacks: invalid token message; incomplete.
- Weak Session IDs: sequential values observed; predictability not established.
- Authorization Bypass: non-admin request returned a JSON list of user records; sanitize evidence and treat as potential access-control/data-exposure issue.
- Open HTTP Redirect: internal quote pages opened; external redirect not confirmed.
- Cryptography: interface opened; complete workflow not verified.
- API Security: Composer-not-run warning; blocked by setup.
- AI Assistant: PHP cURL installed; model request then failed due missing/invalid API authorization.

## Safety and privacy
All testing is limited to the user's own local DVWA instance. Do not expose DVWA to the public internet. Never commit passwords, PHP session cookies, API keys, tokens, or personal data. Inspect and redact screenshots before publishing.

## Accuracy
An interface loading or a normal form response is not proof of a successful exploit. Incomplete and configuration-blocked tests are explicitly labelled as such.
