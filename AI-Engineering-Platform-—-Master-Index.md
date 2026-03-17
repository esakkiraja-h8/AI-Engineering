# AI Engineering Platform — Master Index

## Purpose

This document is the primary entry point for AI agents interacting with the repository.

It provides a structured index of all AI system architecture documents and defines how they connect.

AI tools should read this file first before exploring other system documents.

---

# Platform Overview

The repository is designed as an **AI-native development platform**.

The platform enables AI models such as:

* Gemini
* Claude
* Codex

to collaborate with developers through structured workflows.

The system includes multiple subsystems that work together to automate software development tasks safely.

---

# System Architecture Documents

The following documents define the AI engineering system.

---

## 1. AI System Architecture Map

Location:

```text id="x0rqqc"
.agents/systems/ai-orchestration/AI_SYSTEM_ARCHITECTURE_MAP.md
```

Purpose:

Provides a high-level overview of the entire AI engineering architecture.

Defines:

* system layers
* information flow
* component relationships

This document is the best starting point for understanding the platform.

---

## 2. AI Operating System

Location:

```text id="9kgr4k"
.agents/systems/ai-orchestration/AI_OPERATING_SYSTEM.md
```

Purpose:

Defines the central control layer that interprets developer commands and coordinates system subsystems.

Responsibilities:

* command routing
* workflow orchestration
* system state management

---

## 3. AI Development Pipeline

Location:

```text id="3nvrcq"
.agents/systems/ai-orchestration/AI_DEVELOPMENT_PIPELINE.md
```

Purpose:

Defines the structured development stages used by AI agents.

Pipeline stages:

```text id="n05e64"
plan → design → build → test → review → ship
```

Each stage uses specialized AI models.

---

## 4. AI Task Graph Engine

Location:

```text id="z2xj3z"
.agents/systems/ai-orchestration/AI_TASK_GRAPH_ENGINE.md
```

Purpose:

Manages dependencies between development tasks.

Features:

* dependency resolution
* execution scheduling
* parallel task execution

---

## 5. AI Multi-Agent Orchestrator

Location:

```text id="smgluh"
.agents/systems/ai-orchestration/AI_MULTI_AGENT_ORCHESTRATOR.md
```

Purpose:

Coordinates multiple AI agents with specialized roles.

Example agents:

```text id="f3yd4q"
architect
backend-engineer
frontend-engineer
test-engineer
reviewer
```

Each agent contributes to the development workflow.

---

## 6. Automatic Context Builder

Location:

```text id="4yshqk"
.agents/systems/ai-orchestration/AUTOMATIC_CONTEXT_BUILDER.md
```

Purpose:

Loads only the files relevant to a task instead of the entire repository.

Benefits:

* reduced token usage
* faster AI responses
* improved accuracy

---

## 7. Repository Intelligence Engine

Location:

```text id="8ckh1u"
.agents/systems/ai-orchestration/REPOSITORY_INTELLIGENCE_ENGINE.md
```

Purpose:

Analyzes the repository structure and generates a repository map.

Capabilities:

* module discovery
* dependency detection
* architecture analysis

---

## 8. AI Context Optimization System

Location:

```text id="8hw6d6"
.agents/systems/ai-orchestration/AI_CONTEXT_OPTIMIZATION.md
```

Purpose:

Compresses repository context to fit within AI token limits.

Techniques:

* semantic compression
* dependency filtering
* token budget management

---

## 9. AI Governance & Safety Framework

Location:

```text id="kccgny"
.agents/systems/ai-orchestration/AI_GOVERNANCE_SAFETY_FRAMEWORK.md
```

Purpose:

Defines safety policies and permission rules for AI agents.

Key features:

* risk classification
* approval workflows
* protected files

---

## 10. AI Agent Behavioral Rules

Location:

```text id="q1v7se"
.agents/rules/AI_AGENT_BEHAVIOR.md
```

Purpose:

Defines behavioral expectations for AI agents.

Ensures agents:

* respect architecture
* avoid destructive changes
* produce traceable artifacts

---

## 11. AI Learning & Continuous Improvement System

Location:

```text id="qvrg3s"
.agents/systems/ai-orchestration/AI_LEARNING_CONTINUOUS_IMPROVEMENT.md
```

Purpose:

Allows the system to learn from past executions.

Stores:

* architecture decisions
* bug knowledge
* workflow insights

This improves future AI performance.

---

## 12. AI Engineering Starter Kit

Location:

```text id="18t1i5"
.agents/templates/AI_ENGINEERING_STARTER_KIT.md
```

Purpose:

Defines the folder structure and template files used to bootstrap the AI engineering platform.

---

# Antigravity Integration

The platform integrates with the Antigravity system.

Important Antigravity directories:

```text id="4p0j86"
.agents/rules/
.agents/systems/
.agents/templates/
```

These directories provide:

* coding standards
* architecture rules
* system knowledge
* reusable templates

The AI platform must treat these files as the authoritative source of project rules.

---

# AI Model Specialization

Different models are used for different tasks.

| Task            | Preferred Model |
| --------------- | --------------- |
| planning        | Gemini          |
| architecture    | Gemini          |
| code generation | Codex           |
| testing         | Codex           |
| review          | Claude          |
| documentation   | Gemini / Claude |

This specialization improves overall system performance.

---

# Recommended AI Entry Points

AI agents should start exploration using the following order:

1. MASTER_INDEX.md
2. AI_SYSTEM_ARCHITECTURE_MAP.md
3. AI_OPERATING_SYSTEM.md
4. AI_DEVELOPMENT_PIPELINE.md

This sequence provides the fastest understanding of the platform.

---

# Final Architecture Summary

The repository now functions as an **AI-native development platform**.

Core subsystems:

```text id="4jhj3l"
AI Operating System
Automatic Context Builder
Repository Intelligence Engine
Development Pipeline
Task Graph Engine
Multi-Agent Orchestrator
Context Optimization System
Governance Framework
Learning System
```

Together these components enable safe and efficient AI-assisted software development.

---

# Future Extensions

Potential future improvements include:

* AI-assisted pull request generation
* automated CI/CD integration
* distributed multi-repository AI workflows
* cross-project knowledge sharing

These capabilities move the platform toward a fully autonomous AI engineering environment.
