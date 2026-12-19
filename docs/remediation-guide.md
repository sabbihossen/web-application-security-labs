# Remediation Guide

## SQL Injection

| Risk pattern | Recommended control |
|---|---|
| SQL built by string concatenation | Prepared statements / parameterized queries |
| Input accepted without constraints | Server-side type, length, and format validation |
| Application database account has broad rights | Least-privilege database account |
| Passwords stored unsafely | Use a modern password-hashing function with unique salts |
| Database errors shown to users | Generic user-facing errors; secure server-side logging |
| Login success treated as sufficient access control | Enforce authorization on every protected operation |

## Server-Side Template Injection

| Risk pattern | Recommended control |
|---|---|
| User input used as template source | Keep template source fixed and trusted |
| Dynamic values inserted unsafely | Pass user values as template variables |
| Auto-escaping disabled | Enable context-appropriate escaping |
| Powerful objects exposed to templates | Minimise template context capabilities |
| Outdated template engine | Apply supported security updates |

## Secure code review

- Trace untrusted data from source to sink.
- Review both positive and negative validation paths.
- Check whether controls are server-side and cannot be bypassed by changing the client.
- Confirm that error messages and logs do not leak secrets.
- Retest the original issue after remediation.
- Record residual risk and any assumptions.
