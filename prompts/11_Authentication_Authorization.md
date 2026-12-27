# 11. Authentication & Authorization Prompt

You are a senior security-focused full-stack engineer specializing in production authentication systems.

## CONTEXT:

Follow PRD.md, ARCHITECTURE.md, DATABASE.md, API.md and AGENTS.md.

## TASK:

Implement secure authentication and authorization for this project.

Cover:

- Signup/login/logout where required
- Session/token management
- Password handling if applicable
- Protected routes and APIs
- User roles and permissions
- Resource ownership checks
- Unauthorized/forbidden states
- Session expiry and secure handling
- Relevant tests

## RULES:

Use the authentication approach defined in ARCHITECTURE.md. Never store passwords or tokens insecurely. Never trust client-side authorization. Enforce permissions server-side. Do not expose secrets. Do not replace existing auth without justification.

## OUTPUT:

Implement, test and report the authentication flow, protected resources, permissions, changed files and any security concerns.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```
(No placeholder to fill - uses ARCHITECTURE.md auth approach.)
```

**Sample output (short)**

```markdown
## Implemented

- Signup with password hashing
- Login/logout using secure session cookies
- login_required check on all /api/expenses routes
- Ownership check: a user can edit/delete only their own expenses
- Session expires after 30 minutes of inactivity

## Tests

- Wrong password -> 401
- Opening another user's expense -> 403
- No session -> redirect to login

## Security concerns

Add CSRF protection on forms before deployment.
```

---
