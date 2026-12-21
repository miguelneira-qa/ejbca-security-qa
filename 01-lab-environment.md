# Lab Environment

Living reference for the actual lab. Update it whenever something changes. Full build history and troubleshooting are in `EJBCA-kind-lab-setup.md`.

> Contains machine-specific paths. Sanitize before using anything from this file in a portfolio.

---

## Actual values

| Item | Value | Status |
|---|---|---|
| EJBCA edition / version | Enterprise 9.9.0 | Confirmed |
| Helm chart | `ejbca-helm-9.9.0.tgz` | Confirmed |
| Image | `keyfactor.jfrog.io/dev-oci/ejbca-ee:latest` (amd64) | **Pin to 9.9.0 — see R5** |
| Platform | Windows, Podman machine (rootful), kind cluster `ejbca` | Confirmed |
| Database | MariaDB (Bitnami chart), release `mariadb`, PVC `data-mariadb-0` | Confirmed; survives pod restarts, **not** `kind delete` |
| Audit to DB | `LOG_AUDIT_TO_DB: true` | Confirmed |
| Admin Web URL | `https://localhost:8443/ejbca/adminweb/` | **Final base URL depends on R1** |
| RA Web URL | `https://localhost:8443/ejbca/ra/` | Confirmed |
| Access path | localhost:8443 → kind node 30443 → `ejbca-nodeport` → nginx sidecar → EJBCA | Confirmed |
| nginx host name | `ejbcahost` | Confirmed |
| nginx client-cert CA | `ejbcahost-CA.pem` in secret `nginx-tls` (ManagementCA) | Confirmed |
| Admin authentication | Client certificate; SuperAdmin = `CN=SuperAdmin`, issued by ManagementCA | Confirmed |
| Public access | Removed after confirming `CN=SuperAdmin` in audit log | Confirmed |
| CAs | `ManagementCA` (SOFT token, auto-activation) | `QA_Test_CA` to create in Phase 2 |
| REST Certificate Management enabled? | | To confirm (R3) |
| REST API base | `https://<base>/ejbca/ejbca-rest-api/v1/` (expected) | To confirm (R3) |
| OCSP URL | `https://<base>/ejbca/publicweb/status/ocsp` (expected) | To confirm in Phase 6 |
| Node.js version | | To record (R4) |
| Playwright version | | To record (R4) — needs ≥ 1.46 |
| Final base URL for all tools | | To decide (R1) |

### Test admin identities

| Identity | Cert CN | Issued by | EJBCA role | `.p12` location (outside Git) | Status |
|---|---|---|---|---|---|
| SuperAdmin | `SuperAdmin` | ManagementCA | Super Administrator Role | | Exists — manual use only |
| QA Administrator | `QA_Admin` | ManagementCA | | | To create |
| QA RA Administrator | `QA_RA_Admin` | ManagementCA | | | To create |
| QA Auditor | `QA_Auditor` | ManagementCA | | | To create |
| QA No-Role | `QA_NoRole` | ManagementCA | none (negative tests) | | To create |
| QA Untrusted | `QA_Untrusted` | Rogue OpenSSL CA | none (negative tests) | | To create |

Confirm actual permissions in EJBCA role configuration — role names don't imply permissions.

---

## Readiness checklist (before automating)

Items R1–R6 block Phase 2 onward. The rest are completed in the phase noted.

- [ ] **R1 — Server cert hostname.** Run `openssl x509 -in server.pem -noout -ext subjectAltName`. If `localhost` isn't listed, either add `127.0.0.1 ejbcahost` to `C:\Windows\System32\drivers\etc\hosts` and use `https://ejbcahost:8443`, or reissue the server cert with `localhost` in the SAN. Record the final base URL above; it is also the Playwright `clientCertificates` origin.
- [ ] **R2 — Node trusts the server cert.** Set `NODE_EXTRA_CA_CERTS` to the cert that signed `server.pem` (or `server.pem` if self-signed). Confirm with `curl --cacert <file> https://<base>/ejbca/` that TLS succeeds without disabling verification.
- [ ] **R3 — REST Certificate Management.** Check System Configuration → Protocol Configuration; enable if needed; record result.
- [ ] **R4 — Versions.** Record `node -v` and `npx playwright --version`.
- [ ] **R5 — Pin the image.** Tag the loaded image as `9.9.0` (or record its digest) and update `values.yaml`. See *Pinning the image* below.
- [ ] **R6 — Backups.** `superadmin.p12` + password and CA token authentication code stored outside the cluster; MariaDB dump taken. See *Backup and restore*.
- [ ] **R7 — QA admin certs issued and mapped to roles** (Phase 1 creates, Phase 4 tests).
- [ ] **R8 — `QA_Test_CA` created** (Phase 2).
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
kubectl exec mariadb-0 -- mariadb-dump -u root -p<root-password> ejbca > ejbca-backup-YYYYMMDD.sql
```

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

Then set `image.tag: "9.9.0"` in `values.yaml`. If kind can't see the new tag, save it and load the archive (kind with Podman may need `KIND_EXPERIMENTAL_PROVIDER=podman`):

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
