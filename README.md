# Web Application Security Labs

**Author:** Sheikh Sabbir Hossain  
**Project type:** Hands-on web application security lab / portfolio case study  
**Focus:** Secure code review, SQL injection testing, Server-Side Template Injection (SSTI), and secure implementation.

## Overview

This repository presents a structured review of three related learning activities:

1. **Secure Code Review** — the three core review areas: input validation, secure processing, and output encoding.
2. **SQL Injection lab** — a controlled PyGoat exercise using Kali Linux, including review of a login workflow and the authentication response.
3. **SSTI lab study** — the root cause, impact, safe test concept, and secure template-rendering approach.

The material is based on a supplied 26-page lab report. The original screenshots available in that report have been extracted into `evidence/sqli/`. The SSTI section of the source report contains screenshot placeholders rather than captured screenshots; no SSTI execution evidence has been fabricated or presented as completed proof.

## Project highlights

- Documented a practical web application security workflow from environment setup to validation and remediation.
- Explained why direct SQL string construction is unsafe and demonstrated parameterized-query remediation.
- Described SSTI risk and a safer pattern that keeps untrusted input separate from template source.
- Included architecture and data-flow diagrams in editable SVG format.
- Preserved selected original lab screenshots as evidence and mapped each image to its source page.

## Repository structure

```text
web-application-security-labs/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── secure-code-review.md
│   ├── sqli-lab-report.md
│   ├── ssti-lab-report.md
│   ├── methodology-and-scope.md
│   ├── remediation-guide.md
│   └── evidence-index.md
├── diagrams/
│   ├── sqli-request-flow.svg
│   ├── secure-sqli-flow.svg
│   └── ssti-safe-rendering.svg
└── evidence/
    └── sqli/
        └── selected original screenshots
```

## Lab environment

| Component | Details recorded in the source report |
|---|---|
| Platform | PyGoat |
| Operating system | Kali Linux |
| Application | PyGoat web application |
| Browser | Web browser / Firefox |
| SQLi exercise | Login challenge / authentication-bypass scenario |
| SSTI exercise | Template-injection challenge |

## Key security lessons

- Validate untrusted input, but do not rely on validation as the sole SQL injection defence.
- Use prepared statements and parameterized queries.
- Apply authentication and authorization checks independently.
- Never use untrusted input as server-side template source code.
- Keep secrets out of source control, screenshots, logs, and public reports.
- Use context-appropriate output encoding and secure error handling.

## Evidence and accuracy

Screenshots are original images extracted from the supplied report. They have not been altered to create or imply a result. The screenshots show the lab environment and SQLi challenge workflow. The source report describes the SSTI test using a harmless mathematical expression, but its corresponding evidence slots are placeholders; this repository labels that section as a documented study and does not claim a verified SSTI result.

The SQLi exercise was performed in a controlled training application. This repository is not a security assessment of a real organisation or production service.

## Responsible use

Only test systems that you own or have explicit permission to assess. Do not use these techniques against public or third-party systems without written authorisation. Do not commit passwords, hashes, API keys, access tokens, session cookies, or private keys.

## Author

**Sheikh Sabbir Hossain**
