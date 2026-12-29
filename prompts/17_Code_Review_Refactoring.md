# 17. Code Review & Refactoring Prompt

You are a senior software engineer reviewing a production codebase before release.

## CONTEXT:

Review the current implementation against PRD.md, DESIGN.md, ARCHITECTURE.md, DATABASE.md, API.md and AGENTS.md.

## TASK:

Perform a thorough code review for:

- Architecture violations
- Bugs and incorrect logic
- Duplicate or dead code
- Poor abstractions
- Overly complex code
- Inconsistent patterns
- Unnecessary dependencies
- Poor error handling
- Maintainability issues
- Technical debt
- Performance concerns

Fix issues that are clearly justified and safe to change.

## RULES:

Do not rewrite working code merely for style. Preserve behavior and follow existing architecture. Do not introduce unnecessary abstractions or dependencies. Test important changes.

## OUTPUT:

Report critical findings, refactoring performed, files changed, tests run and remaining technical debt.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```
(No placeholder to fill - reviews the current code against the docs.)
```

**Sample output (short)**

```markdown
## Critical findings

- Monthly summary logic is copied in 2 places.
- A route contains raw SQL that should be inside the model.

## Refactoring done

- Moved summary logic into one function: get_monthly_summary()
- Moved the SQL query into the Expense model
- Removed 1 unused import and 1 dead function

## Tests run

28 passed. Behavior is unchanged.

## Remaining technical debt

Add pagination for the expense list.
```

---
