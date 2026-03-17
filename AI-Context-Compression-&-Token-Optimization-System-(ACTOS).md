# AI Context Compression & Token Optimization System (ACTOS)

## Purpose

The AI Context Compression & Token Optimization System ensures that AI models receive the most relevant repository information while staying within token limits.

This system works alongside:

* Automatic Context Builder
* Repository Intelligence Engine
* AI Development Pipeline
* Multi-Agent Orchestrator

Its goal is to maximize AI accuracy while minimizing token usage.

---

# Problem Statement

Large repositories contain thousands of files. Sending the entire codebase to the AI causes:

* token overflow
* slower responses
* irrelevant context
* reduced reasoning quality

The solution is a multi-stage context optimization pipeline.

---

# System Overview

```text
Repository
    │
    ▼
Repository Intelligence Engine
    │
    ▼
Automatic Context Builder
    │
    ▼
Context Compression System
    │
    ▼
Token Budget Manager
    │
    ▼
Optimized AI Context
```

---

# Context Optimization Stages

The system compresses context through several stages.

```text
File Selection
Dependency Expansion
Content Filtering
Semantic Compression
Token Budget Allocation
```

---

# Stage 1 — File Selection

The context builder selects relevant files based on the command.

Example:

```text
/build backend-api
```

Selected files:

```text
backend/src/controllers/*
backend/src/services/*
backend/src/models/*
.agents/rules/backend.md
backend/GEMINI.md
```

Irrelevant directories are excluded.

---

# Stage 2 — Dependency Expansion

Files referenced through imports are included automatically.

Example:

```text
telemetry.controller.ts
```

Imports:

```text
telemetry.service.ts
cache.service.ts
```

All related dependencies are added to the context.

---

# Stage 3 — Content Filtering

Large files are filtered to keep only meaningful sections.

Filtering rules:

Remove:

* comments unrelated to logic
* large logs
* unused imports
* generated code
* compiled artifacts

This stage reduces token usage significantly.

---

# Stage 4 — Semantic Compression

Long files may still exceed token limits.

Compression strategies include:

Function summarization
Only include function signatures and summaries.

Example:

Original:

```text
function calculateTelemetryStats(data) {
   ...200 lines...
}
```

Compressed:

```text
function calculateTelemetryStats(data)

Purpose: computes telemetry statistics for dashboard aggregation
```

This preserves intent without sending full code.

---

# Stage 5 — Token Budget Allocation

Each AI model has a token limit.

Example limits:

| Model  | Approx Context          |
| ------ | ----------------------- |
| Gemini | very large (~1M tokens) |
| Claude | ~200k tokens            |
| Codex  | ~128k tokens            |

The Token Budget Manager allocates tokens across context sections.

Example allocation:

```text
Architecture docs      10%
Rules                  10%
Relevant code          60%
Dependencies           10%
Task instructions      10%
```

This ensures important content is prioritized.

---

# Context Prioritization

Files are ranked by importance.

Priority levels:

1 — task-specific files
2 — direct dependencies
3 — architecture documentation
4 — coding rules
5 — related modules

Lower priority files are trimmed first.

---

# Context Structure

Final context sent to AI:

```text
Task Description
Project Architecture
Relevant Rules
Relevant Code
Dependencies
Optional Context
```

This ordering improves reasoning performance.

---

# Context Manifest

The final context bundle is recorded in a manifest file.

Location:

```text
.ai/context-builder/context-manifest.json
```

Example:

```json
{
  "task": "build backend-api",
  "files_loaded": [
    "backend/src/controllers/user.controller.ts",
    "backend/src/services/user.service.ts"
  ],
  "tokens_used": 42000
}
```

This allows debugging and optimization.

---

# Adaptive Compression

If token usage exceeds limits, additional compression occurs:

1. remove low priority files
2. summarize long files
3. compress architecture docs
4. remove optional dependencies

This ensures the AI request never fails due to token overflow.

---

# Incremental Context Updates

When running multi-stage pipelines, context can be reused.

Example pipeline:

```text
plan → design → build → test
```

Instead of rebuilding context each stage, the system reuses previous context and adds incremental updates.

This improves speed and consistency.

---

# Observability

Developers can inspect context generation.

Example commands:

```text
/context preview backend-api
/context stats
```

Output example:

```text
Files loaded: 12
Total tokens: 38k
Compression ratio: 62%
```

This allows tuning the system.

---

# Benefits

| Capability                   | Benefit               |
| ---------------------------- | --------------------- |
| smaller context              | faster AI responses   |
| better signal-to-noise ratio | improved reasoning    |
| token limit safety           | stable execution      |
| large repository support     | scalable AI workflows |

---

# Integration with Antigravity

The compression system must always preserve:

```text
.agents/rules/*
.agents/systems/*
```

These files represent the authoritative project knowledge and should never be removed during compression.

---

# Future Extensions

Potential enhancements include:

* semantic code embeddings
* vector-based context retrieval
* code similarity search
* cross-repository context sharing

These improvements would allow AI systems to operate effectively even on extremely large repositories.
