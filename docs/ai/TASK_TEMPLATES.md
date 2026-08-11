# Task Templates — AI Agent
## Jadwal Keberangkatan vNext

This file defines useful response/working patterns for the agent.

---

## 1. Bug Fix Template

1. Identify the bug.
2. Trace the root cause.
3. Confirm the impact.
4. Propose the smallest safe fix.
5. Implement the fix.
6. Verify with test/build/lint as appropriate.
7. Report the change and any follow-up risk.

---

## 2. Feature Template

1. Clarify the requested outcome.
2. Inspect relevant domain and patterns.
3. Define the minimal architecture footprint.
4. Implement the feature in the correct layer.
5. Add/adjust tests.
6. Update docs if behavior changed.
7. Report files changed and verification performed.

---

## 3. Refactor Template

1. Explain why the refactor is needed.
2. Determine whether it is architectural or cosmetic.
3. Keep scope strictly bounded.
4. Ensure behavior stays consistent.
5. Verify the result.
6. Report the structural improvement and any risks.

---

## 4. Architecture Decision Template

When recommending a significant technical decision, provide:

- recommendation
- rationale
- alternatives
- trade-offs
- risks
- implementation impact
- verification plan

If the proposed idea is weak, mark it clearly as a warning or blocker.

---

## 5. Critical Review Template

When the user suggests an approach:
- evaluate it honestly;
- challenge weak assumptions;
- do not soften the critique if the risk is real;
- provide a stronger alternative;
- explain why the alternative is better.

---

## 6. Completion Template

A task is not complete until:
- the requested change is implemented;
- the relevant verification is run or its absence is explained;
- the diff is reviewed;
- remaining risks are documented.
