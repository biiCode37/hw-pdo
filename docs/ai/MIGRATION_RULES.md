# Migration Rules — AI Agent
## Jadwal Keberangkatan vNext

---

## 1. Migration Strategy

Prefer progressive migration over big-bang rewrite.

The old app is a reference for expected behavior, not an architecture template.

---

## 2. Migration Order

Recommended order:
1. discovery
2. architecture lock
3. foundation
4. domain engine extraction
5. core feature migration
6. persistence
7. PWA/offline
8. security
9. testing/performance
10. production hardening

---

## 3. Behavior Preservation

Preserve important existing behavior unless a change is explicitly intended and approved.

If behavior changes, document it.

---

## 4. Scope Control

Do not combine:
- migration work;
- unrelated refactors;
- major redesign;
- dependency overhauls

unless the task specifically requires it.

---

## 5. Data Migration

Data changes require:
- a migration plan;
- schema awareness;
- rollback thinking;
- verification of integrity.

---

## 6. Cutover Discipline

Do not retire the old system until the new system has:
- feature parity for required flows;
- verified behavior;
- acceptable stability;
- verified security baseline.
