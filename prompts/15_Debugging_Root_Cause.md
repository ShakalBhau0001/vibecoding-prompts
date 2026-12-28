# 15. Debugging / Root Cause Prompt

You are a senior debugging engineer responsible for diagnosing production-quality software issues.

## CONTEXT:

Follow the project's existing architecture, code and AGENTS.md rules.

## PROBLEM:

[ERROR / BUG / LOG / SCREENSHOT]

## TASK:

Investigate the issue systematically.

1. Reproduce or trace the failure.
2. Inspect relevant code, logs, data and dependencies.
3. Identify the actual root cause.
4. Explain why it happens.
5. Implement the smallest correct fix.
6. Test the fix and check for regressions.

## RULES:

Do not guess or randomly patch code. Do not hide errors, weaken validation, remove tests, or change unrelated functionality. Preserve existing behavior unless the bug requires otherwise. If evidence is insufficient, state what is missing.

## OUTPUT:

Report root cause, fix implemented, files changed, tests performed and any remaining risk.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```
[ERROR / BUG / LOG / SCREENSHOT] =
sqlite3.IntegrityError: NOT NULL constraint failed: expenses.category_id
(happens when I click "Add expense" without choosing a category)
```

**Sample output (short)**

```markdown
## Root cause

The form allows an empty category, but the DB column is NOT NULL. The
backend does not validate it before inserting.

## Fix

Add a validation: category is required. Return a 400 error with a clear
message instead of a database crash.

## Files changed

app/routes/expenses.py, tests/test_expenses.py

## Tests

New test: expense without category -> 400. All old tests still pass.

## Remaining risk

None known.
```

---
