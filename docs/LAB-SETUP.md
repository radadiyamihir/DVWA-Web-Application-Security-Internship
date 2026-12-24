# Lab Setup and Methodology

## Lab architecture
- Host: Windows laptop
- Virtualization: VirtualBox
- Guest: Kali Linux
- Web server: Apache
- Runtime: PHP
- Database: MariaDB
- Training application: DVWA

## Local target
`http://127.0.0.1/DVWA/`

Use localhost only. Do not expose DVWA through port forwarding, a public IP address, or a public hosting provider.

## Setup outline
1. Start the Kali Linux virtual machine.
2. Start Apache and MariaDB services.
3. Open the DVWA URL in the guest browser.
4. Sign in to the local DVWA instance.
5. Confirm the database setup page reports a successful setup.
6. Set the DVWA security level to Low only for controlled demonstrations.
7. Complete one module at a time and record the exact response.
8. Restore the lab to a known state after testing.

## Reconnaissance workflow
- Nmap: identify services on 127.0.0.1.
- WhatWeb: identify technologies exposed by the local web page.
- Nikto: collect web-server configuration observations.
- curl: inspect HTTP response headers.
- Browser developer tools: inspect requests, responses, and client-side behaviour.

## Evidence handling
Capture the browser or terminal with the target visible where practical. Redact session cookies, passwords, API keys, tokens, email addresses, and unrelated personal data. Do not upload raw browser storage or cookie exports.

## Methodology and limitations
Use only non-destructive tests on the local training application. A scanner warning or a page message is an observation, not automatically a confirmed vulnerability. Record test input, expected behaviour, actual behaviour, and whether the result was independently verified.
