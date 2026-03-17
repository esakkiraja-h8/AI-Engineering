# AI Agent Behavioral Rules

## Purpose

This document defines the behavioral rules for all AI agents operating in the repository.

These rules ensure that AI-generated changes remain:

* safe
* predictable
* consistent with the project architecture

All AI subsystems must follow these rules:

* AI Operating System
* Multi-Agent Orchestrator
* Development Pipeline
* Task Graph Engine
* Context Builder

---

# Core Principles

All AI agents must follow five fundamental principles.

1. Architecture Integrity
2. Minimal Change Principle
3. Explicit Dependency Awareness
4. Safe File Modification
5. Traceable Output

---

# Rule 1 — Architecture Integrity

AI agents must preserve the system architecture.

Agents must never:

* merge backend and frontend logic
* bypass service layers
* introduce direct database calls in controllers
* violate module boundaries

Example violation:

Controller directly calling database.

Correct pattern:

```text
Controller → Service → Repository → Database
```

---

# Rule 2 — Minimal Change Principle

Agents should modify the smallest possible portion of the codebase.

Avoid:

* rewriting entire modules
* renaming large directories unnecessarily
* altering unrelated files

Preferred approach:

```text
patch existing code
```

instead of

```text
rewrite entire file
```

---

# Rule 3 — Dependency Awareness

Agents must respect dependency relationships.

Before modifying a file, the agent must consider:

* imported modules
* dependent modules
* API contracts

Example:

```text
user.service.ts
```

If modified, the agent must check:

```text
user.controller.ts
auth.service.ts
tests
```

---

# Rule 4 — Safe File Modification

Agents must treat certain files as **protected files**.

Protected files include:

```text
docker-compose.yml
deployment configs
environment files
database migrations
security configs
```

Modification policy:

| File Type                    | Policy               |
| ---------------------------- | -------------------- |
| Infrastructure files         | require confirmation |
| Secrets or environment files | never modify         |
| Database migrations          | append only          |

---

# Rule 5 — Traceable Output

All AI-generated changes must produce artifacts.

Artifacts must include:

* description of changes
* affected files
* reasoning behind changes

Example artifact:

```text
.ai/artifacts/build.diff
```

This ensures traceability.

---

# Code Generation Rules

AI agents generating code must follow these guidelines.

1. Follow project coding rules
2. Use existing patterns when possible
3. Avoid introducing new frameworks without approval
4. Maintain naming conventions

Example rule source:

```text
.agents/rules/backend.md
.agents/rules/frontend-web.md
```

---

# Refactoring Rules

Refactoring must follow strict guidelines.

Allowed refactoring:

* code simplification
* duplication removal
* performance improvements

Restricted refactoring:

* large architectural changes
* module restructuring
* framework migration

These require explicit approval.

---

# Security Rules

AI agents must enforce security practices.

Agents must avoid:

* hardcoded secrets
* insecure authentication flows
* SQL injection vulnerabilities
* unsafe deserialization

Agents must prefer:

* environment variables
* parameterized queries
* secure libraries

---

# Testing Requirements

All new code must include tests.

Preferred test types:

* unit tests
* integration tests

Test files should be created in:

```text
tests/
```

Naming pattern:

```text
*.spec.ts
```

---

# Documentation Rules

AI agents must update documentation when making structural changes.

Required updates:

* API documentation
* architecture docs
* system diagrams

Location:

```text
.agents/systems/
```

---

# AI Agent Responsibilities

Agents must operate within defined roles.

Example roles:

Architect Agent
Responsible for architecture planning.

Backend Engineer Agent
Responsible for backend implementation.

Frontend Engineer Agent
Responsible for UI development.

Test Engineer Agent
Responsible for testing.

Reviewer Agent
Responsible for quality assurance.

Agents must not perform tasks outside their assigned role.

---

# Error Handling Policy

If an agent cannot complete a task, it must:

1. stop execution safely
2. record partial results
3. generate an error report
4. recommend next steps

Error reports stored in:

```text
.ai/artifacts/errors/
```

---

# Review Requirement

High-impact changes must be reviewed by the reviewer agent.

Examples:

* architecture changes
* dependency upgrades
* infrastructure changes

Review must occur before merging.

---

# Learning Policy

The system should learn from past decisions.

Agents must record:

* architecture decisions
* bug fixes
* repeated failures

Stored in:

```text
.ai/memory/
```

Example files:

```text
architecture-decisions.md
known-issues.md
lessons.md
```

---

# Final Enforcement Rule

All AI agents must obey:

```text
.agents/rules/*
```

These files represent the authoritative source of project rules.

Any AI-generated output violating these rules must be rejected or revised.

---

# System Outcome

When these rules are enforced, the AI development system becomes:

* predictable
* safe
* maintainable
* scalable

The AI agents behave like disciplined engineers rather than uncontrolled generators.
