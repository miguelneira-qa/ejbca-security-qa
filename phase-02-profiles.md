# Phase 2 — Test CA, Certificate Profiles, End-Entity Profiles

**Objective:** Understand how EJBCA configuration controls issuance, and build a dedicated, documented test configuration that later phases rely on.

**Status:** Done 2026-12-23 (exit criteria met). The optional server and validity-override profiles are deferred to Phase 5.
**Prerequisites:** Phase 1 R1–R6 done. Take a MariaDB dump first.

---

## Activities

- [ ] Review existing certificate and end-entity profiles (don't modify the defaults).
- [x] Create `QA_Root` (self-signed) and `QA_Test_CA` signed by it (CFG-003). Two-tier chosen 2026-12-23 so CERT-008 (missing intermediate) is possible. Separate from ManagementCA.
- [x] Create certificate profile `QA_Test_TLS_Client` (CFG-001).
- [ ] Optionally create `QA_Test_TLS_Server` (needed for CERT-009).
- [x] Create end-entity profile `QA_Test_User` (CFG-002) allowing only `QA_Test_CA` and the QA profiles.
- [ ] Enable a validity-override option on one test profile if available, for expired / not-yet-valid tests in Phase 5.
- [x] Record expected properties (table below) — this is the oracle for CFG-004 and Phase 8.
- [x] Issue one test certificate and compare (CFG-004).

---

## Planned CA settings (record actual values once created)

| Setting | `QA_Root` | `QA_Test_CA` |
|---|---|---|
| Crypto token | `QA_Root_Token` (soft, auto-activation) | `QA_Test_CA_Token` (soft, auto-activation) |
| signKey | `qaRootSignKey0001`, RSA 4096 | `qaTestCaSignKey0001`, RSA 2048 |
| defaultKey | `qaRootEncryptKey0001`, RSA 2048 | `qaTestCaEncryptKey0001`, RSA 2048 |
| testKey | `testKey`, RSA 2048 | `testKey`, RSA 2048 |
| Subject DN | `CN=QA_Root,O=QA Lab,C=US` | `CN=QA_Test_CA,O=QA Lab,C=US` |
| Signed by | Self | `QA_Root` |
| Signing algorithm | SHA256WithRSA | SHA256WithRSA |
| Validity | 10y | 5y |
| Certificate profile | `ROOTCA` | `SUBCA` |
| CRL expire period | 6mo | 7d |
| Generate CRL upon revocation | Off | Off (so the gap before a new CRL is visible in REV-004) |
| Default CRL Distribution Point | None | `https://localhost:8443/ejbca/publicweb/webdist/certdist?cmd=crl&issuer=CN%3DQA_Test_CA%2CO%3DQA+Lab%2CC%3DUS` |
| OCSP service Default URI | None | `https://localhost:8443/ejbca/publicweb/status/ocsp` |
| Status | Created 2026-12-23 | Created 2026-12-23 |

EJBCA's Generate button filled in `http://ejbca-0:80/...` (the pod name), which isn't expected to be reachable from the PC. HTTPS on `localhost` is a lab compromise: it is the only exposed port, and it won't work from inside another pod.

---

## Expected properties (fill in)

| Property | `QA_Test_TLS_Client` | `QA_Test_TLS_Server` |
|---|---|---|
| Issuer CA | `QA_Test_CA` | `QA_Test_CA` |
| Allowed key algorithms / sizes | RSA, any size from 2048 to 4096. 2048, 3072 and 4096 are selected, but EJBCA allows the whole interval (e.g., 2560). | |
| Validity (max) | 1y (365 days) | |
| Key Usage | Digital Signature (critical) | |
| Extended Key Usage | Client Authentication | Server Authentication |
| SAN rules | Extension enabled; permitted types are set by the end-entity profile | |
| Validity override allowed? | No (all other override options also off) | |
| CRL Distribution Point / AIA OCSP URL included? | Yes, both CA-defined | |

| Property | `QA_Test_User` end-entity profile |
|---|---|
| Available CAs | `QA_Test_CA` only (also default) |
| Available certificate profiles | `QA_Test_TLS_Client` only (also default) |
| Subject DN fields required/optional | `CN` required, modifiable; `O=QA Lab` and `C=US` required, not modifiable |
| SAN fields allowed | One DNS Name, optional, modifiable; no other types |
| Token types | User Generated (default), P12 |
| Enrollment code required? | Yes; minimum strength 0 bits; failed-attempt limit not used |
| Allow re-enrollment / key recovery settings | Defaults: allowed requests and renewal before expiration not used |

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
| 2026-12-23 | CFG-003 (part 1) — `QA_Root` | Created; certificate matches plan. CFG-003 stays open until `QA_Test_CA` exists. | OpenSSL output | Subject = issuer = `CN=QA_Root, O=QA Lab, C=US`; serial `64A81035525FF32A06870D49C1F6902B7CD77C00`; valid 2026-12-24 00:46:37 to 2036-12-21 00:46:36 GMT; CA:TRUE (critical), no path length; KU critical = Digital Signature, Certificate Sign, CRL Sign. PEM saved as `PKI\qa-cas\QA_Root.pem`, from RA Web → CA Certificates and CRLs. |
| 2026-12-23 | CFG-003 (part 2) — `QA_Test_CA` | Created; chain verified; both default URLs confirmed as `https://localhost:8443/...` in the CA settings; CA is Active. **CFG-003 Pass.** | OpenSSL output | Issuer `CN=QA_Root, O=QA Lab, C=US`; serial `10C7A6C450760D4C4394BB631945CACB7F9DAD4E`; valid 2026-12-24 01:07:41 to 2031-12-23 01:07:40 GMT; CA:TRUE (critical), no path length; KU critical = Digital Signature, Certificate Sign, CRL Sign. `openssl verify -CAfile QA_Root.pem QA_Test_CA.pem`: OK. PEM saved as `PKI\qa-cas\QA_Test_CA.pem`. |
| 2026-12-23 | CFG-001 — `QA_Test_TLS_Client` | Pass. Cloned from `ENDUSER`, edited and saved. | Form screenshots | Contents checked by CFG-004. |
| 2026-12-23 | CFG-002 — `QA_Test_User` | Pass. Saved and used to add `qa-user-001`. | Form screenshots | EJBCA's defaults for a new profile allowed `ENDUSER` and `SUBCA`, and all three CAs; restricted before saving. `O` was locked on the Add End Entity form. Server-side enforcement not tested (Phase 8). |
| 2026-12-23 | CFG-004 — `qa-user-001` | Pass. All checked properties match the expected table. | OpenSSL output | Enrolled in RA Web with a CSR (User Generated token). Subject `CN=qa-user-001, O=QA Lab, C=US`; issuer `QA_Test_CA`; serial `5D09BFA86813E5172E3ED1CE015051DB66B3EDFF`; valid 2026-12-24 02:20:29 to 2027-12-24 02:20:28 GMT; CA:FALSE (critical); KU critical = Digital Signature; EKU = Client Authentication; SAN = DNS:qa-user-001.qa.test; CDP and OCSP URLs = the `https://localhost:8443` CA defaults. Full chain verify: OK. RSA 2048, sha256WithRSAEncryption; the public key in the certificate matches the private key (same SHA-256 hash). Files in `PKI\qa-certs\users`. |
| 2026-12-23 | Observation — end-entity backdating again | `notBefore` is 02:20:29Z; the end entity changed to Generated at 02:30:29Z, exactly 10 minutes later. Validity Offset is not used in the profile, so a built-in default is likely; not verified. | OpenSSL output, View End Entity page | Relevant to CERT-005. |
| 2026-12-23 | `QA RA Admin Role` access and backup | Role saved with Authorized CA `QA_Test_CA` and End Entity Profile `QA_Test_User`; ManagementCA not authorized. Backup taken afterward: `ejbca-backup-20261223-phase2.sql`. | Form screenshot; save and backup reported by Miguel | Permissions not tested yet (Phase 4). Restore not tested. |
| 2026-12-23 | First `QA_Test_CA` CRL | Downloaded from the PC: HTTP 200, `application/pkix-crl`, with no client cert sent. | Node and OpenSSL output | Issuer `QA_Test_CA`; lastUpdate 2026-12-24 01:07:41, nextUpdate 2026-12-31 01:07:40 GMT, matching the 7d setting. Created with the CA. No automatic renewal set up, so generate a new CRL before relying on it after 12-31. |
| 2026-12-23 | Observation — root not backdated | `notBefore` is after the pre-save form screenshots (about 00:45Z), so the 10-minute backdating seen on `ENDUSER` certificates doesn't appear here. | OpenSSL output | Relevant to CERT-005. |
| 2026-12-23 | Observation — DN order | OpenSSL lists CN first; the RA Web "RAW" line lists C first. | OpenSSL output, RA Web page | Compare DN parts individually in automation, not whole strings. |
| | | | | |
