# EJBCA Security QA & Playwright Automation — Index

**Project type:** Personal security QA learning lab and automation portfolio
**Platform:** EJBCA Enterprise 9.9.0 on kind (Podman, Windows), MariaDB
**Automation:** Playwright + TypeScript
**Supporting tools:** OpenSSL, curl, Postman, browser dev tools

**Goal:** Build practical, demonstrable experience testing PKI workflows, authentication, authorization, certificate validation, revocation, and auditability — extending an existing QA and Playwright background into security-focused testing.

> **Portfolio honesty:** This is a personal lab / independent project. Do not present it as commercial security testing or penetration-testing experience. Resume bullets reflect only completed, verified work.

---

## How to use these files

| File | Contents | Changes how often |
|---|---|---|
| `00-index.md` | This page: goals, safety rules, phase status | When a phase changes status |
| `01-lab-environment.md` | Actual lab values, readiness checklist, security state | Whenever the lab changes |
| `02-test-inventory.md` | Every test ID, status, automation, evidence | Every work session |
| `phase-NN-*.md` | Plan, how-to notes, and a results log per phase | While working that phase |
| `templates.md` | Test case and defect report templates | Rarely |
| `EJBCA-kind-lab-setup.md` | Original build log and troubleshooting history | Rebuilds only |

**Working rule:** when starting a session, say which phase you're on. Record actual results in that phase's *Results log* and update `02-test-inventory.md`. Keep this index as links and status only — no duplicated content.

---

## Phase status

| Phase | File | Status |
|---|---|---|
| 1 — Environment & readiness | `phase-01-environment.md` | Done 2026-12-23 (R1–R7; database restore not tested) |
| 2 — Profiles, test CA, end entities | `phase-02-profiles.md` | Done 2026-12-23 (CFG-001 to CFG-004 passed; optional profiles deferred to Phase 5) |
| 3 — Enrollment & lifecycle | `phase-03-enrollment-lifecycle.md` | In progress (manual cycle passed 2026-12-26, PKI-001 to PKI-010 all passed manually as of 2026-12-29; API automation remains) |
| 4 — Authentication & authorization | `phase-04-authn-authz.md` | Not started (AUTH-003 and AUTH-004 passed manually during R7) |
| 5 — Certificate validation & trust | `phase-05-validation-trust.md` | Not started |
| 6 — Revocation, CRL, OCSP | `phase-06-revocation.md` | Not started |
| 7 — Audit logging | `phase-07-audit.md` | Not started |
| 8 — Policy enforcement (negative) | `phase-08-policy-enforcement.md` | Not started |
| 9 — Playwright architecture | `phase-09-playwright-architecture.md` | Not started (can run alongside 3–8) |
| 10 — Documentation & regression | `phase-10-regression.md` | Not started |
| 11 — Portfolio & resume | `phase-11-portfolio.md` | Not started |

Statuses: Not started / In progress / Done / Blocked. The schedule is milestone-based, not week-based.

---

## Objectives

1. Explain PKI concepts and certificate lifecycle operations.
2. Configure test CAs, certificate profiles, and end-entity profiles.
3. Test successful and unsuccessful enrollment.
4. Verify certificate-based authentication and role-based authorization, at both the TLS (nginx) and EJBCA role layers.
5. Validate X.509 certificates and chains, including against a real relying party.
6. Test revocation, CRLs, and OCSP.
7. Verify security audit events, independently of the UI.
8. Automate selected UI and API workflows with Playwright.
9. Maintain repeatable test data, evidence, and a smoke suite.
10. Document the work well enough to discuss in an interview.

---

## Safety and isolation rules

- Keep ManagementCA and the SuperAdmin certificate intact. SuperAdmin is for manual recovery only, never automation.
- Use `QA_Test_CA` (Phase 2) for certificates you will revoke, expire, or break.
- No production certificates, credentials, keys, or real personal information.
- Back up before significant configuration changes (see `01-lab-environment.md`).
- Never commit private keys, `.p12` files, passwords, tokens, browser storage state, or unredacted certificate material.
- Test only systems you own.
- Destructive tests (revocation, CA/profile changes) are isolated and tagged `@destructive`.

---

## First milestone

One end-to-end scenario before broad automation:

1. Enroll a certificate for a dedicated test end entity from `QA_Test_CA`.
2. Capture serial, subject, issuer; inspect with OpenSSL.
3. Attempt a restricted operation with a lower-privilege admin cert (expect denial).
4. Revoke with an authorized admin cert; verify status via OCSP or REST.
5. Locate the audit records (UI and database).
6. Save sanitized evidence; automate the stable parts with Playwright.

Covered by: PKI-002, PKI-006, AUTH-006, PKI-007, REV-003, AUD-001, AUD-002.

---

## Concepts glossary

| Concept | QA relevance |
|---|---|
| PKI | Framework for managing digital identities and trust |
| CA / RA | Issues and signs certificates / handles enrollment and registration |
| X.509 certificate | Digital identity plus public key |
| CSR (PKCS#10) | Request containing a public key and requested identity |
| Certificate profile | Rules for certificate contents (key types, validity, KU/EKU) |
| End-entity profile | Rules for who can enroll and with what subject data |
| Certificate chain | Leaf → intermediate → root trust path |
| Key Usage / Extended Key Usage | Permitted certificate purposes |
| CRL / OCSP | Published revocation list / online status protocol |
| mTLS | TLS where the client also presents a certificate — how EJBCA admins authenticate |
| RBAC | Role-based access control; in EJBCA, roles match admin certs by attributes (e.g., CN, serial) |
| Audit log | Records security-relevant actions |

---

## References

- EJBCA documentation: https://docs.keyfactor.com/ejbca/
- EJBCA REST interface: https://docs.keyfactor.com/ejbca/latest/ejbca-rest-interface
- EJBCA container docs: https://docs.keyfactor.com/container/latest/ejbca/
- Playwright: https://playwright.dev/docs/intro
- Playwright API testing: https://playwright.dev/docs/api-testing
- Playwright client certificates: https://playwright.dev/docs/api/class-browser#browser-new-context-option-client-certificates
- OpenSSL: https://docs.openssl.org/
- RFC 5280 (X.509 / CRL profile): https://www.rfc-editor.org/rfc/rfc5280
- RFC 6960 (OCSP): https://www.rfc-editor.org/rfc/rfc6960
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- NIST SP 800-57 Part 1: https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final

Verify endpoint paths, UI navigation, and options against docs for 9.9.0.
