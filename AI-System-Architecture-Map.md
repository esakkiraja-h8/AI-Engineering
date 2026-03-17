# AI System Architecture Map

## Purpose

This document provides a high-level structural overview of the AI-native development platform.

It defines how all subsystems interact:

* AI Operating System
* Automatic Context Builder
* Repository Intelligence Engine
* AI Development Pipeline
* Task Graph Engine
* Multi-Agent Orchestrator
* Antigravity rule system

The architecture map allows AI agents and developers to quickly understand how the system operates.

---

# System Layers

The AI platform is organized into layers.

```
Developer Interface Layer
AI Operating System Layer
Workflow Orchestration Layer
Intelligence Layer
Execution Layer
Knowledge Layer
```

Each layer has a specific responsibility.

---

# Layer 1 — Developer Interface

This layer exposes commands used by developers.

Example commands:

```
/plan feature
/build backend
/review module
/feature telemetry-dashboard
/bug redis-timeout
```

The developer never interacts with the lower layers directly.

---

# Layer 2 — AI Operating System

The AI Operating System acts as the control center.

Responsibilities:

* interpret developer commands
* choose correct workflows
* route tasks to subsystems
* maintain execution state

Components:

```
.ai/os/
 ├─ command-router
 ├─ workflow-router
 ├─ state-manager
 └─ memory-manager
```

---

# Layer 3 — Workflow Orchestration

This layer coordinates the execution of development tasks.

Components:

```
AI Development Pipeline
AI Task Graph Engine
AI Multi-Agent Orchestrator
```

Responsibilities:

* define execution stages
* manage dependencies
* coordinate AI agents

---

# AI Development Pipeline

Pipeline stages:

```
plan
design
build
test
review
ship
```

Each stage uses a specialized AI model.

---

# Task Graph Engine

The Task Graph Engine manages dependencies between tasks.

Example graph:

```
backend-api → redis-cache → frontend-dashboard
```

This ensures correct execution order.

---

# Multi-Agent Orchestrator

The orchestrator coordinates specialized AI agents.

Example agents:

```
architect
backend-engineer
frontend-engineer
test-engineer
reviewer
```

Each agent receives structured context and produces artifacts.

---

# Layer 4 — Intelligence Layer

This layer provides understanding of the repository.

Components:

```
Repository Intelligence Engine
Automatic Context Builder
```

---

# Repository Intelligence Engine

Responsibilities:

* scan repository structure
* detect modules
* build dependency graph
* generate repository map

Output:

```
.ai/context-builder/repo-map.json
```

---

# Automatic Context Builder

The context builder selects relevant files for AI tasks.

Example:

```
/build backend-api
```

Loaded context:

```
backend code
backend rules
architecture docs
relevant dependencies
```

This reduces token usage and improves accuracy.

---

# Layer 5 — Execution Layer

This layer executes AI tasks using specific models.

Model specialization:

| Task            | Model           |
| --------------- | --------------- |
| Planning        | Gemini          |
| Architecture    | Gemini          |
| Code generation | Codex           |
| Testing         | Codex           |
| Code review     | Claude          |
| Documentation   | Gemini / Claude |

---

# Layer 6 — Knowledge Layer

This layer stores project knowledge and rules.

Primary source:

```
.agents/
```

Key folders:

```
.agents/rules/
.agents/systems/
.agents/templates/
```

These contain:

* coding standards
* architecture rules
* system documentation
* reusable templates

---

# Information Flow

Example command:

```
/feature telemetry-dashboard
```

Execution flow:

```
Developer
   ↓
AI Operating System
   ↓
Workflow Router
   ↓
Task Graph Engine
   ↓
Automatic Context Builder
   ↓
Repository Intelligence Engine
   ↓
Multi-Agent Orchestrator
   ↓
AI Development Pipeline
   ↓
AI Models
   ↓
Artifacts Generated
```

---

# Artifact Storage

Generated artifacts are stored in:

```
.ai/artifacts/
```

Example:

```
.ai/artifacts/
 ├─ workflows/
 │   └─ telemetry-dashboard/
 │       ├─ plan.md
 │       ├─ design.md
 │       ├─ backend.diff
 │       ├─ frontend.diff
 │       ├─ tests.md
 │       └─ review.md
```

Artifacts allow traceability and debugging.

---

# System Memory

Persistent memory is stored in:

```
.ai/memory/
```

Examples:

```
architecture-decisions.md
known-issues.md
workflow-history.md
lessons.md
```

This allows AI systems to learn from past work.

---

# Example Execution Scenario

Developer runs:

```
/feature telemetry-dashboard
```

The system performs:

```
1. parse command
2. load task graph
3. identify modules
4. load relevant context
5. spawn AI agents
6. execute development pipeline
7. store artifacts
8. update memory
```

The entire process runs automatically.

---

# System Principles

The platform follows these core principles:

Context awareness
AI models always receive structured context.

Task specialization
Different models handle different responsibilities.

Workflow automation
Complex development tasks are executed through pipelines.

Traceability
All actions generate artifacts.

Knowledge reuse
Project memory improves future AI tasks.

---

# Future Expansion

Potential system expansions:

* IDE integration
* CI/CD automation
* multi-repository orchestration
* AI performance monitoring
* distributed AI development clusters

These extensions transform the system into a **fully autonomous AI engineering environment**.
