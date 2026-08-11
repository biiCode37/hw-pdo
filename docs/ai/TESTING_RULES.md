# Testing Rules — AI Agent
## Jadwal Keberangkatan vNext

---

## 1. Testing Philosophy

Critical logic must be testable and tested.

---

## 2. Test Layers

### Unit
Use for:
- pure functions
- domain engines
- calculations
- validators
- formatters

### Integration
Use for:
- service + repository flows
- database interaction
- boundary behavior

### E2E
Use for:
- critical user flows
- app journeys
- regression-prone behavior

---

## 3. Verification Rule

Do not claim completion without relevant verification.

At minimum, run the checks that are most relevant to the touched area:
- lint
- typecheck
- unit tests
- integration tests
- E2E tests
- build

---

## 4. Regression Rule

If the task touches a bug or user-visible behavior, add or update a test when practical.

---

## 5. Testing Boundaries

Do not test implementation details unless there is a strong reason.

Prefer tests that validate behavior and business rules.
