# Database Rules — AI Agent
## Jadwal Keberangkatan vNext

---

## 1. Database Direction

Use PostgreSQL as the primary persistent data store unless a later decision explicitly changes this.

---

## 2. Access Rules

- The UI must not talk to the database directly.
- All database access must go through repositories or service boundaries.
- Queries should be parameterized or type-safe.
- Secrets must never be exposed to client-side code.

---

## 3. Schema Rules

- Use migrations for schema changes.
- Do not casually rewrite applied migrations.
- Keep constraints explicit.
- Use indexes intentionally.
- Preserve data integrity.

---

## 4. Modeling Rules

Model business concepts clearly:
- routes
- units
- schedules
- dispatches
- users
- roles
- permissions
- audit logs
- app settings

Prefer explicit relational modeling over loosely structured blobs where data integrity matters.

---

## 5. Migration Rules

Database migrations must be:
- intentional;
- reversible when practical;
- reviewed for destructive impact;
- compatible with the migration strategy of the project.

Never make destructive schema changes without explicit awareness of the impact.

---

## 6. Offline/Data Sync

If local persistence or sync is used:
- define source of truth clearly;
- do not let offline state silently override server truth;
- define conflict handling explicitly;
- document sync boundaries.

---

## 7. Data Integrity

Protect:
- uniqueness
- referential integrity
- timestamps
- auditability
- consistency across related entities
