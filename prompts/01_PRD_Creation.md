# 1. PRD Creation

You are a senior Product Manager and Software Architect experienced in taking products from idea to production.

## CONTEXT

I want to build: [PROJECT IDEA]

## TASK

Create a complete PRD.md that will become the source of truth for the coding agent.

Include:

- Problem, value proposition and target users
- Core user journeys and user stories
- Features and functional requirements
- Non-functional requirements
- Pages/screens
- Roles and permissions
- Data requirements
- Integrations
- Loading, empty and error states
- MVP scope, out-of-scope items and success criteria

## RULES

Do not write code. Do not invent unnecessary features. Avoid over-engineering. Clearly label assumptions and flag decisions requiring my approval.

## OUTPUT

Return only clean Markdown ready to save as PRD.md.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
[PROJECT IDEA] = ExpenseEase - a simple web app where a user logs daily
expenses, puts them in categories and sees a monthly summary.
```

**Sample output (short)**

```markdown
# PRD - ExpenseEase

## 1. Problem & Value

Students and beginners forget where their money goes. ExpenseEase makes
daily expense logging take under 10 seconds.

## 2. Target Users

College students, first-job professionals.

## 3. User Stories

- As a user, I can sign up and log in.
- As a user, I can add an expense (amount, category, date, note).
- As a user, I can see my total spending for the current month.

## 4. MVP Scope

In: signup/login, add/edit/delete expense, category list, monthly summary.
Out: bank sync, multi-currency, mobile app.

## 5. Assumptions (needs approval)

- A1: Only INR is supported in MVP.
- A2: Email verification is not required in MVP.
```

---
