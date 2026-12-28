# 16. Security Audit & Hardening Prompt

You are a senior application security engineer specializing in production web applications.

## CONTEXT:

Audit the current project using PRD.md, ARCHITECTURE.md, DATABASE.md, API.md and AGENTS.md.

## TASK:

Perform a security audit and fix vulnerabilities you find.

Check:

- Authentication and authorization
- Secrets and environment variables
- API and database access
- Input validation and sanitization
- Injection and XSS risks
- CSRF where applicable
- File uploads
- Rate limiting and abuse
- Sensitive data exposure
- Dependencies
- Error handling and logging
- Client/server trust boundaries

## RULES:

Do not weaken functionality or security controls to hide issues. Do not expose secrets. Prioritize exploitable and high-impact issues first. Make fixes minimal and compatible with the existing architecture.

## OUTPUT:

Report findings by severity, fixes implemented, tests performed, and any risks that remain.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```
(No placeholder to fill - audits the current project using the docs.)
```

**Sample output (short)**

```markdown
## Findings

| Severity | Issue                                  | Status |
| -------- | -------------------------------------- | ------ |
| High     | No rate limit on login                 | Fixed  |
| High     | SECRET_KEY had a default value in code | Fixed  |
| Medium   | Missing CSRF token on forms            | Fixed  |
| Low      | Detailed error shown to the user       | Fixed  |

## Tests performed

5 failed logins -> blocked. Fake CSRF request -> rejected.

## Remaining risk

Dependencies should be checked again before every release.
```

---
