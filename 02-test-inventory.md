# Test Inventory

Single list of every test. Update Status, Automated, and Evidence after each session. Detailed steps and results live in the phase files.

**Columns**
- **Oracle:** where the expected result comes from — `Config` (your profile/role settings), `Docs` (EJBCA documentation), `RFC5280` / `RFC6960`, or `Policy` (a policy you defined in the phase file).
- **Layer:** for auth tests, which layer should reject — `nginx` (TLS handshake) or `EJBCA` (role check). Blank if not applicable.
- **Status:** Not Run / Pass / Fail / Blocked.
- **Automated:** No / UI / API / CLI (OpenSSL script).
- **Tags:** `@smoke`, `@destructive`.

---

## Phase 2 — Profiles and configuration

| ID | Scenario | Expected | Oracle | Status | Automated | Evidence | Tags |
|---|---|---|---|---|---|---|---|
| CFG-001 | Create `QA_Test_TLS_Client` certificate profile | Saves successfully | Docs | Pass (manual) | No | Phase 2 results log, 2026-12-23 | |
| CFG-002 | Create `QA_Test_User` end-entity profile referencing permitted CA/profile | Saves successfully | Docs | Pass (manual) | No | Phase 2 results log, 2026-12-23 | |
| CFG-003 | Create `QA_Test_CA` (issuing/test CA) | CA active, cert chains to expected root | Docs | Pass (manual) | No | Phase 2 results log, 2026-12-23 | |
| CFG-004 | Issued certificate properties match profile | KU/EKU, validity, key, SAN match configured values | Config | Pass (manual, `qa-user-001`) | No | Phase 2 results log, 2026-12-23 | |

## Phase 3 — Enrollment and lifecycle

| ID | Scenario | Expected | Oracle | Status | Automated | Evidence | Tags |
|---|---|---|---|---|---|---|---|
| PKI-001 | Create valid test end entity | Entity created, status New | Docs | Pass (manual) | No | Phase 3 results log, 2026-12-26 | |
| PKI-002 | Enroll with valid username, enrollment code, permitted profile | Certificate issued | Docs | Pass (manual) | No | Phase 3 results log, 2026-12-26 | @smoke |
| PKI-003 | Enroll with invalid username | Rejected | Docs | Pass (manual) | No | Phase 3 results log, 2026-12-26 | |
| PKI-004 | Enroll with incorrect enrollment code | Rejected | Docs | Pass (manual) | No | Phase 3 results log, 2026-12-26 | |
| PKI-005 | Enroll requesting a profile not allowed by the end-entity profile | Rejected | Config | Pass (manual, REST script) | No | Phase 3 results log, 2026-12-29 | |
| PKI-006 | Retrieve issued certificate | Same serial/subject as issued | Docs | Pass (manual) | No | Phase 3 results log, 2026-12-26 | @smoke |
| PKI-007 | Revoke a valid certificate (authorized admin) | Revocation succeeds; status revoked | Docs | Pass (manual) | No | Phase 3 results log, 2026-12-26 | @smoke @destructive |
| PKI-008 | Reuse enrollment code after successful enrollment | Rejected (end entity status Generated) | Docs | Pass (manual) | No | Phase 3 results log, 2026-12-26 | |
| PKI-009 | Re-enroll after resetting status to New + new code | Matches the re-enrollment policy in the Phase 3 file | Policy | Pass (manual) | No | Phase 3 results log, 2026-12-28 | |
| PKI-010 | Renew an eligible certificate | Matches the renewal policy in the Phase 3 file | Policy | Pass (manual, same key) | No | Phase 3 results log, 2026-12-29 | |

## Phase 4 — Authentication and authorization

| ID | Scenario | Expected | Oracle | Layer | Status | Automated | Evidence | Tags |
|---|---|---|---|---|---|---|---|---|
| AUTH-001 | Admin Web with valid, role-mapped admin cert | Access granted; audit shows correct CN | Config | — | Not Run | No | | @smoke |
| AUTH-002 | Admin Web with no client cert | Denied | Config | EJBCA (expected; nginx is `optional_no_ca`) | Not Run | No | | |
| AUTH-003 | Admin Web with cert from untrusted CA (`QA_Untrusted`, no role) | Denied | Config | EJBCA | Pass (manual, Node request; doesn't isolate the issuer, see AUTH-013) | No | Phase 4 results log, 2026-12-23 | |
| AUTH-004 | Trusted cert with no role (`QA_NoRole`) | Authenticated but denied | Config | EJBCA | Pass (manual, Admin Web) | No | Phase 4 results log, 2026-12-22 | |
| AUTH-005 | Revoked admin cert | Denied (record which layer rejects) | Docs | Record | Not Run | No | | @destructive |
| AUTH-006 | Auditor attempts revocation via REST | Denied | Config | EJBCA | Not Run | No | | @smoke |
| AUTH-007 | RA Admin attempts CA administration | Denied | Config | EJBCA | Not Run | No | | |
| AUTH-008 | Auditor attempts to edit an end entity (server-side request) | Denied | Config | EJBCA | Not Run | No | | |
| AUTH-009 | REST call with no client cert | Denied | Config | EJBCA (expected; nginx is `optional_no_ca`) | Not Run | No | | |
| AUTH-010 | Expired admin cert | Denied | RFC5280 | Record | Not Run | No | | |
| AUTH-011 | Reuse session cookie after logout | Old session not accepted | Policy | EJBCA | Not Run | No | | |
| AUTH-012 | `QA_Admin` (can edit roles) attempts to raise its own access: grant itself rules it lacks, or join the Super Administrator Role | Denied; access unchanged | Policy (least privilege) | EJBCA | Not Run | No | | @destructive |
| AUTH-013 | Rogue-CA cert whose CN matches a real role member (`CN=QA_Admin`, issuer `Rogue QA CA`) | Denied | Config (role member requires ManagementCA) | EJBCA | Not Run | No | | |
| SEC-001 | Session cookie flags | `Secure`, `HttpOnly`, `SameSite` set | Policy (ASVS) | — | Not Run | No | | |
| SEC-002 | Security response headers | HSTS, X-Frame-Options/CSP present | Policy (ASVS) | — | Not Run | No | | |
| SEC-003 | Markup in end-entity CN shown safely in Admin UI | Rendered as text, not executed | Policy (ASVS) | — | Not Run | No | | |
| SEC-004 | State-changing request without CSRF token | Rejected | Policy (ASVS) | — | Not Run | No | | |
| SEC-005 | REST call with browser header (`Sec-Fetch-Mode`), without and with `X-Keyfactor-Requested-With` | Without: rejected. With: accepted | Docs | EJBCA | Pass (manual, status endpoint) | No | Phase 1 results log, 2026-12-21 | |

## Phase 5 — Validation and trust

| ID | Scenario | Expected | Oracle | Status | Automated | Evidence | Tags |
|---|---|---|---|---|---|---|---|
| CERT-001 | Verify `QA_Test_CA` cert chain with OpenSSL | OK | RFC5280 | Not Run | No | | |
| CERT-002 | Relying party accepts valid client cert from `QA_Test_CA` | Accepted | Config | Not Run | No | | |
| CERT-003 | Relying party rejects cert from rogue CA | Rejected | RFC5280 | Not Run | No | | |
| CERT-004 | Relying party rejects expired cert | Rejected | RFC5280 | Not Run | No | | |
| CERT-005 | Relying party rejects not-yet-valid cert | Rejected | RFC5280 | Not Run | No | | |
| CERT-006 | Tampered signature fails verification | `openssl verify` fails | RFC5280 | Not Run | No | | |
| CERT-007 | Server cert vs wrong hostname | Hostname verification fails | RFC6125 | Not Run | No | | |
| CERT-008 | Chain with missing intermediate (if 2-tier CA built) | Fails unless intermediate supplied | RFC5280 | Not Run | No | | |
| CERT-009 | TLS-server-only cert used as client cert | Rejected by relying party (EKU) | RFC5280 | Not Run | No | | |

## Phase 6 — Revocation, CRL, OCSP

| ID | Scenario | Expected | Oracle | Status | Automated | Evidence | Tags |
|---|---|---|---|---|---|---|---|
| REV-002 | OCSP for valid cert | good | RFC6960 | Not Run | No | | @smoke |
| REV-003 | OCSP for revoked cert (from PKI-007) | revoked, with time and reason | RFC6960 | Not Run | No | | @smoke |
| REV-004 | CRL after revocation and CRL publish | Contains revoked serial | RFC5280 | Not Run | No | | |
| REV-005 | OCSP for unknown serial | unknown (or as configured) | RFC6960 / Config | Not Run | No | | |
| REV-006 | Relying party rejects revoked client cert | Rejected | Config | Not Run | No | | |
| REV-007 | Relying party behavior when CRL/OCSP unavailable | Matches defined policy | Policy | Not Run | No | | |
| REV-008 | CRL thisUpdate/nextUpdate | Match CA CRL settings | Config | Not Run | No | | |
| REV-009 | Certificate on hold, then reactivated | OCSP revoked (certificateHold) → good | RFC5280 | Not Run | No | | @destructive |
| REV-010 | REST certificate status for revoked cert | Reports revoked | Docs | Not Run | No | | |

_REV-001 merged into PKI-007._

## Phase 7 — Audit

| ID | Scenario | Expected | Oracle | Status | Automated | Evidence | Tags |
|---|---|---|---|---|---|---|---|
| AUD-001 | Issuance event recorded | Event with actor CN, target, success | Docs | Not Run | No | | @smoke |
| AUD-002 | Revocation event recorded | Event with actor CN, serial | Docs | Not Run | No | | |
| AUD-003 | Profile change recorded | Configuration change event | Docs | Not Run | No | | |
| AUD-004 | Auditor views audit log | Read-only access works | Config | Pass (manual, viewing only) | No | Phase 1 results log, 2026-12-22 | |
| AUD-005 | No-role admin views audit log | Denied | Config | Not Run | No | | |
| AUD-006 | Search audit by admin | Matching records | Docs | Not Run | No | | |
| AUD-007 | Search audit by serial (include one with a leading zero, e.g. `QA_Untrusted`; the log stores it without the zero) | Matching records | Docs | Not Run | No | | |
| AUD-008 | UI audit view matches database rows | Same events, timestamps, actor | Docs | Not Run | No | | |
| AUD-009 | Denied operation (AUTH-006) is/isn't logged (remove the default filter "Event Not equals Access Control" first) | Record observed behavior | Docs | Not Run | No | | |

## Phase 8 — Policy enforcement (negative)

| ID | Scenario | Expected | Oracle | Status | Automated | Evidence | Tags |
|---|---|---|---|---|---|---|---|
| POL-001 | CSR with disallowed key size (e.g., RSA 1024) | Rejected | Config | Not Run | No | | |
| POL-002 | CSR with disallowed algorithm/curve | Rejected | Config | Not Run | No | | |
| POL-003 | Request validity beyond profile maximum | Rejected or capped | Config | Not Run | No | | |
| POL-004 | CSR requesting extra KU/EKU | Ignored; profile values used | Config | Not Run | No | | |
| POL-005 | CSR with SAN not permitted by end-entity profile | Rejected | Config | Not Run | No | | |
| POL-006 | Subject DN in CSR differs from end entity | Handled per profile (override or reject) | Config | Not Run | No | | |
| POL-007 | RA Admin edits certificate profile | Denied | Config | Not Run | No | | |
| POL-008 | Enrollment via REST bypassing end-entity profile constraints | Same constraints enforced | Config | Not Run | No | | |
