# Phase 2 — Test CA, Certificate Profiles, End-Entity Profiles

**Objective:** Understand how EJBCA configuration controls issuance, and build a dedicated, documented test configuration that later phases rely on.

**Status:** Not started
**Prerequisites:** Phase 1 R1–R6 done. Take a MariaDB dump first.

---

## Activities

- [ ] Review existing certificate and end-entity profiles (don't modify the defaults).
- [ ] Create `QA_Test_CA` (CFG-003) — signed by ManagementCA or self-signed. A two-tier chain (`QA_Root` → `QA_Test_CA`) enables CERT-008 later; optional.
- [ ] Create certificate profile `QA_Test_TLS_Client` (CFG-001).
- [ ] Optionally create `QA_Test_TLS_Server` (needed for CERT-009).
- [ ] Create end-entity profile `QA_Test_User` (CFG-002) allowing only `QA_Test_CA` and the QA profiles.
- [ ] Enable a validity-override option on one test profile if available, for expired / not-yet-valid tests in Phase 5.
- [ ] Record expected properties (table below) — this is the oracle for CFG-004 and Phase 8.
- [ ] Issue one test certificate and compare (CFG-004).

---

## Expected properties (fill in)

| Property | `QA_Test_TLS_Client` | `QA_Test_TLS_Server` |
|---|---|---|
| Issuer CA | `QA_Test_CA` | `QA_Test_CA` |
| Allowed key algorithms / sizes | | |
| Validity (max) | | |
| Key Usage | | |
| Extended Key Usage | Client Authentication | Server Authentication |
| SAN rules | | |
| Validity override allowed? | | |
| CRL Distribution Point / AIA OCSP URL included? | | |

| Property | `QA_Test_User` end-entity profile |
|---|---|
| Available CAs | |
| Available certificate profiles | |
| Subject DN fields required/optional | |
| SAN fields allowed | |
| Token types | |
| Enrollment code required? | |
| Allow re-enrollment / key recovery settings | |

**Tip:** Include CRL Distribution Point and OCSP (AIA) URLs in the certificate profile now — Phase 6's relying party tests need them.

---

## Checking issued properties (CFG-004)

```bash
openssl x509 -in qa-user.pem -noout -text
openssl x509 -in qa-user.pem -noout -subject -issuer -dates -serial
openssl x509 -in qa-user.pem -noout -ext keyUsage,extendedKeyUsage,subjectAltName
```

---

## Exit criteria

- `QA_Test_CA` and QA profiles exist and are documented above.
- One issued certificate verified against the expected-properties table.

## Results log

| Date | ID | Result | Evidence | Notes |
|---|---|---|---|---|
| | | | | |
