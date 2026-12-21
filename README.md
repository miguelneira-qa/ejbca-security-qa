# EJBCA Security QA Lab

A personal learning lab for security-focused QA: testing PKI workflows, certificate-based authentication, role-based authorization, certificate validation, revocation, and audit logging on EJBCA, with Playwright (TypeScript) automation.

> **Scope:** This is an independent learning project on a local lab I own. It is not commercial security testing or penetration testing. Results and claims in this repo cover only work that has been completed and verified.

---

## Lab at a glance

| Component | Details |
|---|---|
| PKI platform | EJBCA Enterprise 9.9.0 (Helm chart) |
| Runtime | Kubernetes (kind) on Podman, Windows host |
| Database | MariaDB (persistent volume) |
| Admin access | Client-certificate (mTLS) authentication through an nginx sidecar |
| Automation | Playwright + TypeScript (API and UI tests, per-role client certificates) |
| Supporting tools | OpenSSL, curl, browser dev tools |

```text
Browser / Playwright ──► localhost:8443 ──► kind node port ──► nginx sidecar (client-cert check) ──► EJBCA ──► MariaDB
```

---

## Repository layout

```text
ejbca-security-qa/
├── README.md                     this file
├── docs/
│   ├── 00-index.md               goals, safety rules, phase status
│   ├── 01-lab-environment.md     lab values and readiness checklist
│   ├── 02-test-inventory.md      every test ID with status and evidence
│   ├── phase-01-environment.md … phase-11-portfolio.md
│   ├── templates.md              test case and defect report templates
│   └── EJBCA-kind-lab-setup.md   build log and troubleshooting history
├── tests/                        Playwright specs (api/, ui/)
├── fixtures/                     per-role client-certificate contexts
├── helpers/
├── pages/
├── certs/README.md               where local certs go (folder is gitignored)
├── .env.example                  variable names only, no values
├── playwright.config.ts
└── package.json
```

The `docs/` files are the project plan and working notes. Automation folders are added as the phases progress.

---

## Project phases

| # | Phase | Status |
|---|---|---|
| 1 | Environment and readiness | In progress |
| 2 | Test CA, certificate profiles, end-entity profiles | Not started |
| 3 | Enrollment and lifecycle | Not started |
| 4 | Authentication and authorization | Not started |
| 5 | Certificate validation and trust | Not started |
| 6 | Revocation, CRL, and OCSP | Not started |
| 7 | Security audit logging | Not started |
| 8 | Policy enforcement (negative testing) | Not started |
| 9 | Playwright automation architecture | Not started |
| 10 | Documentation and regression | Not started |
| 11 | Portfolio and resume | Not started |

The status table in `docs/00-index.md` is the source of truth; update this table when a phase changes.

---

## Working in sessions

The `docs/` files are also uploaded to a Claude Project as project knowledge, so every chat starts with the plan and the current lab state. This repo holds the master copies.

### Starting a session

1. Make sure the project knowledge matches the latest files in `docs/` (see *Saving after a session*).
2. Open a new chat in the project and say which phase and item you're working on, e.g.:
   > Phase 1, readiness item R1 — checking the server cert hostname.
3. Keep one chat per focused task. Start a new chat when switching phases or when a chat gets long; the files carry the context forward, not the chat history.

### During a session

- Run commands in the lab and paste back the actual output. Results go in the phase file's *Results log*, not just the chat.
- Treat anything marked **verify** or **expected** in the docs as unconfirmed until checked against the installed EJBCA 9.9.0.
- Never paste passwords, passphrases, private keys, or `.p12` contents into a chat. Redact them from any output first.

### Ending a session

Before closing the chat, ask:

> List the files that changed this session and give me their updated versions.

Typically that's:

| File | Update when |
|---|---|
| `02-test-inventory.md` | Any test was run (status, automated, evidence) |
| Current `phase-NN-*.md` | Checklist items done, results logged |
| `01-lab-environment.md` | A lab value was confirmed or changed |
| `00-index.md` | A phase changed status |

---

## Saving after a session

1. **Download** the updated files from the chat.
2. **Replace** the copies in `docs/` locally.
3. **Review the diff** before committing — make sure no secrets or machine-specific paths slipped in:
   ```bat
   git diff docs/
   ```
4. **Commit and push** with a message that names the phase and what was done:
   ```bat
   git add docs/
   git commit -m "Phase 1: R1-R3 complete, base URL and REST status recorded"
   git push
   ```
5. **Update the Claude Project:** delete the old version of each changed file from project knowledge, then upload the new one. Removing the old copy first avoids two conflicting versions.

Code changes (tests, fixtures, config) follow the same commit routine; upload them to the project only if you want them in chat context.

---

## Running the tests

_Added in Phase 9. Planned commands:_

```bat
npm install
npm run test:smoke      :: @smoke tests only
npm run test:safe       :: everything except @destructive
npm run test:all
```

Requirements:
- Playwright 1.46 or later (client-certificate support)
- `NODE_EXTRA_CA_CERTS` set to the lab's server CA **before** Node starts
- QA admin `.p12` files in `certs/` and their passphrases in a local `.env` (see `.env.example`)

Tests tagged `@destructive` revoke certificates or change state. Each run creates new uniquely named end entities, so runs don't depend on cleanup.

---

## Security and what's never committed

This repo must never contain:

- Private keys, `.p12` / `.pfx` files, or passphrases
- `.env` files, tokens, or session cookies / browser storage state
- The EJBCA license file
- MariaDB dumps (they contain key material for software crypto tokens)
- Unredacted logs, Windows usernames, or local machine paths

Recommended `.gitignore`:

```gitignore
# Secrets and certificates
.env
*.p12
*.pfx
*.key
*-key.pem
certs/*
!certs/README.md
*.cmslicense

# Database dumps and backups
*.sql
*.tar

# Playwright output
test-results/
playwright-report/
storageState*.json
evidence/

# Node
node_modules/
```

Certificate examples published in `docs/` are synthetic certificates from the lab's `QA_Test_CA` only.

**Before first push:** sanitize `docs/EJBCA-kind-lab-setup.md` and `docs/01-lab-environment.md` — replace local Windows paths (e.g., `C:\Users\<name>\...`) with placeholders like `<lab-folder>`.

---

## References

- EJBCA documentation: https://docs.keyfactor.com/ejbca/
- EJBCA container / Helm docs: https://docs.keyfactor.com/container/latest/ejbca/
- Playwright: https://playwright.dev/docs/intro
- Playwright client certificates: https://playwright.dev/docs/api/class-browser#browser-new-context-option-client-certificates
- OpenSSL: https://docs.openssl.org/
- RFC 5280 (X.509 and CRLs): https://www.rfc-editor.org/rfc/rfc5280
- RFC 6960 (OCSP): https://www.rfc-editor.org/rfc/rfc6960
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
