# Phase 11 — Portfolio and Resume

**Objective:** Present completed work accurately as independent security QA and automation experience.

**Status:** Not started

---

## Deliverables

- [ ] Public repo README: architecture diagram (browser → kind → nginx → EJBCA; relying party), scope, how to run.
- [ ] PKI concepts and configuration notes (sanitized from phase files).
- [ ] Test strategy: two-layer auth model, test oracles, smoke vs destructive.
- [ ] Test inventory with results.
- [ ] Playwright source (no certs, no `.env`).
- [ ] Sanitized run report.
- [ ] Two example defect/finding reports.
- [ ] Certificate inspection examples using `QA_Test_CA` certs.
- [ ] Lessons learned and limitations.

Never publish: private keys, `.p12` files, passphrases, MariaDB dumps, license file, session cookies, unredacted logs, machine paths.

---

## Interview stories

1. **Client-cert enforcement gap (setup log 6.10).** The browser never prompted for a cert; the audit log showed public access instead of `CN=SuperAdmin`. Root cause: nginx self-signed mode had no `ssl_verify_client`. Fixed, then verified the same way. Shows: trusting server-side evidence over UI appearance.
2. **arm64 image under emulation (6.3).** Diagnosed `qemu_thread_create` errors to an architecture mismatch; verified with `podman image inspect`.
3. **Two-layer authorization testing.** Separated TLS-layer rejection (nginx) from role-layer denial (EJBCA) for each negative test.
4. **Policy enforcement via REST vs UI.** Whether both enrollment paths enforce the same profile rules.

---

## Resume bullets — use only after the work is done

**Security QA & Automation Project — EJBCA PKI Lab (independent)**

- Built a containerized PKI test lab with EJBCA Enterprise, Kubernetes (kind), Podman, and MariaDB, with client-certificate administrator authentication.
- Identified and fixed a lab misconfiguration that left the admin interface without client-certificate enforcement, verified through the security audit log.
- Developed Playwright (TypeScript) API and UI tests for certificate enrollment, revocation, and role-based authorization using per-role client certificates.
- Validated certificate properties, trust chains, and revocation status (OCSP/CRL) with OpenSSL and a relying-party service.
- Verified security audit events against both the admin UI and the database.

Edit each bullet to match exactly what you completed and can demonstrate.
