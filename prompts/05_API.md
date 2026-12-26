# 5. API.md

You are a senior Backend Architect and API Integration Engineer experienced in production systems.

## CONTEXT

Use PRD.md, ARCHITECTURE.md and DATABASE.md as the source of truth.

## TASK

Create API.md defining how the application communicates internally and with external services.

Include:

- Endpoints, methods and purpose
- Authentication/authorization
- Request/response formats
- Validation and error conventions
- Pagination/filtering where needed
- External APIs and integrations
- Webhooks and verification
- Rate limiting
- Required environment variables
- Data privacy and failure handling

## RULES

Define only required APIs. Never expose secrets client-side. Enforce authorization server-side. Keep conventions consistent and integrations fault-tolerant.

## OUTPUT

Return only clean Markdown ready to save as API.md. Do not write code.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
Use PRD.md, ARCHITECTURE.md and DATABASE.md (already saved in the project root).
```

**Sample output (short)**

```markdown
# API - ExpenseEase

| Method | Endpoint            | Purpose                   | Auth |
| ------ | ------------------- | ------------------------- | ---- |
| POST   | /api/auth/signup    | Create account            | No   |
| POST   | /api/auth/login     | Login                     | No   |
| GET    | /api/expenses       | List own expenses         | Yes  |
| POST   | /api/expenses       | Add expense               | Yes  |
| PUT    | /api/expenses/{id}  | Edit own expense          | Yes  |
| DELETE | /api/expenses/{id}  | Delete own expense        | Yes  |
| GET    | /api/summary?month= | Monthly total by category | Yes  |

## Error format

{ "error": "VALIDATION_ERROR", "message": "amount must be greater than 0" }

## Rate limiting

Login: 5 attempts per minute per IP.

## Environment variables

SECRET_KEY, DATABASE_URL
```

---
