# Phase 9 — Playwright Automation Architecture

**Objective:** A maintainable suite, not one-off scripts. Runs alongside Phases 3–8: build the skeleton during Phase 3 and grow it.

**Status:** Not started
**Prerequisites:** R1 (base URL), R2 (TLS trust), R4 (Playwright ≥ 1.46), R7 (QA admin `.p12` files).

---

## Project structure

```text
ejbca-security-qa/
├── tests/
│   ├── api/
│   │   ├── enrollment.spec.ts        PKI-*
│   │   ├── authorization.spec.ts     AUTH-* (server-side)
│   │   ├── revocation.spec.ts        PKI-007, REV-*
│   │   └── policy.spec.ts            POL-*
│   ├── ui/
│   │   ├── admin-access.spec.ts      AUTH-001..004
│   │   ├── audit-log.spec.ts         AUD-*
│   │   └── web-security.spec.ts      SEC-*
│   └── cli/                          optional: OpenSSL-backed CERT-* checks
├── fixtures/
│   └── roles.ts                      one context per QA identity
├── pages/                            Page Objects (Admin Web, RA Web, Audit Log)
├── helpers/
│   ├── csr.ts                        generate CSRs (node-forge or openssl via child_process)
│   ├── x509.ts                       parse certs (Node crypto.X509Certificate)
│   └── test-data.ts                  unique names
├── certs/README.md                   where certs go locally; folder is gitignored
├── .env.example                      variable names only
├── playwright.config.ts
└── README.md
```

`.gitignore` must include: `certs/*.p12`, `certs/*.pem`, `*.key`, `.env`, `test-results/`, `playwright-report/`, `storageState*.json`.

---

## Environment variables

```ini
# .env.example — no real values
EJBCA_BASE_URL=https://localhost:8443
NODE_EXTRA_CA_CERTS=./certs/server-ca.pem
QA_ADMIN_P12=./certs/qa-admin.p12
QA_ADMIN_PASS=
QA_RA_ADMIN_P12=./certs/qa-ra-admin.p12
QA_RA_ADMIN_PASS=
QA_AUDITOR_P12=./certs/qa-auditor.p12
QA_AUDITOR_PASS=
QA_NOROLE_P12=./certs/qa-norole.p12
QA_NOROLE_PASS=
QA_UNTRUSTED_P12=./certs/qa-untrusted.p12
QA_UNTRUSTED_PASS=
```

`NODE_EXTRA_CA_CERTS` must be set in the environment **before** Node starts (e.g., in the npm script or shell), not loaded by dotenv at runtime.

---

## Role fixtures

```typescript
// fixtures/roles.ts
import { test as base, request, APIRequestContext, BrowserContext } from '@playwright/test';

const origin = process.env.EJBCA_BASE_URL!;

function certFor(role: string) {
  return [{
    origin,
    pfxPath: process.env[`${role}_P12`]!,
    passphrase: process.env[`${role}_PASS`],
  }];
}

type Roles = {
  adminApi: APIRequestContext;
  auditorApi: APIRequestContext;
  noRoleApi: APIRequestContext;
  auditorUi: BrowserContext;
};

export const test = base.extend<Roles>({
  adminApi: async ({}, use) => {
    const ctx = await request.newContext({ baseURL: origin, clientCertificates: certFor('QA_ADMIN') });
    await use(ctx);
    await ctx.dispose();
  },
  auditorApi: async ({}, use) => {
    const ctx = await request.newContext({ baseURL: origin, clientCertificates: certFor('QA_AUDITOR') });
    await use(ctx);
    await ctx.dispose();
  },
  noRoleApi: async ({}, use) => {
    const ctx = await request.newContext({ baseURL: origin, clientCertificates: certFor('QA_NOROLE') });
    await use(ctx);
    await ctx.dispose();
  },
  auditorUi: async ({ browser }, use) => {
    const ctx = await browser.newContext({ clientCertificates: certFor('QA_AUDITOR') });
    await use(ctx);
    await ctx.close();
  },
});
export { expect } from '@playwright/test';
```

Example server-side authorization test:

```typescript
import { test, expect } from '../../fixtures/roles';

test('AUTH-006 auditor cannot revoke via REST @smoke', async ({ auditorApi }) => {
  const res = await auditorApi.put(
    `/ejbca/ejbca-rest-api/v1/certificate/${encodeURIComponent(process.env.TEST_ISSUER_DN!)}/${process.env.TEST_SERIAL}/revoke?reason=UNSPECIFIED`
  );
  expect([401, 403]).toContain(res.status());
});
```

Adjust paths, expected codes, and setup (create the target cert in a `beforeAll` with `adminApi`) once confirmed in Phases 3–4.

---

## Config

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    baseURL: process.env.EJBCA_BASE_URL,
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'api', testDir: './tests/api' },
    { name: 'ui',  testDir: './tests/ui' },
  ],
  workers: 1, // destructive and audit tests share state; parallelize later if safe
});
```

Scripts:

```json
"test:smoke": "playwright test --grep @smoke",
"test:safe": "playwright test --grep-invert @destructive",
"test:all": "playwright test"
```

---

## Design principles

- **SuperAdmin never appears in fixtures (R9).**
- API for setup and most assertions; UI only for what must be shown in the UI (access pages, audit view, SEC checks).
- Unique entity names per run; don't plan to clean up revoked certs — create new ones.
- Wait on locators and responses, never fixed sleeps.
- For REST calls, use Playwright's `request` contexts, not `fetch()` (Node or in-page). `fetch()` sends `Sec-Fetch-Mode`, which EJBCA rejects with 403 unless `X-Keyfactor-Requested-With` is present. Verify that `request` contexts don't send it.
- For denial tests, assert on the response body as well as the 403, so the browser protection can't pass as a role denial.
- Attach API response bodies and parsed cert details to the report (`testInfo.attach`) as evidence.
- Optional stretch: run the suite in GitHub Actions against a kind cluster.

---

## Exit criteria

- Skeleton committed with fixtures, `.gitignore`, `.env.example`.
- Smoke subset runs green; destructive tests separated.

## Results log

| Date | Change | Notes |
|---|---|---|
| | | |
