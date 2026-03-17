# Repository Intelligence Engine (RIE)

## Purpose

The Repository Intelligence Engine automatically analyzes the project structure and generates a machine-readable map of the repository.

This map allows the Automatic Context Builder to load only the relevant files for a given task, improving:

* token efficiency
* response speed
* AI accuracy
* navigation in large repositories

Instead of manually maintaining context maps, the system automatically discovers the repository structure.

---

# System Overview

The Repository Intelligence Engine works in three stages.

```
Repository Scanner
       │
       ▼
Structure Analyzer
       │
       ▼
Repository Map Generator
```

Output:

```
.ai/context-builder/repo-map.json
```

---

# Directory Structure

Create the following components.

```
.ai/context-builder/
 ├─ rie/
 │   ├─ scanner.js
 │   ├─ analyzer.js
 │   ├─ graph-builder.js
 │   └─ generator.js
 │
 ├─ repo-map.json
 └─ context-map.yml
```

---

# Stage 1: Repository Scanner

The scanner walks through the repository and records file locations.

Example responsibilities:

* discover folders
* detect source files
* skip irrelevant directories

Ignored directories:

* node_modules
* build
* dist
* .git

Example pseudocode:

```
scan(directory):
    for each file in directory:
        if ignored(file):
            continue

        record(file)
```

Output example:

```
{
  "files": [
    "backend/src/app.service.ts",
    "backend/src/controllers/user.controller.ts",
    "frontend/components/navbar.tsx"
  ]
}
```

---

# Stage 2: Structure Analyzer

The analyzer identifies key components in the repository.

It classifies files into categories such as:

| Component     | Example               |
| ------------- | --------------------- |
| Services      | `*.service.ts`        |
| Controllers   | `*.controller.ts`     |
| Modules       | `*.module.ts`         |
| Routes        | API route definitions |
| Models        | database schema       |
| UI Components | React/Vue components  |

Example output:

```
{
  "services": [
    "backend/src/services/user.service.ts"
  ],
  "controllers": [
    "backend/src/controllers/user.controller.ts"
  ],
  "models": [
    "backend/src/models/user.model.ts"
  ]
}
```

---

# Stage 3: Dependency Graph Builder

The dependency graph identifies how files are connected.

Example relationships:

```
controller → service → repository → database
```

Example graph:

```
{
  "telemetry.controller.ts": [
    "telemetry.service.ts"
  ],
  "telemetry.service.ts": [
    "redis-cache.service.ts",
    "telemetry.repository.ts"
  ]
}
```

This graph allows the context builder to automatically include dependencies.

---

# Stage 4: Repository Map Generator

The generator combines all analysis into a single map.

Output file:

```
.ai/context-builder/repo-map.json
```

Example:

```
{
  "modules": {
    "backend-api": {
      "controllers": [
        "backend/src/controllers/user.controller.ts"
      ],
      "services": [
        "backend/src/services/user.service.ts"
      ],
      "models": [
        "backend/src/models/user.model.ts"
      ]
    }
  }
}
```

---

# Integration with Context Builder

The Automatic Context Builder reads the repository map.

Example command:

```
/build backend-api
```

Execution process:

```
find module "backend-api"
load controllers
load services
load models
load dependencies
load rules
load architecture docs
```

This produces a precise context bundle.

---

# Example Command Flow

```
/build backend-api
```

Process:

```
Command Router
      │
      ▼
Context Builder
      │
      ▼
Repository Map
      │
      ▼
Relevant files discovered
      │
      ▼
Context bundle created
      │
      ▼
AI model invoked
```

---

# Smart Dependency Loading

If a controller imports a service, the engine loads both.

Example:

```
telemetry.controller.ts
    imports telemetry.service.ts
```

Both files are added to the AI context.

---

# Automatic Context Map Generation

Instead of manually maintaining:

```
context-map.yml
```

the engine generates it dynamically.

Example generated mapping:

```
backend-api:
  controllers:
    - backend/src/controllers/*.ts
  services:
    - backend/src/services/*.ts
  models:
    - backend/src/models/*.ts
```

---

# Example Developer Commands

```
/plan telemetry-module
/build backend-api
/review backend
/fix redis-connection
```

The system automatically determines which files should be loaded.

---

# Continuous Map Updates

The repository map should update automatically.

Trigger events:

* new file added
* module created
* dependency changed

Possible implementations:

* git hook
* npm script
* CI pipeline

Example:

```
npm run update-repo-map
```

---

# Benefits

The Repository Intelligence Engine provides:

| Capability                | Benefit                 |
| ------------------------- | ----------------------- |
| Automatic context mapping | no manual configuration |
| Dependency discovery      | accurate AI reasoning   |
| Large repository support  | scalable                |
| Faster AI responses       | smaller context         |

---

# Future Extensions

Possible improvements:

* API route detection
* database migration analysis
* GraphQL schema discovery
* microservice boundary detection
* code ownership mapping

These features allow the AI to behave more like a **full development team member** rather than a simple coding assistant.
