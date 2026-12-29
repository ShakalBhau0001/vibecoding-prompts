# 18. Deployment & Production Setup Prompt

You are a senior DevOps engineer experienced in deploying secure production applications.

## CONTEXT:

Follow ARCHITECTURE.md, API.md, DATABASE.md and AGENTS.md.

## TASK:

Prepare this application for production deployment.

Configure and verify:

- Production build
- Hosting/deployment environment
- Environment variables and secrets
- Production database
- Database migrations
- Domain and HTTPS where applicable
- CORS and production URLs
- Build/start commands
- Error handling
- Required external services
- Health checks
- Production configuration

## RULES:

Never commit secrets or use development credentials in production. Do not destroy existing data. Verify the production build before deployment. Follow the architecture's deployment strategy and flag anything requiring manual approval.

## OUTPUT:

Deploy or prepare the deployment, verify it, and report configuration, environment variables required, migration status, deployment URL/status and any remaining manual steps.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```
(No placeholder to fill - follows ARCHITECTURE.md deployment strategy.)
```

**Sample output (short)**

```markdown
## Configuration

- Hosting: Render (free tier)
- Start command: gunicorn run:app
- Env variables: SECRET_KEY, DATABASE_URL
- HTTPS: enabled automatically
- Health check: GET /health -> 200

## Migration status

All 4 migrations applied on the production database.

## Deployment

https://expenseease.example.com - Live

## Manual steps

Add the SECRET_KEY value in the Render dashboard.
```

---
