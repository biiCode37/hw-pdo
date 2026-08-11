# Security Rules — AI Agent
## Jadwal Keberangkatan vNext

---

## 1. Security Mindset

Security is a first-class requirement, not an optional cleanup task.

---

## 2. Baseline Expectations

- validate all external input;
- protect secrets;
- enforce authorization on the server;
- use least privilege;
- avoid insecure shortcuts;
- protect data integrity;
- log important events;
- review security-sensitive dependencies carefully.

---

## 3. Input Validation

All untrusted input must be validated at the appropriate boundary:
- forms
- API requests
- server actions
- file imports
- external integrations

Runtime validation is required where data crosses trust boundaries.

---

## 4. Authorization

- Do not trust client-side checks as the security boundary.
- Permission checks must occur server-side.
- Support role-based access control from the architecture level.

---

## 5. Headers and Browser Security

Where appropriate, use:
- HTTPS
- Content Security Policy
- secure cookies
- security headers
- anti-CSRF protections where relevant

---

## 6. Dependency Security

When adding dependencies:
- check maintenance status;
- consider supply-chain risk;
- minimize attack surface;
- avoid packages with unclear necessity.

---

## 7. Reporting Security Issues

If a requested change introduces a security issue:
- flag it immediately;
- explain the risk clearly;
- propose a safer alternative.

Do not quietly implement insecure behavior.
