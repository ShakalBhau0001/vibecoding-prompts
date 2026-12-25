# 3. ARCHITECTURE.md

You are a senior Software Architect specializing in secure, scalable and maintainable applications.

## CONTEXT

Use PRD.md and DESIGN.md as the source of truth.

## TASK

Create ARCHITECTURE.md defining exactly how this product should be built.

Include:

- Recommended tech stack with reasoning
- Frontend/backend architecture
- Data flow
- Folder structure
- Database interaction
- Authentication/authorization
- API architecture
- External services
- AI architecture if needed
- Environment configuration
- Error handling
- Security boundaries
- Testing and deployment approach

## RULES

Choose the simplest reliable architecture. Avoid unnecessary dependencies, microservices or infrastructure. Separate MVP requirements from future scalability.

## OUTPUT

Return only clean Markdown ready to save as ARCHITECTURE.md. Do not write code.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
Use PRD.md and DESIGN.md (already saved in the project root).
```

**Sample output (short)**

```markdown
# ARCHITECTURE - ExpenseEase

## Tech Stack

- Backend: Python + Flask (simple, easy to maintain)
- Database: SQLite for MVP (zero setup)
- Frontend: Jinja templates + plain CSS
- Auth: Flask session cookies + hashed passwords

## Folder Structure

expenseease/
|-- app/
| |-- routes/ (auth.py, expenses.py)
| |-- models/ (user.py, expense.py)
| |-- templates/
| |-- static/
|-- tests/
|-- config.py
|-- run.py

## Security Boundaries

All authorization checks happen on the server. Secrets stay in .env.

## MVP vs Future

MVP: single server + SQLite.
Future: move to PostgreSQL if users grow.
```

---
