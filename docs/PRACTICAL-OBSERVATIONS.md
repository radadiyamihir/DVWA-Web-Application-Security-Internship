# Practical Observations

## Reconnaissance
- Nmap identified Apache on TCP/80 and MariaDB on TCP/3306 on localhost.
- A PostgreSQL service was also seen on TCP/5432 during a local scan.
- WhatWeb identified Apache/Linux/PHP-related technology information.
- Nikto reported web-server observations, including a missing X-Content-Type-Options header. Validate scanner findings manually.

## DVWA module notes

### SQL Injection
IDs 1, 2, and 3 returned user records. A true condition returned a record while a false condition returned no result. This demonstrates unsafe query behaviour in the training module, but does not quantify the full impact.

### Blind SQL Injection
IDs 1 and 2 were reported as present, while ID 999 was reported as missing. This is consistent with a boolean response oracle.

### Brute Force
A valid local login displayed a welcome message. No automated password-guessing run was performed.

### Command Injection
The local ping form returned packet statistics for 127.0.0.1. No claim is made about broader command execution beyond the observed page behaviour.

### CSRF
The page displayed “Password Changed” after submission. A separate cross-origin request was not used to verify CSRF exploitability.

### File Upload
A normal image file was accepted. No executable payload or server-side code execution was tested.

### File Inclusion
The observed PHP configuration had remote URL inclusion disabled. Remote file inclusion was therefore unavailable in this setup.

### Insecure CAPTCHA
The page reported that the reCAPTCHA API key was missing from configuration. The feature could not be fully tested.

### Reflected and Stored XSS
A supplied name was reflected in the greeting. A guestbook comment was stored and displayed. Script execution was not confirmed in the recorded evidence.

### Weak Session IDs
Counter-like values were observed. A small sequence alone does not establish that session identifiers are predictable or exploitable.

### DOM XSS, CSP Bypass, JavaScript, Open Redirect, Cryptography, API Security, AI Assistant
These modules were opened or inspected, but the available observations do not establish successful exploitation. API Security showed a Composer setup warning. AI Assistant showed an API authorization/configuration error after the PHP cURL prerequisite was addressed.

### Authorization Bypass
A non-admin request to a local user-data endpoint returned a JSON list containing multiple user records. This is a potential authorization/data-exposure issue. Retest only in the local lab, preserve the request/response securely, and redact all user data before sharing.

## Evidence status
See [Evidence Register](../evidence/README.md). Add actual screenshots only after reviewing them for secrets and personal data.
