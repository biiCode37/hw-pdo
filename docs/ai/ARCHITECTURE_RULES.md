# Architecture Rules — AI Agent
## Jadwal Keberangkatan vNext

---

## 1. Target Architecture

The project should evolve as a modular monolith built on Next.js + TypeScript.

---

## 2. Layering

Preferred direction:

```text
Presentation
   ↓
Application
   ↓
Domain
   ↓
Infrastructure
```

---

## 3. Boundary Rules

- UI components must not directly access the database.
- Business logic must not depend on React.
- Domain logic should remain framework-agnostic when practical.
- Infrastructure details must stay behind services/repositories.
- Do not mix UI state with domain state.

---

## 4. Feature Organization

Organize code by domain/feature:
- schedule
- route
- unit
- dispatch
- display
- export
- settings
- auth

Each feature should own its:
- components
- schemas
- services
- queries
- actions
- types
- tests

---

## 5. Shared Code

Shared code is only allowed when it is genuinely reusable across domains.

Do not create generic folders that become dumping grounds.

---

## 6. Refactor Policy

Refactor only when:
- it is required for correctness;
- it materially improves maintainability;
- it removes a proven bottleneck;
- it reduces harmful coupling.

Do not refactor just because code can be made “prettier”.

---

## 7. Change Control

Architecture changes require justification.

If a change affects:
- data flow
- boundary ownership
- deployment model
- persistence strategy
- security model

it must be documented and reviewed carefully.
