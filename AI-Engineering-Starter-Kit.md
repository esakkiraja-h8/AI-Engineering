# AI Engineering Starter Kit

## Purpose

This document defines the folder structure and template files required to bootstrap an AI-native development environment.

The starter kit initializes:

* AI Operating System
* Multi-Agent Orchestrator
* Task Graph Engine
* Development Pipeline
* Repository Intelligence Engine
* Automatic Context Builder
* Antigravity integration

The goal is to allow the entire system to be generated automatically by Antigravity or any AI automation tool.

---

# Root Repository Layout

```
project/
│
├─ frontend/
├─ backend/
├─ mobile/
├─ docker/
│
├─ .agents/
│   ├─ rules/
│   ├─ systems/
│   └─ templates/
│
├─ .ai/
│   ├─ os/
│   ├─ pipeline/
│   ├─ orchestrator/
│   ├─ context-builder/
│   ├─ task-graphs/
│   ├─ agents/
│   ├─ prompts/
│   └─ memory/
│
├─ GEMINI.md
├─ CLAUDE.md
├─ CODEX.md
└─ README.md
```

---

# AI Operating System

```
.ai/os/
```

Files:

```
command-router.js
workflow-router.js
state-manager.js
memory-manager.js
command-registry.yml
```

Purpose:

| File             | Role                      |
| ---------------- | ------------------------- |
| command-router   | parse commands            |
| workflow-router  | map commands to workflows |
| state-manager    | track execution           |
| memory-manager   | store AI memory           |
| command-registry | command definitions       |

---

# Automatic Context Builder

```
.ai/context-builder/
```

Files:

```
context-map.yml
loader.js
filters.js
indexer.js
repo-map.json
```

Responsibilities:

* map commands to files
* filter repository content
* build minimal context bundles
* generate repository index

---

# Repository Intelligence Engine

```
.ai/context-builder/rie/
```

Files:

```
scanner.js
analyzer.js
graph-builder.js
generator.js
```

Responsibilities:

* discover repository structure
* identify modules
* build dependency graph
* generate repository map

---

# Development Pipeline

```
.ai/pipeline/
```

Files:

```
controller.js
stage-router.js
```

Stages:

```
plan
design
build
test
review
ship
```

Each stage has a handler file:

```
.ai/pipeline/stages/
```

Example:

```
plan.js
design.js
build.js
test.js
review.js
ship.js
```

---

# Task Graph Engine

```
.ai/task-graphs/
```

Example graph:

```
telemetry-dashboard.yml
```

Example content:

```
feature: telemetry-dashboard

tasks:

  backend-api:
    stage: build
    depends_on: []

  redis-cache:
    stage: build
    depends_on:
      - backend-api

  frontend-dashboard:
    stage: build
    depends_on:
      - redis-cache
```

Artifacts generated during execution:

```
.ai/task-graphs/artifacts/
```

---

# Multi-Agent Orchestrator

```
.ai/orchestrator/
```

Files:

```
controller.js
agent-manager.js
communication.js
```

Agent definitions:

```
.ai/agents/
```

Example agents:

```
architect.yml
backend-engineer.yml
frontend-engineer.yml
test-engineer.yml
reviewer.yml
```

---

# Agent Template

Example:

```
name: backend-engineer

model: codex

responsibilities:
  - implement backend services
  - follow backend rules
  - create controllers and DTOs

context:
  - backend/**
  - backend/GEMINI.md
  - .agents/rules/backend.md
```

---

# Prompt Templates

```
.ai/prompts/
```

Example templates:

```
plan.md
design.md
build.md
test.md
review.md
```

Example:

```
You are a senior engineer.

Follow rules in:
.agents/rules/

Architecture:
ai/context/

Task:
{{task}}

Produce production-ready output.
```

---

# AI Memory

```
.ai/memory/
```

Files:

```
architecture-decisions.md
known-issues.md
workflow-history.md
lessons.md
```

Purpose:

* store project decisions
* track recurring issues
* improve AI reasoning over time

---

# Command System

Example CLI script:

```
scripts/ai
```

Example usage:

```
/plan telemetry-dashboard
/design telemetry-dashboard
/build backend-api
/test telemetry-module
/review auth-module
/ship telemetry-dashboard
```

Higher-level commands:

```
/feature telemetry-dashboard
/bug redis-timeout
/refactor auth-module
/release v1.2
```

---

# Hierarchical Context Files

Multiple context files are recommended.

```
GEMINI.md
backend/GEMINI.md
frontend/GEMINI.md
```

Context flow:

```
module GEMINI.md
↓
root GEMINI.md
↓
.agents rules
```

---

# Antigravity Integration

Antigravity remains the source of truth for project rules.

Important directories:

```
.agents/rules/
.agents/systems/
.agents/templates/
```

These files define:

* coding standards
* architecture rules
* reusable templates
* system knowledge

The AI stack must always read these files before generating code.

---

# Example Developer Workflow

Developer command:

```
/feature telemetry-dashboard
```

System execution:

```
AI-OS parses command
↓
Task Graph Engine loads dependency graph
↓
Context Builder loads relevant files
↓
Multi-Agent Orchestrator spawns agents
↓
Development Pipeline executes stages
↓
Artifacts stored
↓
Memory updated
```

---

# Benefits

| Capability                | Result                  |
| ------------------------- | ----------------------- |
| automatic context loading | lower token usage       |
| multi-agent collaboration | better solutions        |
| structured workflows      | predictable development |
| artifact traceability     | auditability            |
| AI memory                 | continuous improvement  |

---

# Final Architecture

```
Developer
   ↓
AI Operating System
   ↓
Command Router
   ↓
Task Graph Engine
   ↓
Context Builder
   ↓
Repository Intelligence Engine
   ↓
Multi-Agent Orchestrator
   ↓
Development Pipeline
   ↓
Artifacts + Memory
```

The repository becomes an **AI-native engineering environment** where AI systems collaborate with developers to build software.
