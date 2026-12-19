# Secure Code Review

## 1. Purpose

Secure Code Review is a security-focused examination of application source code to identify vulnerabilities, coding mistakes, and weaknesses before deployment. It can be performed manually or with automated analysis tools.

Typical review targets include SQL injection, cross-site scripting (XSS), authentication and authorization flaws, hardcoded secrets, insecure data handling, and improper input validation.

## 2. Core objectives

- Identify security vulnerabilities early in the development lifecycle.
- Reduce the likelihood of exploitation and unauthorised access.
- Protect credentials, personal information, API keys, and other sensitive data.
- Improve code quality through consistent secure coding practices.
- Reduce the cost and effort of fixing defects before production.
- Support applicable security standards and organisational requirements.

## 3. Three review pillars

### 3.1 Input validation

Check data from web forms, URL parameters, API requests, HTTP headers, file uploads, and other external sources before processing it.

Review for:
- Expected type, format, length, and permitted values.
- Server-side validation rather than trusting client-side checks.
- Safe file-upload restrictions and path handling.
- Rejection of malformed or unexpected values.

Input validation is important, but it does not replace parameterized queries or context-aware output encoding.

### 3.2 Secure processing

Ensure validated data is handled according to security requirements.

Review for:
- Parameterized database queries.
- Correct authentication and authorization checks.
- Secure session management.
- Appropriate encryption and password hashing.
- No hardcoded passwords, API keys, or secret tokens.
- Least-privilege access.
- Error handling that does not expose internal details.

### 3.3 Output encoding

Encode untrusted data for the context in which it is displayed or transmitted. HTML, JavaScript, URL, and CSS contexts require different handling. Context-aware encoding helps prevent data from being interpreted as executable code.

## 4. End-to-end data flow

`User Input → Input Validation → Secure Processing → Output Encoding → Safe Output`

The three pillars work together. A control at one stage does not remove the need for controls at other stages.

## 5. Review checklist

- [ ] Identify all user-controlled input sources.
- [ ] Trace data from entry point to sensitive operation or output.
- [ ] Confirm server-side validation and canonicalisation where needed.
- [ ] Check SQL operations for parameter binding.
- [ ] Review authentication, authorisation, and session handling.
- [ ] Check secrets and sensitive data handling.
- [ ] Verify context-specific output encoding.
- [ ] Confirm safe error handling and security logging.
- [ ] Record evidence, impact, and actionable remediation.

## References

- OWASP Secure Code Review Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html
- OWASP Input Validation Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
- OWASP Cross Site Scripting Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- OWASP Code Review Guide: https://owasp.org/projects/code-review-guide
