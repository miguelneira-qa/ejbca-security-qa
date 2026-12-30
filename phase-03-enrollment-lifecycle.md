# Phase 3 — Enrollment and Lifecycle

**Objective:** Test the core lifecycle — end entity setup, enrollment, issuance, retrieval, revocation — manually first, then via REST. This is the first automation milestone.

**Status:** In progress — manual enroll → revoke cycle done 2026-12-26. PKI-009 passed 2026-12-28; PKI-010 and PKI-005 passed 2026-12-29. All Phase 3 tests have passed manually. Remaining: API automation.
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

The `pkcs10enroll` body typically includes the CSR, certificate profile name, end-entity profile name, CA name, username, and password (enrollment code). Field names confirmed 2026-12-29 by a successful request: `certificate_request` (PEM CSR), `certificate_profile_name`, `end_entity_profile_name`, `certificate_authority_name`, `username`, `password`, `include_chain`. Success returns 201 with `certificate` as base64 DER; errors return `error_code` and `error_message`.

- The request creates the end entity if it doesn't exist. Keyfactor's docs say an existing one is set to New (not tested here).
- The CSR subject used `C`, `O` and `CN`; the issued subject matched it.
- `QA_RA_Admin` sees no REST or Swagger link in Admin Web. Keyfactor's docs say Swagger UI is only in non-production builds; `/ejbca/swagger-ui` not tried here.
- Script: `rest-enroll.cjs` in `ejbca-security-qa`. Takes username, certificate profile and CSR path; reads `QA_RA_P12` and `QA_RA_P12_PASS` from environment variables; refuses a file named SuperAdmin.

---

## Policy for PKI-009/PKI-010

Approved by Miguel 2026-12-29:

- Re-enrollment after status reset (expected result for PKI-009): An RA admin may reset an end entity to New with a new enrollment code. The old code is rejected, and the new code works once. Re-enrollment uses a new key pair. The earlier certificate stays revoked.
- Renewal eligibility (expected result for PKI-010): An RA admin may renew a valid, unrevoked certificate by resetting the end entity to New. The same key may be reused. The new certificate has a new serial and validity period, and the old one stays valid until it expires or is revoked. Users can't renew on their own.

### PKI-010 — steps used

Run 2026-12-29. Starting state: `qa-user-001` Generated, certificate Revoked = No, and Enforce key renewal off on `QA_Test_CA` (viewed 2026-12-28).

1. In `PKI\qa-certs\users`, run `dir qa-user-001*` to confirm the file names, then create a CSR from the **existing** key: `openssl req -new -key qa-user-001-key.pem -out qa-user-001-renew.csr -subj "/CN=qa-user-001"`
2. Confirm the CSR and `qa-user-001.pem` have the same public key hash (`openssl req` / `openssl x509` with `-noout -pubkey | openssl sha256`).
3. As `QA_RA_Admin`, set `qa-user-001` to New with a new code. Enroll in RA Web with the renewal CSR and save as `qa-user-001-renew.pem`.
4. Expect: different serial, later dates, identical public key hash, both certificates Revoked = No.

Self-renewal by the user needs a separate P12 end entity; not tested.

---

## Automation (first milestone)

**Resume here (stopped 2026-12-29):** Miguel is reviewing all work so far before automation starts. Then:

1. Check what already exists in `ejbca-security-qa` (`tests`, `package.json`, `playwright.config.ts`, `.gitignore`) before adding files.
2. Start with PKI-002 + PKI-006, reusing the request in `rest-enroll.cjs`. Use the structure in `phase-09-playwright-architecture.md`; its fixtures need an RA admin context (`QA_RA_ADMIN`), because `QA_Admin` can't see `QA_Test_CA`.
3. Still to record: end entity status of `qa-user-001` after its renewal (PKI-010).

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
| 2026-12-28 | PKI-009 | Pass (manual); policy approved 2026-12-29 | OpenSSL output, RA Web and View Certificates screenshots; second-use rejection reported by Miguel | `qa-user-20261226` reset to New with a new code. Old code rejected; new code accepted; new code rejected on second use. New certificate: serial `6B5B39878602AE9FDDBA5EB4CC2502DDD8911CA1`, valid 2026-12-29 03:12:19 to 2027-12-29 03:12:18 GMT, issuer `QA_Test_CA`; its public key matches the new private key. Old certificate still Revoked = Yes, 2026-12-27 00:09:39Z, Key compromise. Whether EJBCA would refuse the old, compromised key was not tested. |
| 2026-12-28 | Observation — status is per certificate | `qa-user-20261226` now has one valid and one revoked certificate. | View Certificates screenshots | Check revocation by issuer and serial, not username, in automation. |
| 2026-12-28 | PKI-010 | Not run; precheck only | CA settings screenshot; status reported by Miguel | Run 2026-12-29, see below. |
| 2026-12-29 | PKI-010 | Pass (manual), against the approved policy | OpenSSL output; revocation statuses reported by Miguel | `qa-user-001` renewed with its existing key. New serial `1C5EFD4D9C2A2C4A7D0519DAC8C1C222E03CFBBB`, valid 2026-12-30 02:50:58 to 2027-12-30 02:50:57 GMT; old serial `5D09BFA86813E5172E3ED1CE015051DB66B3EDFF`, valid to 2027-12-24. Same subject and issuer. Renewal CSR, old and new certificates all have public key SHA-256 `9dc7bba7f146638e44484c8ac2a1faf2a61feec4487693a40ad8be88c09f2ab0`. Chain to `QA_Root`: OK. Both certificates Revoked = No. Not tested: self-renewal by the user, and renewal with Enforce key renewal on. End entity status after renewal not reported. File: `PKI\qa-certs\users\qa-user-001-renew.pem`. |
| 2026-12-29 | PKI-005 | Pass (manually run REST script) | Script output; Admin Web checks reported by Miguel | As `QA_RA_Admin`, `pkcs10enroll` for `qa-user-pki005` with profile `ENDUSER` at 03:15:35Z (12-30): HTTP 400, "Couldn't find certificate profile (1) among available certificate profiles." No certificate issued. Control at 03:18:17Z with the same username and CSR, only the profile changed to `QA_Test_TLS_Client`: HTTP 201, serial `234E50CA4A523CB3F1BC47685C8B19C4414620AA`, issuer `QA_Test_CA`, valid 2026-12-30 03:08:17 to 2027-12-30 03:08:16 GMT, status Generated. So the profile caused the rejection. Profile ID 1 = `ENDUSER` is general EJBCA knowledge, not checked here. |
| 2026-12-29 | Observation — no leftover end entity | After the rejected request, `qa-user-pki005` didn't exist in Admin Web. | Reported by Miguel | Useful assertion for negative enrollment automation. |
| 2026-12-29 | Observation — backdating over REST | `notBefore` is 10 minutes before the request. | Script output | Same offset as `qa-user-001`. Allow for it in automated date checks. |
| 2026-12-28 | Observation — CA settings visibility | `QA_RA_Admin` has no CA menu; `QA_Auditor` lists only `ManagementCA`. | Reported by Miguel | Consistent with role scope. A hidden menu doesn't prove server-side denial, so AUTH-007 stays Not Run. Miguel viewed the `QA_Test_CA` settings once, manually, as SuperAdmin. |
