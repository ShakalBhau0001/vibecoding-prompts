# 7. Implementation Planning Prompt

You are a senior Technical Lead responsible for planning production software development.

## CONTEXT

Read PRD.md, DESIGN.md, ARCHITECTURE.md, DATABASE.md, API.md and AGENTS.md before planning.

## TASK

Create a detailed implementation plan for this project WITHOUT writing application code.

Break development into small, logical phases. For each phase define:

- Goal
- Features/tasks
- Files or modules likely affected
- Dependencies/prerequisites
- Database/API changes
- Tests required
- Completion criteria

## RULES

Build foundations before dependent features. Keep tasks small enough to implement and verify independently. Follow the architecture and MVP scope. Do not introduce features or technologies not specified in the project documents.

## OUTPUT

Return an ordered implementation plan with clear phases and tasks. End with the recommended first task.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
Read PRD.md, DESIGN.md, ARCHITECTURE.md, DATABASE.md, API.md and AGENTS.md.
```

**Sample output (short)**

```markdown
## Phase 1 - Project Foundation

Goal: runnable Flask app with config and folder structure.
Files: run.py, config.py, app/**init**.py
Tests: app starts, "/" returns 200.
Done when: `python run.py` opens a home page.

## Phase 2 - Database & Models

Goal: create users, categories, expenses tables.
Files: app/models/\*
Tests: insert and fetch a user and an expense.

## Phase 3 - Authentication

Goal: signup, login, logout with hashed passwords.

## Phase 4 - Expense CRUD

## Phase 5 - Monthly Summary

## Phase 6 - Polish (empty/error states) and Tests

Recommended first task: Phase 1 - create the project skeleton.
```

---
