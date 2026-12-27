# Phase 3 — Enrollment and Lifecycle

**Objective:** Test the core lifecycle — end entity setup, enrollment, issuance, retrieval, revocation — manually first, then via REST. This is the first automation milestone.

**Status:** In progress — manual enroll → revoke cycle done 2026-12-26. Remaining: PKI-005, PKI-009, PKI-010, and API automation.
**Prerequisites:** Phase 2 done; REST enabled (R3); `QA_Admin` and `QA_RA_Admin` certs working.

**Tests:** PKI-001 – PKI-010 (see `02-test-inventory.md`)

---

## Core workflow (manual first)

1. Create end entity `qa-user-<date>` with `QA_Test_User` profile (PKI-001).
2. Enroll via RA Web with a CSR or browser-generated key (PKI-002).
3. Retrieve the certificate; record serial, subject, issuer, validity (PKI-006).
4. Inspect with OpenSSL (see Phase 2 commands).
5. Revoke as `QA_RA_Admin` (PKI-007). `QA_Admin` can't see `QA_Test_CA` end entities (see Results log, 2026-12-26). Note: revocation can't be undone except from *certificateHold* — use a fresh end entity each run.
6. Verify status (REST or OCSP — Phase 6).
7. Find the audit events (Phase 7).

---

## REST notes (confirm against Swagger for 9.9.0)

Expected base: `https://<base>/ejbca/ejbca-rest-api/v1/`. Swagger UI is typically available in the Admin Web or under the REST path — find it and record the URL in `01-lab-environment.md`.

Commonly used operations (verify names/paths in your version):

| Purpose | Method / path (expected) |
|---|---|
| API status | `GET /v1/certificate/status` |
| Enroll with CSR | `POST /v1/certificate/pkcs10enroll` |
| Revoke | `PUT /v1/certificate/{issuer_dn}/{certificate_serial_number}/revoke?reason=...` |
| Revocation status | `GET /v1/certificate/{issuer_dn}/{certificate_serial_number}/revocationstatus` |
| Search | `POST /v1/certificate/search` |

Quick curl check with a QA admin cert (convert `.p12` to PEM for curl, or use `--cert-type P12`):

```bash
curl --cacert <server-ca.pem> --cert-type P12 --cert qa-admin.p12:<passphrase> \
  https://<base>/ejbca/ejbca-rest-api/v1/certificate/status
```

Generate a CSR for enrollment:

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout qa-user-key.pem -out qa-user.csr -subj "/CN=qa-user-20261221"
```

The `pkcs10enroll` body typically includes the CSR, certificate profile name, end-entity profile name, CA name, username, and password (enrollment code). Confirm field names in Swagger before automating.

---

## Policy to define before PKI-009/PKI-010

Write down what *should* happen, from your end-entity profile settings:

- Re-enrollment after status reset: ______
- Renewal eligibility (same key? new key? time before expiry?): ______

---

## Automation (first milestone)

Automate in this order, API first:

1. PKI-002 + PKI-006 — enroll via REST, assert serial/subject, parse with OpenSSL or a Node X.509 parser.
2. PKI-003 / PKI-004 — negative enrollment, assert error status and message.
3. PKI-007 — revoke via REST, assert revocation status.

Use a unique username per run (`qa-user-${Date.now()}`). Tag PKI-007 `@destructive`.

---

## Exit criteria

- One full manual enroll → revoke cycle documented with evidence.
- Positive and negative enrollment executed.
- PKI-002, PKI-006, PKI-007 automated via API.

## Results log

| Date | ID | Result | Evidence | Notes |
|---|---|---|---|---|
| 2026-12-26 | PKI-001 | Pass (manual) | Reported by Miguel | `QA_RA_Admin` created `qa-user-20261226` with `QA_Test_User`; status New. |
| 2026-12-26 | PKI-003 | Pass (manual) | RA Web screenshot | Username `qa-user-doesnotexist` rejected: "End Entity with name '…' does not exist, status was wrong or enrollment code was incorrect". |
| 2026-12-26 | PKI-004 | Pass (manual) | RA Web screenshot | Wrong code for `qa-user-20261226` rejected with the same message. The correct code worked afterward (PKI-002), so the code was the cause. |
| 2026-12-26 | PKI-002 | Pass (manual) | OpenSSL output, end entity screenshot | Enrolled in RA Web with an RSA 2048 CSR. Issuer `QA_Test_CA`; serial `5FC3C10901E0359761212225B25735E518477769`; valid 2026-12-26 23:41:27 to 2027-12-26 23:41:26 GMT; KU critical = Digital Signature; EKU = Client Authentication; SAN = DNS:qa-user-20261226.qa.test. Status changed to Generated. The CSR had no SAN; it came from the end entity. |
| 2026-12-26 | PKI-006 | Pass (manual) | OpenSSL output | Retrieved copy matches the issued file: same serial and SHA-256 fingerprint (starts `7A:96:37:66`). Chain to `QA_Root` verifies OK. |
| 2026-12-26 | PKI-008 | Pass (manual) | RA Web screenshot | Code reused while status was Generated: rejected with the same message as PKI-003 and PKI-004. |
| 2026-12-26 | PKI-007 | Pass (manual) | View Certificates screenshot | Revoked in Admin Web as `QA_RA_Admin` (reported by Miguel; check the actor in the audit log in AUD-002). Revoked = Yes; 2026-12-27 00:09:39Z; reason Key compromise. |
| 2026-12-26 | Observation — error wording | Unknown username, wrong code and used code all give the same message, so the text doesn't reveal which usernames exist. | RA Web screenshots | Response times and REST errors not compared. |
| 2026-12-26 | Observation — `QA_Admin` scope | `QA_Admin` finds no record for `qa-user-20261226`. Its role has the end entity rules, including Revoke, but Authorized CAs = `ManagementCA` only and no End Entity Profiles listed. | Admin Web screenshots | Role scope working as configured, not a defect. Role left unchanged; decide in Phase 6 whether it needs `QA_Test_CA` for CRL generation. |
| 2026-12-26 | Observation — `QA_Admin` own role | Access rule fields for its own role are greyed out. | Admin Web screenshot | Page behavior only; AUTH-012 must test the server side. |
| 2026-12-26 | Observation — chain check ignores revocation | `openssl verify` still returns OK for the revoked certificate. | OpenSSL output | Expected: no CRL check was requested. Relevant to REV-004 and REV-006. |
