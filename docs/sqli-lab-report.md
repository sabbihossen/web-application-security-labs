# SQL Injection Lab Report

## 1. Lab overview

| Field | Detail |
|---|---|
| Lab platform | PyGoat |
| Operating system | Kali Linux |
| Application | PyGoat web application |
| Vulnerability class | SQL Injection |
| Exercise | Login challenge / authentication-bypass scenario |
| Environment | Controlled training lab |

**Objective:** Understand how unsafe SQL query construction can affect authentication, observe the application's response in a controlled lab, and identify secure coding controls.

## 2. Background

SQL Injection occurs when untrusted input is incorporated into SQL statements in a way that changes the intended query structure. Depending on the application's database permissions and query design, impact can include authentication bypass, unauthorised data access, or unauthorised modification of records.

Common contributing conditions:
- User input is concatenated directly into SQL statements.
- Query structure and user-supplied values are not kept separate.
- Database access is broader than required.
- Security controls and error handling are insufficient.

## 3. Lab environment and evidence

The original report records PyGoat running in a Kali Linux environment. The selected screenshots below document the environment and the login challenge workflow.

| Evidence | Description | Source PDF page |
|---|---|---:|
| [Environment](../evidence/sqli/01-lab-environment-kali-pygoat.png) | Kali terminal and PyGoat container environment | 12 |
| [SQLi explanation](../evidence/sqli/02-sqli-explanation-and-mitigation.png) | Lab explanation and mitigation guidance | 14 |
| [Challenge form](../evidence/sqli/03-sqli-challenge-login-form.png) | Login challenge interface | 14 |
| [Test interface](../evidence/sqli/04-sqli-test-interface.png) | Challenge form during the test workflow | 15 |
| [Authentication response](../evidence/sqli/05-sqli-authentication-result.png) | Application response showing a logged-in account label | 16 |
| [Browser session](../evidence/sqli/06-sqli-browser-session-result.png) | Additional view of the observed response | 16 |

## 4. Lab execution summary

1. Started the PyGoat lab environment and accessed the web application.
2. Opened the SQL Injection learning section and reviewed the challenge explanation.
3. Accessed the login challenge and examined how the authentication flow handled input.
4. Followed the test scenario described in the source report.
5. Observed the application's response. The source screenshot on page 16 displays a logged-in account label (`admin`).

The source report describes the test input as a username of `admin` and a password field containing a boolean-condition test string. The exact payload is intentionally not repeated here; the key learning objective is to understand unsafe query construction and validate the application's behaviour only inside the authorised lab.

## 5. Vulnerability analysis

A vulnerable application may construct a query by directly combining SQL syntax with user-controlled values. If the input can alter the query's logic, the authentication condition may no longer behave as intended.

Potential impacts include:
- Authentication bypass.
- Unauthorised access to user accounts.
- Exposure of sensitive database information.
- Unauthorised modification or deletion of database records.
- Abuse of database operations using the application's privileges.

**Root cause:** SQL instructions and untrusted values are not adequately separated.

## 6. Secure implementation

Use parameterized queries so the database driver treats user-supplied values as data, not SQL syntax.

```python
import sqlite3

def get_user(user_id, email):
    try:
        with sqlite3.connect("users.db") as conn:
            cursor = conn.cursor()
            cursor.execute(
                "SELECT * FROM users WHERE id = ? AND email = ?",
                (user_id, email),
            )
            return cursor.fetchone()
    except sqlite3.Error:
        # Log technical details securely on the server.
        return None
```

The placeholders (`?`) define where values belong. The values are passed separately to `execute()`. This prevents input from changing the SQL statement's structure.

Additional safeguards:
- Validate input type, length, and expected format.
- Use a database account with only the permissions it needs.
- Store passwords using a modern password-hashing function.
- Apply independent authentication and authorization checks.
- Avoid exposing database errors to end users.
- Log suspicious activity without recording passwords or tokens.

## 7. Conclusion

The controlled PyGoat exercise illustrates how unsafe query construction can affect a login workflow. The central defensive lesson is to use parameterized queries and combine them with input validation, least privilege, secure password storage, and proper access control.

## References

- PyGoat: https://github.com/adeyosemanputra/pygoat
- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection
- OWASP SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- Python `sqlite3` documentation: https://docs.python.org/3/library/sqlite3.html
