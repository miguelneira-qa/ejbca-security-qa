# Phase 1 — Environment and Readiness

**Objective:** A safe, repeatable lab with everything automation depends on: a stable base URL, TLS trust, REST access, backups, and test admin identities.

**Status:** Done 2026-12-23. Known gap: the database restore steps are documented but not tested. Build history is in `EJBCA-kind-lab-setup.md`.

---

## Done

- [x] EJBCA Enterprise 9.9.0 running on kind (Podman, Windows)
- [x] MariaDB persistence
- [x] ManagementCA created (Create a New CA wizard)
- [x] SuperAdmin client-cert login working; nginx requests client certs but doesn't enforce them (`optional_no_ca`)
- [x] Public access removed after audit-log confirmation
- [x] Fixed URL via kind port mapping + NodePort service
- [x] Setup documented

## Remaining

Readiness items from `01-lab-environment.md`:

- [x] R1 — Server cert hostname / final base URL (`https://localhost:8443`)
- [x] R2 — Node trusts the server cert (set permanently with `setx`)
- [x] R3 — REST Certificate Management enabled and recorded
- [x] R4 — Node and Playwright versions recorded
- [x] R5 — Image pinned to 9.9.0
- [x] R6 — Backups (`superadmin.p12`, CA token code, MariaDB dump)
- [x] R7 — QA admin certs issued and mapped to roles (below)

---

## How-to: QA admin certificates (R7)

Admins in EJBCA are certificates matched to roles. For each QA identity:

1. **RA Web or Admin Web → Add End Entity**: username = CN (e.g., `QA_Auditor`), CA = ManagementCA, token = P12, RSA 2048, an enrollment code.
2. Enroll and download the `.p12` **once** (a second click reuses the code — see setup log 6.9).
3. **Roles and Access Rules**: create or pick a role, add a **member** matching on `X509: CN, Common name` = `QA_Auditor` with CA = ManagementCA.
4. Set access rules for the role (e.g., Auditor template for `QA_Auditor`).
5. Verify manually: import the `.p12` into Windows (Current User), close all Incognito windows, open a new one, log in with the right certificate, and confirm the audit log shows the right CN. (Chrome profiles share the Windows certificate store, so a separate profile doesn't isolate certificates.)

Repeat for `QA_Admin`, `QA_RA_Admin`, and `QA_NoRole` (no role membership at all).

**R7 done (2026-12-23):** all five identities created. Three logins and two refusals confirmed in the audit log.

Settings used: end entity profile `EMPTY`, certificate profile `ENDUSER`, CA ManagementCA, token P12; enroll in RA Web → Enroll → Use Username with RSA 2048 and Download PKCS#12.

Access rules set 2026-12-23 for `QA RA Admin Role` (member `X509: CN, Common name` = `QA_RA_Admin`, CA ManagementCA):

- Template: RA Administrators
- Authorized CAs: none for now. Roles match on CN, so an RA admin able to issue from ManagementCA could create a cert named `QA_Admin` and gain that role.
- End Entity Rules: Create, Edit, Revoke, View End Entities, View History
- End Entity Profiles: none for now
- Other Rules: View Audit Log
- Phase 2: add `QA_Test_CA` and the `QA_Test_User` profile to this role

EJBCA 9.9.0 saved the role with no Authorized CA selected (2026-12-23).

For `QA_Untrusted`, create a throwaway CA with OpenSSL — it must **not** be in `ejbcahost-CA.pem`:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout rogue-ca-key.pem -out rogue-ca.pem -days 365 -subj "/CN=Rogue QA CA"
openssl req -newkey rsa:2048 -nodes -keyout qa-untrusted-key.pem -out qa-untrusted.csr -subj "/CN=QA_Untrusted"
openssl x509 -req -in qa-untrusted.csr -CA rogue-ca.pem -CAkey rogue-ca-key.pem -CAcreateserial -out qa-untrusted.pem -days 365
openssl pkcs12 -export -inkey qa-untrusted-key.pem -in qa-untrusted.pem -out qa-untrusted.p12
```

Store all `.p12` files and passphrases outside the repo; record locations (not passwords) in `01-lab-environment.md`.

---

## Exit criteria

- Final base URL recorded; TLS verifies from Node without disabling checks.
- REST status known.
- Backups taken and restore steps documented.
- QA admin identities exist and each one's login is confirmed in the audit log.

---

## Results log

| Date | Item | Result / notes |
|---|---|---|
| 2026-12-19/20 | Initial build | Done — see setup log |
| 2026-12-21 | R1 — Server cert hostname | Pass. SHA-256 fingerprint of the cert served on `localhost:8443` matches `server.pem`; SAN = `DNS:localhost, DNS:ejbcahost`. Final base URL `https://localhost:8443`. Trust not yet tested (R2). |
| 2026-12-21 | R2 — Node trust | Pass. Negative: no `NODE_EXTRA_CA_CERTS` → `DEPTH_ZERO_SELF_SIGNED_CERT`. Positive: set to `server.pem` → TLS OK, HTTP 404 on `/ejbca/`, no client cert sent. |
| 2026-12-21 | nginx client-cert mode | The 404 without a client cert suggested nginx doesn't require one. Confirmed in live config: `ssl_verify_client optional_no_ca`. Expected rejection layer for AUTH-002, 003, 009 changed to EJBCA. |
| 2026-12-21 | R4 — Versions | Done. Node v24.13.0; Playwright 1.66.1 installed in new project folder `ejbca-security-qa`, separate from the folder holding private keys. `NODE_EXTRA_CA_CERTS` confirmed permanent. |
| 2026-12-21 | R3 — REST API | Pass. REST Certificate Management was Disabled originally; enabled it. Status endpoint now returns 200, `EJBCA 9.9.0 Enterprise`. |
| 2026-12-21 | R3 — Misleading 403 | With REST enabled, Node `fetch()` still got 403 "This service has been disabled", even after a pod restart. Cause isolated with three requests: plain → 200; with `Sec-Fetch-Mode: cors` → 403; with that plus `X-Keyfactor-Requested-With` → 200. It is EJBCA's browser (CSRF) protection, not the protocol setting. |
| 2026-12-21 | R5 — Image pin | Podman and kind node hold the same image (ID `sha256:6afbb62550b5…`, amd64). Tagged `9.9.0` inside the node with `ctr -n k8s.io images tag`, so no save/load needed. After the R6 dump, updated `values.yaml` and ran `helm upgrade`; pod spec confirms `ejbca-ee:9.9.0`. Done. |
| 2026-12-21 | R6 — Backups | MariaDB dump taken: `ejbca-backup-20261221.sql` (260,173 bytes) in `PKI\ejbca-backups`. Contains `CAData` and `CryptoTokenData`, ends with "Dump completed". Restore not tested. `superadmin.p12` copied to the same folder and opened with its password. Both secrets stored in a password manager; backup folder copied to another drive. Done. |
| 2026-12-21 | Health check after R5/R6 work | Status endpoint 200; SuperAdmin login works; ManagementCA listed with CA Service OK. |
| 2026-12-21 | Observation — ManagementCA CRL | Admin Web home page shows a CRL Status warning for ManagementCA. Likely an expired CRL with no automatic renewal; cause not verified. Follow up in Phase 6. |
| 2026-12-21 | Follow-up before first GitHub push | Playwright setup added a GitHub Actions workflow. Delete it or make it manual-only; GitHub's runners can't reach the local lab. |
| 2026-12-22 | Backup before R7 | `ejbca-backup-20261222.sql` (269,639 bytes), ends with "Dump completed". Taken 16:57 local, before `QA_Auditor` was issued. An earlier attempt failed because the cluster was stopped and left an empty file; overwritten. |
| 2026-12-22 | R7 — `QA_Auditor` certificate | Issued by ManagementCA, RSA 2048, P12, `ENDUSER` profile. Serial `6E64D5D616C05439B0019F8342E29D539A56A81E`; valid 2026-12-23 00:55:37 to 2028-12-22 00:55:36 GMT; EKU = Client Authentication, E-mail Protection. |
| 2026-12-22 | R7 — `QA_Auditor` role and login | Role `QA Auditor Role` (Auditor template, ManagementCA), member matched on CN. Audit log shows Administrator Log-In, Success, `CN=QA_Auditor`, 01:27:04Z, with the matching serial. |
| 2026-12-22 | AUD-004 — Auditor views audit log | Pass (manual). `QA_Auditor` opened Supervision Functions → Audit Log and saw results. Attempts to change anything were not tested. |
| 2026-12-22 | Observation — audit log default filter | The Audit Log page opens with the condition "Event Not equals Access Control", so those events are hidden until it is removed. The AUTH-004 login refusal was not hidden by it: that is logged as "Administrator Log-In" with outcome Failure. Whether a denied operation inside a session (AUD-009) appears as "Access Control" is still to be checked, so remove the filter for that test. |
| 2026-12-22 | R7 — `QA_NoRole` certificate | Issued by ManagementCA with the same settings as `QA_Auditor`; no role membership. Serial `20D7F48BE38636F6258634A1DACEFA849C6EC9EB`; valid 2026-12-23 01:28:37 to 2028-12-22 01:28:36 GMT; EKU = Client Authentication, E-mail Protection. |
| 2026-12-22 | R7 — `QA_NoRole` refusal in audit log | Admin Web login attempt logged at 01:42:39Z: Administrator Log-In, Failure, `CN=QA_NoRole`, "Client certificate has no access", serial starting `20D7F48BE38636F62`. Three identical-type entries in the same second; cause of the repeats not verified. |
| 2026-12-22 | R7 — `QA_Admin` certificate | Issued by ManagementCA with the same settings as `QA_Auditor`. Serial `7053879E2DDDF7D7FB4542D5495CB608B63862CB`; valid 2026-12-23 03:00:07 to 2028-12-22 03:00:06 GMT; EKU = Client Authentication, E-mail Protection. First enrollment attempt was refused with a combined message (name, status, or enrollment code wrong); resetting the code fixed it. The audit log shows the three failed attempts (03:02:33Z–03:04:11Z) as "Wrong username or password", Failure. |
| 2026-12-22 | R7 — `QA_Admin` role and login | Role `QA Admin Role` (CA Administrators template, ManagementCA), member matched on CN. Audit log shows Administrator Log-In, Success, `CN=QA_Admin`, 03:42:34Z, with the matching serial. The role can edit roles, so AUTH-012 was added. |
| 2026-12-22 | Backup after first three R7 identities | `ejbca-backup-20261222-r7.sql`, ends with "Dump completed on 2026-12-23 3:52:17" (taken to be UTC). Restore not tested. |
| 2026-12-23 | R7 — `QA_RA_Admin` certificate | Issued by ManagementCA with the same settings as `QA_Auditor`. Serial `6A402A2C8014C91922311B6ABACFD362D95DE55B`; valid 2026-12-23 23:33:53 to 2028-12-22 23:33:52 GMT; EKU = Client Authentication, E-mail Protection. |
| 2026-12-23 | R7 — `QA_RA_Admin` role and login | Role `QA RA Admin Role` (RA Administrators template, no Authorized CAs or End Entity Profiles), member `QA_RA_Admin`. Audit log shows Administrator Log-In, Success, `CN=QA_RA_Admin`, 23:51:54Z, serial starting `6A402A2C8014C9192`. Admin Web menu shows only Home, RA Functions, Supervision Functions, and RA Web; CA Status is empty. Direct access to restricted pages not tested (Phase 4). |
| 2026-12-23 | R7 — `QA_Untrusted` certificate | Issued with OpenSSL by `Rogue QA CA` (not imported into EJBCA or Windows), RSA 2048. Serial `0E7533E0B26204E7F134F61916767AC02D058AD2`; valid 2026-12-23 23:56:27 to 2027-12-23 23:56:27 GMT; EKU = Client Authentication. `openssl verify` against the rogue CA: OK. |
| 2026-12-23 | R7 — `QA_Untrusted` refusal | Presented with Node. EJBCA returned HTTP 200 with "Authorization Denied". Details in the Phase 4 results log (AUTH-003). |
| 2026-12-23 | R7 — `QA_Untrusted` refusal in audit log | Requests at 23:59:25Z and 00:01:59Z (12-24) each logged as Administrator Log-In, Failure, `CN=QA_Untrusted`, "Administrator Certificate is issued by external CA and not present in the database", reason "Client certificate has no access". Found in the Audit Log page, `AuditRecordData`, and the container log. The first check of the page showed no new entry; cause not confirmed, possibly a page that hadn't been reloaded. |
| 2026-12-23 | Observation — two audit entries per refused request | Each `QA_Untrusted` request produced two identical-type failure entries about 10 ms apart. Cause not verified. Don't assert on an exact count of one. |
| 2026-12-23 | Observation — serial format in audit log | OpenSSL shows `0E7533E0…`; the audit log and database store `E7533E0…`, without the leading zero. Strip leading zeros before comparing or searching. |
| 2026-12-23 | Observation — unknown issuer in audit log | For a cert from a CA EJBCA doesn't know, the Certificate Authority column shows a number (`1994101270`) instead of a name. |
| 2026-12-22 | Observation — certificate backdating | Audit log records issuance at 01:05:37Z, but `notBefore` is 00:55:37Z: 10 minutes earlier. Relevant to CERT-005 and audit time comparisons. |
| 2026-12-22 | Observation — audit `remoteip` | Admin logins show `remoteip=0:0:0:0:0:0:0:1` or `127.0.0.1` (both loopback). Likely because EJBCA sees the nginx sidecar, not the browser; cause not verified. Follow up in Phase 7. |
| | | |
