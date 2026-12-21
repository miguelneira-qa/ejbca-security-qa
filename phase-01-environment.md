# Phase 1 — Environment and Readiness

**Objective:** A safe, repeatable lab with everything automation depends on: a stable base URL, TLS trust, REST access, backups, and test admin identities.

**Status:** In progress — cluster, database, ManagementCA, SuperAdmin login, and public-access removal are done (see `EJBCA-kind-lab-setup.md`).

---

## Done

- [x] EJBCA Enterprise 9.9.0 running on kind (Podman, Windows)
- [x] MariaDB persistence
- [x] ManagementCA created (Create a New CA wizard)
- [x] SuperAdmin client-cert login working; nginx enforces client certs
- [x] Public access removed after audit-log confirmation
- [x] Fixed URL via kind port mapping + NodePort service
- [x] Setup documented

## Remaining

Readiness items from `01-lab-environment.md`:

- [ ] R1 — Server cert hostname / final base URL
- [ ] R2 — Node trusts the server cert
- [ ] R3 — REST Certificate Management enabled and recorded
- [ ] R4 — Node and Playwright versions recorded
- [ ] R5 — Image pinned to 9.9.0
- [ ] R6 — Backups (`superadmin.p12`, CA token code, MariaDB dump)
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
| | | |
