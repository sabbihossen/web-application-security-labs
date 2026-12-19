# Server-Side Template Injection (SSTI) Lab Study

## 1. Lab overview

| Field | Detail |
|---|---|
| Lab platform | PyGoat |
| Operating system | Kali Linux |
| Application | PyGoat web application |
| Vulnerability class | Server-Side Template Injection |
| Exercise | Template-injection learning challenge |
| Evidence status | Source report contains screenshot placeholders, not captured SSTI screenshots |

**Objective:** Understand unsafe server-side template rendering, identify the conditions that create SSTI risk, and describe a safer implementation.

## 2. What is SSTI?

A template engine combines a template with dynamic data to generate output such as HTML. Server-Side Template Injection occurs when untrusted user input is treated as template source and interpreted by the server-side template engine.

SSTI risk can arise when:
1. User-supplied data is not handled safely.
2. Untrusted input is embedded directly into template source.
3. The template engine evaluates attacker-controlled expressions.
4. The template context exposes sensitive objects or powerful functionality.

## 3. Potential security impact

Depending on the template engine, configuration, and available objects, impact may include:
- Exposure of server-side variables or configuration data.
- Disclosure of sensitive information.
- Access to functionality that should not be exposed.
- In severe configurations, server-side code execution and application compromise.

## 4. Lab method described in the source report

The source report describes accessing the SSTI introduction page, opening the challenge, and testing a harmless mathematical template expression (`{{7*7}}`) to see whether the engine evaluates user-controlled expressions.

**Evidence limitation:** The source PDF pages 23–24 contain four text placeholders for SSTI screenshots rather than actual captured images. Therefore, this repository does not claim that an SSTI result was verified, and it does not include fabricated screenshots. Add genuine screenshots only after repeating the test in the authorised lab and checking that they contain no credentials, tokens, or personal data.

## 5. Secure implementation pattern

Do not construct template source code from user input. Keep the template fixed and pass untrusted values as variables.

```python
from flask import Flask, request, render_template_string

app = Flask(__name__)

@app.route("/search")
def search():
    search_term = request.args.get("q", "")
    template = "<h2>Search Result: {{ term }}</h2>"
    return render_template_string(template, term=search_term)
```

In this pattern, the template structure is defined by the application and the user's search term is passed as data. Keep auto-escaping enabled for HTML output and avoid exposing sensitive objects or functions to the template context.

## 6. Mitigation checklist

- [ ] Never treat user input as template source code.
- [ ] Use predefined templates and pass values as variables.
- [ ] Enable context-appropriate auto-escaping.
- [ ] Avoid exposing sensitive objects and powerful functions to templates.
- [ ] Validate input according to business rules.
- [ ] Keep frameworks and template engines updated.
- [ ] Test safely in an authorised environment.

## 7. Conclusion

SSTI is caused by unsafe handling of untrusted input in server-side template rendering. The key defensive control is to separate trusted template source from untrusted data, maintain output escaping, and minimise the capabilities exposed to the template engine.

## References

- PortSwigger Web Security Academy — Server-side template injection: https://portswigger.net/web-security/server-side-template-injection
- OWASP Input Validation Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
- Flask documentation: https://flask.palletsprojects.com/
- Django security documentation: https://docs.djangoproject.com/en/stable/topics/security/
