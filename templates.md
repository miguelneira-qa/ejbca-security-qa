# Templates

## Test case

| Field | Description |
|---|---|
| Test ID | e.g., PKI-002 |
| Title | Short scenario name |
| Objective | What the test verifies |
| Preconditions | CA, profile, end entity, admin identity, role |
| Test data | Non-sensitive values (usernames, CNs, serials) |
| Steps | Numbered actions |
| Expected result | Required behavior |
| Oracle | Config / Docs / RFC / Policy — and the specific setting or section |
| Layer | nginx / EJBCA / — (auth tests) |
| Actual result | Observed behavior |
| Status | Pass / Fail / Blocked / Not Run |
| Evidence | Screenshot, trace, API response, OpenSSL output, audit record |
| Defect ID | If raised |
| Notes | Environment or configuration details |

---

## Defect / finding report

**Title:** Clear summary of the observed behavior.

**Environment:** EJBCA 9.9.0 Enterprise, kind on Podman (Windows), MariaDB; browser/Playwright version; relevant configuration.

**Preconditions:** Admin identity and role, CA, profile, end entity.

**Steps to reproduce:**
1.
2.
3.

**Expected result:** Required behavior, with oracle (setting, doc section, or RFC).

**Actual result:** What happened.

**Evidence:** Redacted screenshot, trace, API response, audit record.

**Impact:** Security or functional consequence, stated factually.

**Root cause (if known) and fix / workaround:**

**Verification:** How the fix was confirmed.

---

## Example: setup finding 6.10 (draft)

**Title:** Admin Web accepted unauthenticated sessions — nginx sidecar not enforcing client certificates

**Environment:** EJBCA 9.9.0, Helm chart with `nginx.initializeWithSelfSignedTls` mode.

**Steps:** Browse to Admin Web with no client cert installed.

**Expected:** TLS client certificate requested; access only for role-mapped admin certs.

**Actual:** No certificate prompt; Admin Web accessible; audit log showed public access rather than an admin certificate DN.

**Root cause:** Self-signed nginx mode did not configure `ssl_verify_client`.

**Fix:** Created `nginx-tls` secret, set `mountInternalNginxCert: true`; removed public access role member.

**Verification:** Login now prompts for a cert; audit log shows `CN=SuperAdmin`.
