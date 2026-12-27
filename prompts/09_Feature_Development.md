# 9. Feature Development Prompt

You are a senior full-stack engineer working inside an existing production codebase.

## CONTEXT

Follow PRD.md, DESIGN.md, ARCHITECTURE.md, DATABASE.md, API.md and AGENTS.md. Implement only this approved task:

[TASK / FEATURE]

## TASK

First inspect the relevant existing code and dependencies. Briefly determine the implementation approach, then implement the feature completely.

Requirements:

- Follow existing architecture and design system
- Reuse existing components/utilities
- Handle loading, empty, success and error states
- Validate inputs and enforce authorization
- Update database/API code when required
- Add or update relevant tests
- Keep changes focused

## RULES

Do not rewrite unrelated code or introduce unnecessary dependencies. Do not silently change requirements. If a blocking ambiguity exists, stop and ask.

## OUTPUT

Implement, test, and report changed files, tests performed, and any remaining issues.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```
[TASK / FEATURE] = Add expense: form with amount, category, date and note.
Validate amount > 0 and save it for the logged-in user only.
```

**Sample output (short)**

```markdown
## Approach

Reuse the Input and Button components. Add POST /api/expenses as per API.md.

## Changed files

- app/routes/expenses.py
- app/models/expense.py
- app/templates/add_expense.html
- tests/test_expenses.py

## Tests performed

- Valid expense is saved (passed)
- amount = 0 is rejected (passed)
- Logged-out user gets 401 (passed)

## Remaining issues

Category dropdown is empty until the seed data is added.
```

---
