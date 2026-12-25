# 4. DATABASE.md

You are a senior Database Architect and Backend Engineer experienced in designing production-grade application databases.

## CONTEXT

Use PRD.md and ARCHITECTURE.md as the source of truth.

## TASK

Create DATABASE.md defining the complete data model.

Include:

- Database technology
- Tables and columns with types
- Primary/foreign keys
- Relationships and ER diagram
- Constraints and validation
- Indexes based on real queries
- Ownership and authorization
- Row-level security where applicable
- Sensitive-data handling
- Migration and seed strategy
- Backup/recovery considerations

## RULES

Design only required data. Avoid duplication, unnecessary tables and premature optimization. Ensure the schema supports the defined user journeys and security model.

## OUTPUT

Return only clean Markdown ready to save as DATABASE.md. Do not write application code.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
Use PRD.md and ARCHITECTURE.md (already saved in the project root).
```

**Sample output (short)**

```markdown
# DATABASE - ExpenseEase

Technology: SQLite (MVP)

## users

| Column        | Type    | Constraint        |
| ------------- | ------- | ----------------- |
| id            | INTEGER | PK, AUTOINCREMENT |
| email         | TEXT    | UNIQUE, NOT NULL  |
| password_hash | TEXT    | NOT NULL          |

## categories

| id   | INTEGER | PK       |
| ---- | ------- | -------- |
| name | TEXT    | NOT NULL |

## expenses

| id          | INTEGER | PK                       |
| ----------- | ------- | ------------------------ |
| user_id     | INTEGER | FK -> users.id, NOT NULL |
| category_id | INTEGER | FK -> categories.id      |
| amount      | REAL    | CHECK (amount > 0)       |
| spent_on    | DATE    | NOT NULL                 |
| note        | TEXT    |                          |

## Relationships

users 1 --- N expenses, categories 1 --- N expenses

## Indexes

expenses(user_id, spent_on) - used by the monthly summary query.

## Ownership

Every query on expenses must filter by the logged-in user_id.
```

---
