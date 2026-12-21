# EJBCA Enterprise Lab on Podman + kind (Windows)

Summary of the setup built on 2026-12-19 and 2026-12-20: EJBCA Enterprise 9.9.0 on a local Kubernetes (kind) cluster running in Podman on Windows, with a MariaDB database, a pre-built ManagementCA, SuperAdmin client-certificate login and a fixed URL.

---

## 1. Final result

| Item | Value |
|---|---|
| EJBCA | Enterprise 9.9.0, Helm chart `ejbca-helm-9.9.0.tgz` |
| Platform | Windows, Podman machine (rootful), kind cluster `ejbca` |
| Image | `keyfactor.jfrog.io/dev-oci/ejbca-ee:latest` (**amd64** build) |
| Database | MariaDB (Bitnami Helm chart), release `mariadb`, data survives restarts |
| CA | `ManagementCA` (SOFT crypto token, auto-activation on, keys `signKey`, `defaultKey`, `testKey`) |
| Admin login | SuperAdmin client certificate (`CN=SuperAdmin`, issued by ManagementCA) |
| URL | `https://localhost:8443/ejbca/adminweb/` (RA Web: `/ejbca/ra/`) |
| Access path | Browser -> localhost:8443 -> kind node port 30443 -> `ejbca-nodeport` service -> nginx sidecar -> EJBCA |

---

## 2. Folder layout

```
C:\Users\mmtar\Documents\PKI\
├── ejbca-ee-latest-amd64.tar        EJBCA image (amd64)
├── ejbca-helm-9.9.0.tgz             Helm chart (used as-is, no unzip needed)
└── ejbca training\
    ├── values.yaml                  EJBCA chart values (edited, see section 4)
    ├── ejbca.cmslicense             License file (renamed copy)
    ├── server.pem / server-key.pem  nginx TLS cert and key
    ├── ManagementCA.pem             ManagementCA certificate
    └── ejbca-kind-mariadb\
        ├── kind-config.yaml         Port mapping 8443 -> 30443
        ├── mariadb-values.yaml      Bitnami MariaDB settings
        ├── values-ejbca-mariadb.yaml  EJBCA -> MariaDB override
        ├── setup-ejbca.ps1          One-time full rebuild (see section 8)
        ├── start-ejbca.ps1          Daily start
        ├── expose-ejbca.ps1         Creates the fixed-port service
        └── mariadb-fallback.yaml    Plain MariaDB if the Bitnami image won't pull
```

---

## 3. Kubernetes objects

| Object | Name | Purpose |
|---|---|---|
| Secret | `ejbca-license-secret` | License file; key inside **must** be `ejbca-license` |
| Secret | `mariadb-passwords` | Keys `mariadb-root-password`, `mariadb-password` |
| Secret | `nginx-tls` | Keys `ejbcahost.pem`, `ejbcahost-Key.pem`, `ejbcahost-CA.pem` |
| Helm release | `mariadb` | StatefulSet `mariadb`, pod `mariadb-0`, PVC `data-mariadb-0` |
| Helm release | `ejbca` | StatefulSet `ejbca`, pod `ejbca-0` (containers `ejbca` + `ejbca-nginx`) |
| Service | `ejbca-nodeport` | NodePort 30443, created by `expose-ejbca.ps1`, not managed by Helm |

---

## 4. Key settings

### values.yaml (changes from chart defaults)

```yaml
ejbca:
  license: ejbca-license-secret
  #superadminPasswordOverride: "foo123"   # MUST stay commented out (see 6.6)
  useEphemeralH2Database: false            # overridden by values-ejbca-mariadb.yaml
  env:
    TLS_SETUP_ENABLED: "true"

image:
  repository: keyfactor.jfrog.io/dev-oci/ejbca-ee
  tag: "latest"
  pullPolicy: IfNotPresent                 # use the image loaded into kind

resources:
  limits:   { cpu: "2", memory: "4Gi" }
  requests: { cpu: "1", memory: "2Gi" }

nginx:
  enabled: true
  initializeWithSelfSignedTls: false
  host: "ejbcahost"
  mountInternalNginxCert: true             # required for client-cert login
  secretInternalNginxCert: "nginx-tls"
```

### values-ejbca-mariadb.yaml

```yaml
ejbca:
  useEphemeralH2Database: false
  useH2Persistence: false
  env:
    DATABASE_JDBC_URL: "jdbc:mariadb://mariadb:3306/ejbca?characterEncoding=utf8"
    DATABASE_USER: ejbca
    LOG_AUDIT_TO_DB: true
  envRaw:
    - name: DATABASE_PASSWORD
      valueFrom:
        secretKeyRef: { name: mariadb-passwords, key: mariadb-password }
```

### kind-config.yaml

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: ejbca
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30443
        hostPort: 8443
        listenAddress: "127.0.0.1"
```

---

## 5. Daily operations

Run from `C:\Users\mmtar\Documents\PKI\ejbca training`.

| Task | Command |
|---|---|
| Start everything | `powershell -ExecutionPolicy Bypass -File "ejbca-kind-mariadb\start-ejbca.ps1"` |
| Stop cluster | `podman stop -t 60 ejbca-control-plane` |
| Stop Podman too | `podman machine stop` |
| Pod status | `kubectl get pods` |
| EJBCA log | `kubectl logs ejbca-0 -c ejbca --tail 50` |
| Apply value changes | `helm upgrade ejbca "C:\Users\mmtar\Documents\PKI\ejbca-helm-9.9.0.tgz" -f values.yaml -f "ejbca-kind-mariadb\values-ejbca-mariadb.yaml"` |
| Restart EJBCA pod | `kubectl delete pod ejbca-0` |
| EJBCA CLI | `kubectl exec ejbca-0 -c ejbca -- /opt/keyfactor/bin/ejbca.sh <command>` |

Rules:
- Every `helm upgrade` must include **both** `-f` files, or EJBCA falls back to the H2 database.
- Never use `--set ejbca.superadminPasswordOverride=null` (it keeps the key and the hook).
- Never run `kind delete cluster --name ejbca` unless rebuilding: it deletes the CA and database.
- In Windows PowerShell 5, `>` writes UTF-16. Use Command Prompt or `Out-File -Encoding utf8` for files kubectl or Helm will read.

---

## 6. Problems hit and how they were solved

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 6.1 | `winget install Helm.Helm` failed: "not permitted from an administrator context" | Per-user install from an admin terminal | Run winget in a normal terminal, or `--scope machine` |
| 6.2 | Helm couldn't read `values.yaml` | PowerShell `>` saved it as UTF-16 | Re-saved as UTF-8 |
| 6.3 | EJBCA never started: `pthread_create failed`, `qemu: qemu_thread_create` | Image was **arm64**, PC is amd64, so it ran under emulation | Got the amd64 image; check with `podman image inspect <image> --format "{{.Architecture}}"` |
| 6.4 | Pod stuck 1/2 with H2 database | No database configured in chart defaults | `useEphemeralH2Database: true` for first test, later MariaDB |
| 6.5 | `helm upgrade` changes never applied | `values-ejbca-mariadb.yaml` path was wrong (file is in the `ejbca-kind-mariadb` subfolder) | Use the correct relative path; watch for `Error:` lines |
| 6.6 | `PostStartHookError` / `CrashLoopBackOff` | Chart adds a post-start hook running `ra setpwd superadmin` whenever the key `superadminPasswordOverride` **exists**; it ran before any superadmin user existed | Comment the line out and run a plain `helm upgrade` (no `--set`); confirm `helm get values ejbca | findstr superadmin` prints nothing |
| 6.7 | No ManagementCA or superadmin after startup | The first boot on MariaDB was killed by the hook, and `TLS_SETUP_ENABLED: "true"` did not auto-create the CA in this setup | Used the admin web **Create a New CA** wizard (database was in its initial public-access state) |
| 6.8 | Enrollment key default ECDSA B-163 | Weak curve, not usable by Windows/Chrome | Chose RSA 2048 |
| 6.9 | Double-clicked Download, then "enrollment code incorrect" | First click enrolled, second click reused the code | Used the first download; reset to status **New** + password if needed |
| 6.10 | Chrome never asked for a certificate; audit log showed public access | Chart's self-signed nginx mode has no `ssl_verify_client` | Created `nginx-tls` secret and set `mountInternalNginxCert: true`; audit log then showed `CN=SuperAdmin` |
| 6.11 | Browser "refused to connect" after pod restart | `kubectl port-forward` dies with the pod | Replaced by kind port mapping + `ejbca-nodeport` service |

---

## 7. Security state

- Public access (`TRANSPORT_CONFIDENTIAL` member of Super Administrator Role) is removed via **Home -> Possible Security Issue -> Remove**, after confirming a `CN=SuperAdmin` login in **Supervision Functions -> Audit Log**.
- `superadmin.p12` and its password are the only way into the admin page. Keep a backup outside the cluster.
- ManagementCA crypto token authentication code is needed if the token is ever deactivated or moved.
- Lab-only choices: SOFT crypto token, sample Subject DN (`O=EJBCA Sample,C=SE`), simple MariaDB passwords, nginx self-signed server cert (825 days).

---

## 8. Open items

- [ ] `setup-ejbca.ps1` does not yet create the `nginx-tls` secret or know about the nginx settings. Update it before any full rebuild. A rebuild also means a new empty database and running the CA wizard again.
- [ ] Back up `superadmin.p12` and record the CA token authentication code.
- [ ] Optional: a `stop-ejbca.ps1` to match the start script.
- [ ] Optional: replace the sample Subject DN with your own organization on the next rebuild.

---

## 9. Reference links

- EJBCA Kubernetes/Helm quick start: https://docs.keyfactor.com/container/latest/ejbca/get-started-with-ejbca-using-kubernetes-and-helm
- EJBCA license in containers: https://docs.keyfactor.com/container/latest/ejbca/ejbca-license
- Deploy EJBCA as CA with automation (database settings): https://docs.keyfactor.com/container/latest/ejbca/deploy-ejbca-as-ca-with-automation
- EJBCA with Docker and MariaDB: https://docs.keyfactor.com/how-to/latest/start-out-with-ejbca-docker-container
