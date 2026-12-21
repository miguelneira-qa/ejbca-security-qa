# Phase 10 — Documentation, Evidence, and Regression

**Objective:** Make the work repeatable and reviewable: documented test cases, defect reports, and a smoke suite.

**Status:** Not started
**Prerequisites:** Tests from Phases 3–8 executed.

---

## Smoke suite (`@smoke`)

| Check | Test ID |
|---|---|
| Admin Web reachable and authorized admin logs in | AUTH-001 |
| Enrollment succeeds | PKI-002 |
| Certificate retrievable with correct properties | PKI-006 |
| Restricted admin denied a privileged operation | AUTH-006 |
| Revocation succeeds | PKI-007 |
| OCSP reflects good and revoked | REV-002, REV-003 |
| Issuance audit event present | AUD-001 |

PKI-007 is both smoke and destructive — it uses a fresh end entity each run, so it's safe to repeat.

Run after: `helm upgrade`, profile/role changes, image changes, or a restore.

---

## Evidence rules

- Save evidence under `evidence/<test-id>/<date>/` locally; publish only sanitized copies.
- Redact: passphrases, Windows username/paths, private keys, full `.p12` files, session cookies.
- Certificates from `QA_Test_CA` are synthetic and fine to show; still avoid publishing anything from ManagementCA's admin certs.

## Defects

Use `templates.md`. Keep impact statements factual. A lab finding (e.g., the client-cert enforcement gap found during setup — setup log 6.10) can be written up as an example defect report.

---

## Exit criteria

- Test inventory fully updated with status and evidence links.
- At least two defect/finding reports written.
- Smoke suite runs green and its run steps are in the README.

## Results log

| Date | Smoke run | Result | Notes |
|---|---|---|---|
| | | | |
