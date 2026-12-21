# Phase 3 — Enrollment and Lifecycle

**Objective:** Test the core lifecycle — end entity setup, enrollment, issuance, retrieval, revocation — manually first, then via REST. This is the first automation milestone.

**Status:** Not started
**Prerequisites:** Phase 2 done; REST enabled (R3); `QA_Admin` and `QA_RA_Admin` certs working.

**Tests:** PKI-001 – PKI-010 (see `02-test-inventory.md`)

---

## Core workflow (manual first)

1. Create end entity `qa-user-<date>` with `QA_Test_User` profile (PKI-001).
2. Enroll via RA Web with a CSR or browser-generated key (PKI-002).
3. Retrieve the certificate; record serial, subject, issuer, validity (PKI-006).
4. Inspect with OpenSSL (see Phase 2 commands).
5. Revoke as `QA_Admin` (PKI-007). Note: revocation can't be undone except from *certificateHold* — use a fresh end entity each run.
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
| | | | | |
