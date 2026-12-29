# Lab Environment

Living reference for the actual lab. Update it whenever something changes. Full build history and troubleshooting are in `EJBCA-kind-lab-setup.md`.

> Contains machine-specific paths. Sanitize before using anything from this file in a portfolio.

---

## Actual values

| Item | Value | Status |
|---|---|---|
| EJBCA edition / version | Enterprise 9.9.0 | Confirmed |
| Helm chart | `ejbca-helm-9.9.0.tgz` | Confirmed |
| Image | `keyfactor.jfrog.io/dev-oci/ejbca-ee:9.9.0` (amd64), image ID `sha256:6afbb62550b5…` | Pinned 2026-12-21 (R5) |
| Platform | Windows, Podman machine (rootful), kind cluster `ejbca` | Confirmed |
| Database | MariaDB (Bitnami chart), release `mariadb`, PVC `data-mariadb-0` | Confirmed; survives pod restarts, **not** `kind delete` |
| Audit to DB | `LOG_AUDIT_TO_DB: true` | Confirmed |
| Admin Web URL | `https://localhost:8443/ejbca/adminweb/` | Confirmed (R1) |
| RA Web URL | `https://localhost:8443/ejbca/ra/` | Confirmed |
| Access path | localhost:8443 → kind node 30443 → `ejbca-nodeport` → nginx sidecar → EJBCA | Confirmed |
| nginx host name | `ejbcahost` | Confirmed |
| nginx client-cert CA | `ejbcahost-CA.pem` in secret `nginx-tls` (ManagementCA) | Confirmed |
| nginx client-cert mode | `ssl_verify_client optional_no_ca` — requests a cert, but doesn't require one or require a trusted issuer; EJBCA must make the access decision | Confirmed 2026-12-21 |
| Admin authentication | Client certificate; SuperAdmin = `CN=SuperAdmin`, issued by ManagementCA | Confirmed |
| Public access | Removed after confirming `CN=SuperAdmin` in audit log | Confirmed |
| CAs | `ManagementCA`; `QA_Root` (self-signed); `QA_Test_CA` (signed by `QA_Root`). All SOFT tokens with auto-activation. CA certificates in `PKI\qa-cas`. | QA CAs created and chain verified 2026-12-23 |
| `QA_Test_CA` directives | On: Enforce unique public keys, Enforce unique DN, Enforce Name Constraints, Use User Storage, Use Certificate Storage. Off: Enforce key renewal, Enforce unique Subject DN SerialNumber, Use Certificate Request History | Viewed 2026-12-28, not changed |
| CRL URL (`QA_Test_CA`) | `https://localhost:8443/ejbca/publicweb/webdist/certdist?cmd=crl&issuer=CN%3DQA_Test_CA%2CO%3DQA+Lab%2CC%3DUS` | Confirmed 2026-12-23 (200, no client cert) |
| REST Certificate Management enabled? | Yes — covers `/v1/ca` and `/v1/certificate` | Confirmed 2026-12-21 (R3) |
| REST API base | `https://localhost:8443/ejbca/ejbca-rest-api/v1/` | Confirmed 2026-12-21 (R3) |
| REST browser protection | On: requests with `Sec-Fetch-Mode` need the header `X-Keyfactor-Requested-With`, or EJBCA returns 403 "This service has been disabled." Keep it on. | Confirmed 2026-12-21 |
| OCSP URL | `https://<base>/ejbca/publicweb/status/ocsp` (expected) | To confirm in Phase 6 |
| Server cert trust | Self-signed (`CN=localhost`), valid 2026-12-20 to 2029-03-24; Node trusts it via `NODE_EXTRA_CA_CERTS` = path to `server.pem` | Confirmed 2026-12-21 (R2) |
| Node.js version | v24.13.0 | Confirmed 2026-12-21 (R4) |
| Playwright version | 1.66.1 (project folder `ejbca-security-qa`, beside `ejbca training`) | Confirmed 2026-12-21 (R4) — needs ≥ 1.46 |
| OpenSSL version | 3.5.4, bundled with Git (`C:\Program Files\Git\mingw64\bin`) | Confirmed 2026-12-22 |
| Server cert SAN | `DNS:localhost`, `DNS:ejbcahost` | Confirmed 2026-12-21 (live cert matches `server.pem`) |
| Final base URL for all tools | `https://localhost:8443` | Confirmed 2026-12-21 (R1) |

### Test admin identities

| Identity | Cert CN | Issued by | EJBCA role | `.p12` location (outside Git) | Status |
|---|---|---|---|---|---|
| SuperAdmin | `SuperAdmin` | ManagementCA | Super Administrator Role | | Exists — manual use only |
| QA Administrator | `QA_Admin` | ManagementCA | QA Admin Role (created from the CA Administrators template; shows `Custom` as of 2026-12-26). Authorized CA `ManagementCA` only, no End Entity Profiles, so it can't see `QA_Test_CA` end entities | `PKI\qa-certs\QA_Admin.p12` | Login confirmed in audit log 2026-12-22 |
| QA RA Administrator | `QA_RA_Admin` | ManagementCA | QA RA Admin Role (RA Administrators template; Authorized CA `QA_Test_CA` and End Entity Profile `QA_Test_User` added 2026-12-23) | `PKI\qa-certs\QA_RA_Admin.p12` | Login confirmed in audit log 2026-12-23 |
| QA Auditor | `QA_Auditor` | ManagementCA | QA Auditor Role (Auditor template). Sees only `ManagementCA`, not `QA_Test_CA` (2026-12-28) | `PKI\qa-certs\QA_Auditor.p12` | Login confirmed in audit log 2026-12-22 |
| QA No-Role | `QA_NoRole` | ManagementCA | none (negative tests) | `PKI\qa-certs\QA_NoRole.p12` | Issued; Admin Web access denied as expected 2026-12-22 |
| QA Untrusted | `QA_Untrusted` | Rogue OpenSSL CA (`CN=Rogue QA CA`) | none (negative tests) | `PKI\qa-certs\untrusted\QA_Untrusted.p12` | Issued; Admin Web access denied as expected and logged 2026-12-23 |

Confirm actual permissions in EJBCA role configuration — role names don't imply permissions.

---

## Readiness checklist (before automating)

Items R1–R6 block Phase 2 onward. The rest are completed in the phase noted.

- [x] **R1 — Server cert hostname.** Done 2026-12-21. The live cert's SAN lists `localhost` and `ejbcahost`, so no hosts entry or reissue is needed. Final base URL and Playwright `clientCertificates` origin: `https://localhost:8443`. Recheck with `openssl x509 -in server.pem -noout -ext subjectAltName` if the server cert is ever replaced.
- [x] **R2 — Node trusts the server cert.** Done 2026-12-21, tested with Node rather than curl. Without `NODE_EXTRA_CA_CERTS`: `DEPTH_ZERO_SELF_SIGNED_CERT`. With it set to `server.pem`: TLS succeeds with verification on. Set permanently for the Windows user with `setx`; new Command Prompt windows pick it up.
- [x] **R3 — REST Certificate Management.** Done 2026-12-21. Enabled under System Configuration → System Configuration → Protocol Configuration tab. `GET /v1/certificate/status` returns 200 and EJBCA 9.9.0 Enterprise, with no client cert. Don't test with Node `fetch()`: it adds `Sec-Fetch-Mode` and triggers the browser protection. Use `https.get`.
- [x] **R4 — Versions.** Done 2026-12-21: Node v24.13.0, Playwright 1.66.1. Run `npx playwright` from the `ejbca-security-qa` folder.
- [x] **R5 — Pin the image.** Done 2026-12-21. Tagged `9.9.0` in Podman and the kind node, `values.yaml` updated, `helm upgrade` applied; pod spec shows `ejbca-ee:9.9.0`. See *Pinning the image* below.
- [x] **R6 — Backups.** Done 2026-12-21. MariaDB dump and `superadmin.p12` in `PKI\ejbca-backups`, copied to another drive; `.p12` password and CA token code in a password manager. Restore not yet tested. See *Backup and restore*.
- [x] **R7 — QA admin certs issued and mapped to roles.** Done 2026-12-23 (Phase 4 tests their permissions).
- [x] **R8 — `QA_Test_CA` created.** Done 2026-12-23, signed by `QA_Root`.
- [ ] **R9 — SuperAdmin excluded from automation** (Phase 9).
- [ ] **R10 — One Playwright fixture per role** with origin from R1, `pfxPath` + passphrase from env vars (Phase 9).
- [ ] **R11 — Expected rejection layer recorded for each negative auth test** — nginx (TLS) vs EJBCA (role) (Phase 4).

---

## Daily operations

Run from the `ejbca training` folder.

| Task | Command |
|---|---|
| Start | `powershell -ExecutionPolicy Bypass -File "ejbca-kind-mariadb\start-ejbca.ps1"` |
| Stop cluster | `podman stop -t 60 ejbca-control-plane` |
| Pod status | `kubectl get pods` |
| EJBCA log | `kubectl logs ejbca-0 -c ejbca --tail 50` |
| Apply value changes | `helm upgrade ejbca <path>\ejbca-helm-9.9.0.tgz -f values.yaml -f "ejbca-kind-mariadb\values-ejbca-mariadb.yaml"` |
| EJBCA CLI | `kubectl exec ejbca-0 -c ejbca -- /opt/keyfactor/bin/ejbca.sh <command>` |

**Rules**
- Every `helm upgrade` includes **both** `-f` files, or EJBCA falls back to H2.
- `superadminPasswordOverride` stays commented out; never use `--set` on it.
- Never `kind delete cluster --name ejbca` unless rebuilding (deletes CA and DB).
- In PowerShell 5, `>` writes UTF-16. Use Command Prompt or `Out-File -Encoding utf8` for anything kubectl, Helm, or MariaDB will read.

---

## Backup and restore

Run in **Command Prompt** (not PowerShell 5) so the dump isn't written as UTF-16. The Bitnami image may provide `mariadb-dump` or `mysqldump`; use whichever exists.

```bat
kubectl exec mariadb-0 -- bash -c "MYSQL_PWD=${MARIADB_ROOT_PASSWORD:-$(cat $MARIADB_ROOT_PASSWORD_FILE)} mariadb-dump -u root --single-transaction ejbca" > ejbca-backup-YYYYMMDD.sql
```

Confirmed working 2026-12-21; reads the password inside the container, so it stays out of command history. Run it from `PKI\ejbca-backups`. The file should end with "Dump completed".

Restore (into the running MariaDB):

```bat
kubectl exec -i mariadb-0 -- mariadb -u root -p<root-password> ejbca < ejbca-backup-YYYYMMDD.sql
```

Restart `ejbca-0` after a restore. Take a dump before Phase 2 and before any CA/profile changes. Keep dumps out of Git — they contain key material for SOFT tokens.

---

## Pinning the image

```bat
podman tag keyfactor.jfrog.io/dev-oci/ejbca-ee:latest keyfactor.jfrog.io/dev-oci/ejbca-ee:9.9.0
podman image inspect keyfactor.jfrog.io/dev-oci/ejbca-ee:9.9.0 --format "{{.Digest}}"
```

If the image is already loaded in the kind node, tag it there too (used 2026-12-21, no save/load needed):

```bat
podman exec ejbca-control-plane ctr -n k8s.io images tag keyfactor.jfrog.io/dev-oci/ejbca-ee:latest keyfactor.jfrog.io/dev-oci/ejbca-ee:9.9.0
podman exec ejbca-control-plane crictl images --no-trunc | findstr /i "IMAGE ejbca-ee"
```

Then set `image.tag: "9.9.0"` in `values.yaml` and run the `helm upgrade` with both `-f` files. After a cluster rebuild, save the image and load the archive instead (kind with Podman may need `KIND_EXPERIMENTAL_PROVIDER=podman`):

```bat
podman save -o ejbca-ee-9.9.0.tar keyfactor.jfrog.io/dev-oci/ejbca-ee:9.9.0
kind load image-archive ejbca-ee-9.9.0.tar --name ejbca
```

---

## Security state

- Public access removed (Home → Possible Security Issue → Remove) after confirming a `CN=SuperAdmin` login in the audit log.
- `superadmin.p12` + password are the only way into the Admin Web. Back them up (R6).
- ManagementCA crypto token authentication code is needed if the token is deactivated or moved.
- Lab-only choices: SOFT crypto token, sample Subject DN `O=EJBCA Sample,C=SE`, simple MariaDB passwords, self-signed nginx server cert (825 days).

## Open build items (from setup log)

- [ ] Update `setup-ejbca.ps1` to create the `nginx-tls` secret and nginx settings before any rebuild.
- [ ] Optional: `stop-ejbca.ps1`.
- [ ] Optional: replace sample Subject DN on next rebuild.
