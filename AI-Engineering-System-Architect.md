# AI Engineering System Architecture

### Multi-AI Development Workflow for Gemini, Claude, and Codex

---

# 1. Core Idea of an AI-Assisted Repository

Modern AI-assisted development works best when the repository provides structured context for the AI.

Instead of sending random prompts, the repository provides:

* project context
* coding rules
* system architecture
* reusable prompts
* task definitions

The AI becomes capable of behaving like a **team member** rather than a simple text generator.

---

# 2. Basic AI-Aware Repository Structure

A repository designed for AI collaboration should include a dedicated AI knowledge layer.

Example structure:

```
project/
│
├─ frontend/
├─ backend/
├─ docker/
├─ scripts/
│
├─ ai/
│
│   ├─ context/
│   │   ├─ architecture.md
│   │   ├─ system-design.md
│   │   └─ tech-stack.md
│   │
│   ├─ rules/
│   │   ├─ coding-rules.md
│   │   ├─ security-rules.md
│   │   └─ performance-rules.md
│   │
│   ├─ prompts/
│   │   ├─ bug-fix.prompt.md
│   │   ├─ feature.prompt.md
│   │   └─ refactor.prompt.md
│   │
│   └─ tasks/
│       ├─ current-task.md
│       └─ backlog.md
│
├─ docker-compose.yml
├─ README.md
└─ GEMINI.md
```

Purpose of each folder:

| Folder  | Role                     |
| ------- | ------------------------ |
| context | system knowledge         |
| rules   | coding constraints       |
| prompts | reusable AI instructions |
| tasks   | development workflow     |

---

# 3. GEMINI.md — Project Brain

The most important file for Gemini is:

```
GEMINI.md
```

This file acts as the **AI entry point** for the repository.

Example content:

```
Project: ACE Platform

Stack:
Frontend: Next.js
Backend: NestJS
Database: PostgreSQL
Cache: Redis

Architecture:

Frontend → Backend API → Redis → PostgreSQL

Rules:

- Follow TypeScript strict mode
- No business logic in controllers
- Use service layer pattern
```

This ensures the AI understands the system before generating code.

---

# 4. Coding Rules

Coding rules provide guardrails for AI-generated code.

Example file:

```
ai/rules/coding-rules.md
```

Example content:

```
General rules

- Use TypeScript everywhere
- Avoid global state
- Follow service layer architecture

Backend rules

- Controllers must remain thin
- Database queries belong in repositories

Frontend rules

- Use React hooks
- Keep components smaller than 300 lines
```

---

# 5. Architecture Context Files

Architecture context helps AI reason about system design.

Example file:

```
ai/context/architecture.md
```

Example:

```
ACE Platform Architecture

Components:

Frontend UI
Backend API
Redis cache
PostgreSQL database

Flow:

User → Frontend → Backend → Redis
                           ↓
                        PostgreSQL
```

---

# 6. Prompt Templates

Instead of writing prompts repeatedly, templates should be reused.

Example template:

```
ai/prompts/feature.prompt.md
```

Example content:

```
You are a senior software engineer.

Project context:
ai/context/

Coding rules:
ai/rules/

Task:
Implement the feature described below.

Requirements:
- Follow architecture
- Follow coding rules
- Produce production-ready code
```

---

# 7. Task Management Files

Task files track ongoing work.

Example:

```
ai/tasks/current-task.md
```

Example content:

```
Current task

Feature:
Telemetry dashboard

Requirements:
- Real-time charts
- Redis caching
- API query optimization
```

AI reads this before implementing features.

---

# 8. Agent Roles (Advanced AI Teams)

Instead of using a single AI for everything, responsibilities can be divided.

Example roles:

Architect agent

```
Design system architecture
Define API contracts
Ensure scalability
```

Engineer agent

```
Implement code
Create features
Follow rules
```

Reviewer agent

```
Review code quality
Detect bugs
Improve performance
```

---

# 9. Multi-AI Workflow

Different models can specialize in different tasks.

Example:

```
Gemini → architecture analysis
Codex → code generation
Claude → reasoning and review
```

Workflow example:

```
/plan feature
/build feature
/review code
/fix bug
```

---

# 10. Terminal AI Command System

AI workflows can be controlled through terminal commands.

Example commands:

```
/plan feature
/build feature
/review code
/fix bug
```

Each command loads specific prompts and rules.

Example command scripts:

```
.ai/commands/
 ├─ plan.sh
 ├─ build.sh
 ├─ review.sh
 └─ fix.sh
```

---

# 11. Hierarchical Context Files

Multiple `GEMINI.md` files can exist across the repository.

Example:

```
repo root
   GEMINI.md

frontend/
   GEMINI.md

backend/
   GEMINI.md
```

Context hierarchy:

```
frontend/GEMINI.md
↓
root GEMINI.md
↓
rules files
```

This provides modular context.

---

# 12. Integration with Antigravity

The Antigravity structure remains unchanged.

Current Antigravity structure:

```
.agents/
 ├─ rules/
 ├─ systems/
 └─ templates/
```

These folders become the **AI knowledge base**.

| Folder    | Role             |
| --------- | ---------------- |
| rules     | coding standards |
| systems   | system memory    |
| templates | reusable prompts |

---

# 13. AI Orchestration Layer

A new folder provides orchestration.

```
.ai/
 ├─ commands/
 ├─ prompts/
 ├─ context/
 └─ memory/
```

Purpose:

| Folder   | Role                      |
| -------- | ------------------------- |
| commands | terminal command handlers |
| prompts  | prompt templates          |
| context  | system documentation      |
| memory   | AI learning history       |

---

# 14. Automatic Context Builder

Large repositories cannot load the entire project context.

The Automatic Context Builder loads only relevant files.

Example command:

```
/build backend-api
```

Instead of loading the entire repository, the system loads:

* backend code
* backend rules
* backend architecture
* system documentation

---

# 15. Context Builder Architecture

```
User command
      │
      ▼
Command router
      │
      ▼
Context builder
      │
      ├─ rules
      ├─ architecture docs
      ├─ system memory
      └─ relevant source code
      │
      ▼
AI model
```

---

# 16. Context Builder Directory

```
.ai/context-builder/
 ├─ indexer.js
 ├─ loader.js
 ├─ filters.js
 ├─ context-map.yml
 └─ index.json
```

---

# 17. Context Map

The context map defines which files should be loaded for each command.

Example:

```
backend-api:
  include:
    - backend/**
    - .agents/rules/backend.md
    - GEMINI.md
```

---

# 18. File Filtering

To reduce token usage, the system filters:

* node_modules
* binary files
* images
* build artifacts

---

# 19. Repository Index

The indexer generates a cached repository map.

Example:

```
index.json
```

```
{
  "backend": [
    "backend/src/app.service.ts",
    "backend/src/controllers/user.controller.ts"
  ]
}
```

This improves context loading speed.

---

# 20. Final System Model

The repository becomes an AI-native development environment.

```
Code
+
Rules
+
Architecture
+
Memory
+
Command system
+
Context builder
```

This transforms AI from a chatbot into a **collaborative engineering assistant**.
