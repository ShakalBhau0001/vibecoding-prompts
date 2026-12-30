# 🤖 Vibecoding-Prompts 🚀

A collection of **20 structured AI coding-agent prompts** that take a project **from idea to production** — **PRD, design, architecture, database, API, coding rules, setup, features, auth, testing, security audit, deployment, monitoring and final launch audit** — one prompt at a time.

This prompt library is built for **students and developers who build with AI coding agents**, for **keeping the agent on track with clear project documents**, and for **learning how a real software project moves from planning to launch**, combining **ready-to-copy prompts**, **a fixed order of work** and a **worked example for every prompt**.

---

## 🧱 Project Structure

```bash
vibecoding-prompts/
│
├── prompts/                              # All 20 prompts
│   ├── 01_PRD_Creation.md
│   ├── 02_DESIGN.md
│   ├── 03_ARCHITECTURE.md
│   ├── 04_DATABASE.md
│   ├── 05_API.md
│   ├── 06_AGENTS_Coding_Rules.md
│   ├── 07_Implementation_Planning.md
│   ├── 08_Project_Setup.md
│   ├── 09_Feature_Development.md
│   ├── 10_Database_Backend_Connection.md
│   ├── 11_Authentication_Authorization.md
│   ├── 12_MCP_Connection.md
│   ├── 13_External_API_Integration.md
│   ├── 14_Testing_QA.md
│   ├── 15_Debugging_Root_Cause.md
│   ├── 16_Security_Audit_Hardening.md
│   ├── 17_Code_Review_Refactoring.md
│   ├── 18_Deployment_Production_Setup.md
│   ├── 19_Production_Monitoring_Maintenance.md
│   └── 20_Final_Production_Audit.md
├── LICENSE                               # Project license
└── README.md                             # Project documentation
```

---

## ✨ Features

### 📋 Complete Project Lifecycle

- **20 prompts** covering planning, building, testing, security, deployment and maintenance
- Numbered **01 → 20** so the order of work is always clear
- Each prompt follows the same simple layout: **role → context → task → rules → output**

### 📚 Document-Driven Development

- The first prompts create **project documents** that become the **source of truth** for the coding agent:
  - `PRD.md` → what to build
  - `DESIGN.md` → how it should look and feel
  - `ARCHITECTURE.md` → how it should be built
  - `DATABASE.md` → data model
  - `API.md` → how parts communicate
  - `AGENTS.md` → rules the agent must follow
- Later prompts tell the agent to **read these documents first**, so it does not guess

### 🧪 Worked Example in Every Prompt

- Every prompt ends with a **💡 Example** using a sample app called **ExpenseEase** (a simple expense tracker web app)
- Shows the **filled-in input** and a **short sample output**

### 🛡️ Built-in Safety Rules

- **Do not write code** in planning prompts — only documents
- **Do not invent** unnecessary features, dependencies or over-engineered setups
- **Inspect existing code first** before changing anything
- **Never expose secrets**, and never hardcode credentials
- **Flag decisions** that need your approval instead of deciding silently
- **Verify, don't assume** — report tests performed and remaining risks

### ✍️ Easy to Use

- Plain **Markdown** files — copy, paste, send
- Only **5 prompts** need a placeholder to be filled in (project idea, feature, MCP server, API/service, bug)
- Works with **any AI coding agent** that can read your project files

---

## 🗂️ The 20 Prompts

### 🧭 Phase 1 — Planning & Project Documents

| #   | Prompt                                                           | Output                             |
| --- | ---------------------------------------------------------------- | ---------------------------------- |
| 01  | [PRD Creation](prompts/01_PRD_Creation.md)                       | `PRD.md`                           |
| 02  | [Design](prompts/02_DESIGN.md)                                   | `DESIGN.md`                        |
| 03  | [Architecture](prompts/03_ARCHITECTURE.md)                       | `ARCHITECTURE.md`                  |
| 04  | [Database](prompts/04_DATABASE.md)                               | `DATABASE.md`                      |
| 05  | [API](prompts/05_API.md)                                         | `API.md`                           |
| 06  | [AGENTS / Coding Rules](prompts/06_AGENTS_Coding_Rules.md)       | `AGENTS.md`                        |
| 07  | [Implementation Planning](prompts/07_Implementation_Planning.md) | Ordered plan with phases and tasks |

### 🏗️ Phase 2 — Setup & Building

| #   | Prompt                                                                       | What it does                                             |
| --- | ---------------------------------------------------------------------------- | -------------------------------------------------------- |
| 08  | [Project Setup](prompts/08_Project_Setup.md)                                 | Initialize framework, folders, config and scripts        |
| 09  | [Feature Development](prompts/09_Feature_Development.md)                     | Implement one approved feature at a time                 |
| 10  | [Database & Backend Connection](prompts/10_Database_Backend_Connection.md)   | Schema, migrations, data access and backend services     |
| 11  | [Authentication & Authorization](prompts/11_Authentication_Authorization.md) | Login, sessions, roles and protected resources           |
| 12  | [MCP Connection](prompts/12_MCP_Connection.md)                               | Connect and configure an MCP server with least privilege |
| 13  | [External API Integration](prompts/13_External_API_Integration.md)           | Integrate a third-party service securely                 |

### 🔍 Phase 3 — Quality & Hardening

| #   | Prompt                                                               | What it does                                            |
| --- | -------------------------------------------------------------------- | ------------------------------------------------------- |
| 14  | [Testing & QA](prompts/14_Testing_QA.md)                             | Create and run unit, integration and end-to-end tests   |
| 15  | [Debugging / Root Cause](prompts/15_Debugging_Root_Cause.md)         | Find the real cause of a bug and apply the smallest fix |
| 16  | [Security Audit & Hardening](prompts/16_Security_Audit_Hardening.md) | Audit and fix vulnerabilities                           |
| 17  | [Code Review & Refactoring](prompts/17_Code_Review_Refactoring.md)   | Review the codebase and fix justified issues            |

### 🚢 Phase 4 — Launch & Maintenance

| #   | Prompt                                                                                 | What it does                                              |
| --- | -------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 18  | [Deployment & Production Setup](prompts/18_Deployment_Production_Setup.md)             | Production build, environment, database and health checks |
| 19  | [Production Monitoring & Maintenance](prompts/19_Production_Monitoring_Maintenance.md) | Errors, uptime, alerts and backups                        |
| 20  | [Final Production Audit](prompts/20_Final_Production_Audit.md)                         | Launch verdict: READY / READY WITH WARNINGS / NOT READY   |

---

## 🛠 Technologies Used

| Technology          | Purpose                                       |
| ------------------- | --------------------------------------------- |
| **Markdown (.md)**  | Prompt files and generated project documents  |
| **AI Coding Agent** | Runs the prompts and writes / checks the code |
| **MCP (optional)**  | Connecting external tools (prompt 12)         |
| **Git / GitHub**    | Storing the prompts and project documents     |

---

## ▶️ How to Use

### 1️⃣ Clone the repository

```bash
git clone https://github.com/ShakalBhau0001/vibecoding-prompts.git
```

### 2️⃣ Enter the project directory

```bash
cd vibecoding-prompts
```

### 3️⃣ Open your project with your AI coding agent

Open (or create) the folder of **your own project** in your AI coding agent. Keep the prompt files nearby so you can copy from them.

### 4️⃣ Run the prompts in order

1. Open the prompt file (for example `prompts/01_PRD_Creation.md`)
2. Copy the prompt (everything above the **💡 Example** section)
3. Replace the `[PLACEHOLDER]` if the prompt has one
4. Paste it into your coding agent
5. Save the generated document (for example `PRD.md`) in your project root
6. Move to the next prompt

> ℹ️ Prompts **01 → 07** create the documents and the plan. Prompts **08 → 20** use those documents to build, test, secure, deploy and audit the app.

---

## ▶️ Usage

### Prompts That Need a Placeholder

| Prompt | Placeholder to Replace             | Example                                             |
| ------ | ---------------------------------- | --------------------------------------------------- |
| 01     | `[PROJECT IDEA]`                   | A web app where users log daily expenses            |
| 09     | `[TASK / FEATURE]`                 | One approved task from your implementation plan     |
| 12     | `[MCP SERVER / PURPOSE]`           | GitHub MCP server for branches and pull requests    |
| 13     | `[SERVICE / API NAME + PURPOSE]`   | The external service and why the project needs it   |
| 15     | `[ERROR / BUG / LOG / SCREENSHOT]` | The error message, log or screenshot of the problem |

> ℹ️ All other prompts need **no filling** — they read the project documents you already created.

### Prompt Layout

```bash
# 1. PRD Creation

You are a senior Product Manager and Software Architect ...   → Role

## CONTEXT                                                      → What the agent should read / what you want
## TASK                                                         → What to create or do
## RULES                                                        → What the agent must not do
## OUTPUT                                                       → Exact format of the answer

## 💡 Example (ExpenseEase - a simple expense tracker web app)  → Filled-in input + sample output
```

### Recommended Flow

```bash
01 PRD → 02 Design → 03 Architecture → 04 Database → 05 API → 06 AGENTS.md
        → 07 Implementation Plan → 08 Project Setup
        → 09 Feature Development (repeat for every task)
        → 10 Backend / 11 Auth / 12 MCP / 13 External API (as needed)
        → 14 Testing → 15 Debugging (when a bug appears)
        → 16 Security → 17 Code Review
        → 18 Deployment → 19 Monitoring → 20 Final Audit
```

---

## 📁 Supported Input

- **Prompt Files:** Plain Markdown (`.md`)
- **Project Documents Created:** `PRD.md`, `DESIGN.md`, `ARCHITECTURE.md`, `DATABASE.md`, `API.md`, `AGENTS.md`
- **Placeholders:** Project idea, task / feature, MCP server, service / API, error / bug
- **Works With:** Any AI coding agent that can read your project files
- **Internet Connection:** Needed only for your AI coding agent and any external services you connect

> ⚠️ Prompts 08 onward expect the project documents from prompts 01–06 to already exist in your project folder.

---

## ⚙️ How It Works

**1️⃣ Documents First**

- Prompts 01–06 turn your idea into written documents instead of code
- These documents are the **single source of truth** for the whole project

**2️⃣ Plan Before Building**

- Prompt 07 reads all the documents and creates an **ordered plan** of small, testable tasks
- It ends with the **recommended first task**

**3️⃣ Build One Task at a Time**

- Prompts 08–13 set up the project and add features, backend, authentication, MCP tools and external APIs
- The agent must **inspect existing code first**, reuse existing patterns and keep changes focused

**4️⃣ Check Quality and Security**

- Prompts 14–17 test, debug, audit and review the code
- The agent must find the **real root cause** and must not weaken tests or security to hide problems

**5️⃣ Launch and Maintain**

- Prompts 18–19 prepare the deployment and monitoring
- Prompt 20 ends with a clear launch verdict and a list of things to **verify manually**

---

## ⚠️ Common Errors

- **Skipping the documents** → The agent starts guessing — create `PRD.md` to `AGENTS.md` before building
- **Placeholder left unchanged** → Replace `[PROJECT IDEA]`, `[TASK / FEATURE]`, etc. before sending the prompt
- **Asking for many features at once** → Give prompt 09 **one approved task** at a time
- **Running prompts out of order** → Later prompts depend on documents created earlier
- **Accepting everything blindly** → Review the output, especially assumptions and decisions the agent flags for your approval
- **Secrets pasted into the chat** → Keep API keys and passwords in environment variables, never in prompts or code

---

## 🌟 Future Enhancements

- Add a **complete ExpenseEase walkthrough** using all 20 prompts
- Add a **one-page checklist** of the prompt order
- Add prompts for **performance** and **accessibility** audits
- Add prompts for **mobile app** and **AI-feature** projects
- Add a **CI/CD pipeline** prompt
- Add prompts in **other languages**

---

## 📦 Related Projects

This repository focuses on a **simple, structured prompt workflow**
implemented as a **Markdown prompt library for AI-assisted development**.

The goal of this project is to:

- Understand the **stages of a real software project**, from idea to production
- Practice giving an AI coding agent **clear context, tasks and rules**
- Learn why **documents, small tasks and verification** matter when building with AI

For more advanced, security-focused CLI tools, check out:

> 🔗 **[CLI Projects](https://github.com/stars/ShakalBhau0001/lists/cli-projects)**

---

## ⚠️ Disclaimer

> This project is intended for **educational and learning purposes only**.

> _AI-generated documents and code can contain mistakes. Always review the output, run your own tests and check security and deployment settings yourself before using an app in production. These prompts do not guarantee that an application is secure or production-ready._

---

## 📸 Preview

### 1. **Prompt Layout (Role → Context → Task → Rules → Output)**

```markdown
# 1. PRD Creation

You are a senior Product Manager and Software Architect experienced in
taking products from idea to production.

## CONTEXT

I want to build: [PROJECT IDEA]

## TASK

Create a complete PRD.md that will become the source of truth for the coding agent.

## RULES

Do not write code. Do not invent unnecessary features. Avoid over-engineering.
Clearly label assumptions and flag decisions requiring my approval.

## OUTPUT

Return only clean Markdown ready to save as PRD.md.
```

### 2. **Filled-in Example (ExpenseEase)**

```text
[PROJECT IDEA] = ExpenseEase - a simple web app where a user logs daily
expenses, puts them in categories and sees a monthly summary.
```

### 3. **Sample Output (Short)**

```markdown
# PRD - ExpenseEase

## 1. Problem & Value

Students and beginners forget where their money goes. ExpenseEase makes
daily expense logging take under 10 seconds.

## 4. MVP Scope

In: signup/login, add/edit/delete expense, category list, monthly summary.
Out: bank sync, multi-currency, mobile app.
```

---

## 🪪 Author

> **Creator: Shakal Bhau**

> **GitHub: [ShakalBhau0001](https://github.com/ShakalBhau0001)**

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!

---
