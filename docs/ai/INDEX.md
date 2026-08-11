# AI Engineering Documentation Index

> **Project:** Jadwal Keberangkatan vNext  
> **Status:** Draft / Provisional v0.1  
> **Purpose:** Navigation index for AI-agent engineering instructions.

The root `AGENTS.md` is the primary entry point. This directory contains detailed policies referenced by it.

## 1. Reading Order

```text
AGENTS.md
   ↓
GLOBAL_RULES.md
   ↓
WORKFLOW.md
   ↓
Relevant policy documents
   ↓
Task-specific instructions
```

Always read `GLOBAL_RULES.md` and `WORKFLOW.md`. Read other documents according to the task.

## 2. Document Map

| Document | Purpose | When Required |
|---|---|---|
| `GLOBAL_RULES.md` | Core engineering principles and agent behavior | Always |
| `WORKFLOW.md` | Inspect → plan → implement → verify workflow | Always |
| `ARCHITECTURE_RULES.md` | Architecture, boundaries and layering | Architecture/code structure |
| `DATABASE_RULES.md` | Database, schema, migration and persistence | Database/data changes |
| `SECURITY_RULES.md` | Security baseline | Auth, API, data, dependencies, infrastructure |
| `TESTING_RULES.md` | Testing and verification | Feature, bug fix, refactor |
| `UI_UX_RULES.md` | UI, UX, accessibility and responsiveness | Frontend/UI work |
| `MIGRATION_RULES.md` | Legacy-to-vNext migration rules | Migration/refactor work |
| `TASK_TEMPLATES.md` | Patterns for common engineering tasks | Non-trivial tasks |

## 3. Example Policy Set

For an authenticated schedule-management feature:

```text
AGENTS.md
  +
GLOBAL_RULES.md
  +
WORKFLOW.md
  +
ARCHITECTURE_RULES.md
  +
DATABASE_RULES.md
  +
SECURITY_RULES.md
  +
TESTING_RULES.md
```

## 4. Authority

When documents conflict, use this provisional order:

```text
Explicit project requirement
        ↓
Final ADR / locked architecture decision
        ↓
Root AGENTS.md
        ↓
Domain-specific AGENTS.md
        ↓
docs/ai policies
        ↓
General agent preference
```

Do not silently resolve genuine contradictions. Flag them and identify the document that needs correction.

## 5. Scope of This Directory

This directory is the AI engineering control plane. It should contain durable rules and repeatable policies, not temporary task notes.

## 6. Versioning

These documents are provisional v0 and must be reviewed after:

1. legacy discovery;
2. feature/behavior inventory;
3. domain modeling;
4. data modeling;
5. architecture lock;
6. ADR finalization;
7. security baseline;
8. testing strategy finalization.

During review, remove duplication, resolve conflicts, replace assumptions with confirmed decisions, and add only rules that are actually needed.

## 7. Possible Future Policies

Add these only when the project requires an independent policy boundary:

- `PERFORMANCE_RULES.md`
- `OBSERVABILITY_RULES.md`
- `API_RULES.md`
- `PWA_RULES.md`
- `ACCESSIBILITY_RULES.md`
- `DEPLOYMENT_RULES.md`
- `CI_CD_RULES.md`
- `DEPENDENCY_RULES.md`
