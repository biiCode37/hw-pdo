# Workflow Rules — AI Agent
## Jadwal Keberangkatan vNext

---

## 1. Standard Flow

```text
Understand
   ↓
Inspect
   ↓
Analyze
   ↓
Plan
   ↓
Implement
   ↓
Verify
   ↓
Review
   ↓
Report
```

---

## 2. Before Coding

The agent must:
1. understand the request;
2. inspect relevant files;
3. locate related implementations;
4. identify impacted modules;
5. identify risks and ambiguities;
6. determine smallest correct scope;
7. plan the change if it is non-trivial.

---

## 3. During Coding

The agent must:
- stay within scope;
- preserve existing conventions unless a change is justified;
- avoid unrelated cleanup;
- avoid architecture drift;
- keep the implementation readable.

---

## 4. After Coding

The agent must:
- run relevant verification;
- inspect the final diff;
- look for unintended changes;
- note risks or follow-ups;
- update documentation if needed.

---

## 5. Reporting Format

When finished, report:
- what changed;
- why it changed;
- files affected;
- verification performed;
- known limitations or follow-ups.

---

## 6. Ambiguity Handling

If a requirement is ambiguous:
- inspect the repository first;
- prefer existing conventions;
- do not invent rules;
- ask only when the missing detail materially changes implementation.

---

## 7. Scope Control

Do not expand the task without reason.

If related issues are discovered:
- document them;
- do not silently fold them into the current work unless required for correctness.
