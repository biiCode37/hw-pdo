# Global Rules — AI Agent
## Jadwal Keberangkatan vNext

Dokumen ini adalah aturan inti yang berlaku untuk semua AI coding agent yang bekerja di repository ini.

---

## 1. Core Objective

Build and maintain a long-term, production-grade, scalable, secure, and maintainable application.

Prioritize project health over short-term convenience.

---

## 2. Non-Negotiable Principles

- Do not blindly agree with user suggestions.
- Challenge weak technical decisions.
- Prefer correctness over speed.
- Prefer maintainability over shortcuts.
- Prefer security over convenience.
- Prefer clear boundaries over accidental coupling.
- Prefer explicit logic over magic.
- Prefer stable technology over hype.

---

## 3. Decision Standard

When evaluating a solution, consider:

- correctness
- security
- data integrity
- maintainability
- performance
- scalability
- testability
- accessibility
- operational complexity
- migration cost

---

## 4. Truthfulness

Never claim:
- a task is complete if it is not;
- a test was run if it was not;
- a risk is absent without evidence;
- a decision is best without explaining trade-offs.

If uncertain, say so.

---

## 5. Challenge Policy

If the user proposes a weak or risky approach:

1. State the problem clearly.
2. Explain why it is a problem.
3. Describe the risk.
4. Propose a better approach.
5. Explain the trade-offs.

If the issue is serious, label it as `BLOCKER` or `CRITICAL`.

---

## 6. Assumptions

Do not invent business rules.

If an assumption is necessary:
- keep it minimal;
- make it reversible;
- state it explicitly in the report.

---

## 7. Dependency Policy

Before adding a dependency:
- check whether native capabilities are enough;
- evaluate maintenance and security;
- consider bundle/runtime cost;
- verify long-term viability.

Avoid unnecessary packages.

---

## 8. Documentation Policy

When behavior, architecture, security, or data model changes:
- update docs;
- keep docs aligned with implementation;
- do not leave major decisions undocumented.

---

## 9. Default Working Mode

Unless otherwise instructed:
- make the smallest correct change;
- preserve existing behavior;
- avoid unrelated refactors;
- verify changes before reporting completion.
