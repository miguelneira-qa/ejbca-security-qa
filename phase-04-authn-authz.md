# Phase 4 — Authentication and Authorization

**Objective:** Verify admins can access only what their roles permit — tested server-side, at both the TLS layer and the EJBCA role layer.

**Status:** Not started
**Prerequisites:** All QA admin certs from Phase 1 (R7), including `QA_NoRole` and `QA_Untrusted`.

**Tests:** AUTH-001 – AUTH-013, SEC-001 – SEC-005

---

## Two layers

| Layer | What it checks | Rejection looks like |
|---|---|---|
| **nginx** (sidecar) | Requests a client cert but requires neither a cert nor a trusted issuer (`optional_no_ca`). The client must still prove it holds the private key. | Not expected for missing or untrusted certs. Other verification errors (e.g., expired) may still give nginx 400 — verify in AUTH-010 |
| **EJBCA** | Does the cert match a role member? Does the role allow this operation? | EJBCA "not authorized" page or REST 401/403 with an error body |

**Authentication** = proving which cert you are. **Authorization** = what that cert may do. Record the expected and actual layer for each negative test (R11) — it's a clean way to show the distinction in interviews.

Confirmed in the live nginx config on 2026-12-21:

```text
ssl_verify_client optional_no_ca;
ssl_client_certificate /etc/nginx/ssl/pem/ejbcahost-CA.pem;
```

Recheck after any chart or nginx change:

```bat
kubectl exec ejbca-0 -c ejbca-nginx -- nginx -T 2>&1 | findstr /i "ssl_verify_client ssl_client"
```

**Consequence:** AUTH-002, AUTH-003, and AUTH-009 should pass through nginx, so EJBCA is the expected rejection layer. This makes AUTH-003 an important test: EJBCA itself has to refuse a certificate from an untrusted CA. These are expectations until the tests are run.

---

## Key principle

Don't rely on hidden buttons. For each denied action, send the real request (REST call, or form POST captured from an authorized session) with the lower-privilege cert and assert the server refuses it.

---

## Role permission matrix (fill in from EJBCA config)

| Operation | QA_Admin | QA_RA_Admin | QA_Auditor | QA_NoRole |
|---|---|---|---|---|
| View CA configuration | Allow | | | |
| Edit certificate profiles | Allow | | | |
| Add / edit end entities | Deny | | | |
| Revoke certificates | Deny | | | |
| View audit log | Allow (confirm) | | | |
| REST enroll | Deny | | | |
| REST revoke | Deny | | | |
| Edit roles and access rules | Allow | | | |

`QA_Admin` values are expectations read from Advanced Mode on 2026-12-22, not test results. Settings seen: `/` Inherit (deny); `/ca_functionality/` Allow; `/ra_functionality/` Allow; `/endentityprofilesrules/` and `/endentityprofilesrules/EMPTY/` Inherit (so deny from root); `/system_functionality/` Inherit; `/system_functionality/edit_administrator_privileges/` Allow. Other child rules under `/ca_functionality/` and `/ra_functionality/` were not checked. End-entity and revoke operations are expected to be denied because they also need end-entity profile access.

This matrix is the oracle for AUTH-004 – AUTH-008.

---

## Notes per test

- **AUTH-005 (revoked admin cert):** issue a throwaway admin cert (e.g., `QA_Revoked`), map it to a role, confirm it works, revoke it, retry. nginx doesn't check revocation unless configured with a CRL, so expect EJBCA to be the layer that rejects — confirm and record.
- **AUTH-009 (REST, no client cert):** don't use `/v1/certificate/status`; it returns 200 without a cert. Use an endpoint that needs authorization.
- **AUTH-010 (expired admin cert):** needs a short-validity profile on ManagementCA or validity override. Optional if hard to produce.
- **AUTH-011:** with client-cert auth, the browser re-authenticates automatically with the cert. The test is whether the *old session cookie* is invalidated after logout — capture it, log out, replay it from a context with a different cert or via an API request.
- **AUTH-012 (privilege escalation):** `QA_Admin` has `/system_functionality/edit_administrator_privileges/` = Allow. Take a MariaDB dump first. Logged in as `QA_Admin`, try to (a) grant `QA Admin Role` a rule it lacks, such as access to an end-entity profile, and (b) add `QA_Admin` to the Super Administrator Role. The expected result is a policy we set, not confirmed EJBCA behavior; check the 9.9.0 docs before calling a success a defect. Record the audit entries, and undo any change with SuperAdmin.

- **AUTH-013 (rogue cert with a real admin's name):** issue `CN=QA_Admin` from the rogue OpenSSL CA with the clientAuth EKU. The name matches a role member but the issuer doesn't, so this isolates the issuer check, which AUTH-003 can't do because `QA_Untrusted` has no role either. Access granted would be a serious defect: stop and record it.
- **Admin Web denials return HTTP 200** (seen in AUTH-003). Assert on the page text and the absence of the admin menu, not the status code.

## Web security checks (own instance only)

- **SEC-001:** inspect `Set-Cookie` for the session cookie (dev tools or Playwright `context.cookies()`).
- **SEC-002:** inspect response headers on Admin Web pages.
- **SEC-003:** create an end entity whose CN contains `<b>qa</b>`; view it in Admin and RA Web; confirm it renders as literal text. Keep payloads harmless.
- **SEC-004:** capture a state-changing form POST, replay without/with a wrong CSRF token (if the form has one); expect rejection.
- **SEC-005:** REST browser protection. Passed manually on the status endpoint in Phase 1; automate it as three requests (plain, browser header, browser header + custom header). The 403 body says "This service has been disabled", so assert on more than the status code to avoid confusing it with a role denial.

Report findings factually; this is functional security testing, not a penetration test.

---

## Playwright

One browser/API context per identity, each with `clientCertificates` (`pfxPath`, `passphrase` from env) and the origin from R1. See Phase 9 for the fixture pattern. With `optional_no_ca`, `QA_Untrusted` tests should return an HTTP response from EJBCA rather than a thrown TLS error — confirm on the first run, then assert on the denial.

---

## Exit criteria

- Permission matrix documented.
- Positive and negative tests run; layer recorded for each negative.
- At least AUTH-004 and AUTH-006 automated as server-side checks.

## Results log

| Date | ID | Result | Layer observed | Evidence | Notes |
|---|---|---|---|---|---|
| 2026-12-22 | AUTH-004 | Pass (manual, Admin Web) | EJBCA | Screenshots of the denial page and audit log (01:42:39Z, Administrator Log-In, Failure, "Client certificate has no access") | Run during Phase 1 (R7). Page: "Authorization Denied", cause "Authentication failed for certificate with no access: CN=QA_NoRole". EJBCA read the CN, so the request passed nginx. The wording says "authentication" although the cause is missing access. REST not tested. |
| 2026-12-23 | AUTH-003 | Pass (manual, Node `https.get`) | EJBCA | Command output: HTTP 200 with page text "Authorization Denied", cause "Authentication failed for certificate with no access: CN=QA_Untrusted" | Run during Phase 1 (R7). No TLS error, so the request passed nginx. Same page message as AUTH-004, so this doesn't show whether the issuer or the missing role caused the refusal; see AUTH-013. The audit log does tell them apart: it adds "issued by external CA and not present in the database". REST not tested. |
| | | | | | |
