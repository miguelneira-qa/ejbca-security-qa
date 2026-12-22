# Phase 1 — Environment and Readiness

**Objective:** A safe, repeatable lab with everything automation depends on: a stable base URL, TLS trust, REST access, backups, and test admin identities.

**Status:** In progress — cluster, database, ManagementCA, SuperAdmin login, and public-access removal are done (see `EJBCA-kind-lab-setup.md`).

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
- [ ] R7 — QA admin certs issued and mapped to roles (below)

---

## How-to: QA admin certificates (R7)

Admins in EJBCA are certificates matched to roles. For each QA identity:

1. **RA Web or Admin Web → Add End Entity**: username = CN (e.g., `QA_Auditor`), CA = ManagementCA, token = P12, RSA 2048, an enrollment code.
2. Enroll and download the `.p12` **once** (a second click reuses the code — see setup log 6.9).
3. **Roles and Access Rules**: create or pick a role, add a **member** matching on `X509: CN, Common name` = `QA_Auditor` with CA = ManagementCA.
4. Set access rules for the role (e.g., Auditor template for `QA_Auditor`).
5. Verify manually: import the `.p12` into a separate browser profile, log in, and confirm the audit log shows the right CN.

Repeat for `QA_Admin`, `QA_RA_Admin`, and `QA_NoRole` (no role membership at all).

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
| | | |
