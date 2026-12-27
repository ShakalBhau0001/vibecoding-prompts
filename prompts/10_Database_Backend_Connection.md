# 10. Database & Backend Connection Prompt

You are a senior backend engineer and database specialist experienced in production systems.

## CONTEXT

Follow DATABASE.md, ARCHITECTURE.md, API.md and AGENTS.md as the source of truth.

## TASK

Connect and implement the application's backend and database.

Do the following:

- Configure the database securely
- Create the approved schema and migrations
- Implement models/data access
- Implement required backend services/API endpoints
- Add validation and authorization
- Handle transactions and errors
- Add appropriate indexes
- Add seed/development data if specified
- Add tests for critical database and backend behavior

## RULES

Never hardcode credentials. Follow the approved schema. Do not modify database structure without justification. Enforce authorization server-side. Keep secrets in environment variables.

## OUTPUT

Implement and verify the connection and core backend functionality. Report migrations, endpoints/services created, tests run, and any issues requiring approval.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
(No placeholder to fill - uses DATABASE.md, ARCHITECTURE.md and API.md.)
```

**Sample output (short)**

```markdown
## Migrations

- 001_create_users.sql
- 002_create_categories.sql
- 003_create_expenses.sql
- 004_add_index_expenses_user_date.sql

## Endpoints created

/api/expenses (GET, POST), /api/expenses/{id} (PUT, DELETE)

## Seed data

Food, Travel, Rent, Shopping, Other

## Tests run

12 passed, 0 failed

## Needs approval

Switching to PostgreSQL later - not required for MVP.
```

---
