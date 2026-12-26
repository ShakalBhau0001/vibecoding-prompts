# 6. AGENTS.md / Coding Rules

You are a senior software engineer and AI coding-agent specialist experienced in maintaining large production codebases.

## CONTEXT

Use PRD.md, DESIGN.md, ARCHITECTURE.md, DATABASE.md and API.md as the project source of truth.

## TASK

Create AGENTS.md containing the rules the coding agent must follow throughout development.

Define rules for:

- Code quality and naming
- Project/folder structure
- Component reuse
- Dependency management
- Type safety
- Error handling
- Security and secrets
- Database/API access
- Testing
- Documentation
- Git/change discipline

## RULES

The agent must inspect existing code before changing it, follow the project documents, reuse existing patterns, avoid unnecessary rewrites/dependencies, never expose secrets, and avoid unrelated changes.

## OUTPUT

Return only clean Markdown ready to save as AGENTS.md.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
Use PRD.md, DESIGN.md, ARCHITECTURE.md, DATABASE.md and API.md
(already saved in the project root).
```

**Sample output (short)**

```markdown
# AGENTS.md - ExpenseEase

## Code Quality

- Use snake_case for functions, PascalCase for classes.
- One responsibility per function.

## Structure

- Routes only handle request/response. Logic goes in services.

## Security

- Never hardcode secrets. Read them from .env.
- Always filter expense queries by the logged-in user_id.

## Dependencies

- Do not add a new package without a written reason.

## Testing

- Every new route needs at least one success test and one failure test.

## Git

- Small commits. Format: feat: / fix: / docs: / test:
- Do not touch files unrelated to the current task.
```

---
