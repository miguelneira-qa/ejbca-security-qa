# Phase 6 — Revocation, CRL, and OCSP

**Objective:** Verify revoked certificates are identified via OCSP and CRL, and that a relying party acts on revocation.

**Status:** Not started
**Prerequisites:** Phase 3 (PKI-007 revoked cert), Phase 5 relying party (for REV-006/007). CDP/AIA URLs in the certificate profile (Phase 2).

**Tests:** REV-002 – REV-010 (REV-001 merged into PKI-007)

---

## Endpoints (confirm in your install; record in `01-lab-environment.md`)

| Service | Expected path |
|---|---|
| OCSP | `https://<base>/ejbca/publicweb/status/ocsp` |
| CRL download | `https://<base>/ejbca/publicweb/webdist/certdist?cmd=crl&issuer=<URL-encoded CA DN>` |

These go through the nginx sidecar. If nginx requires client certs for *all* paths, public OCSP/CRL calls may need a client cert or a separate exposure — note what you find.

---

## Commands

```bash
# OCSP
openssl ocsp -issuer qa-test-ca.pem -cert leaf.pem \
  -url https://<base>/ejbca/publicweb/status/ocsp \
  -CAfile qa-test-ca-chain.pem -resp_text

# CRL (DER → text)
curl --cacert <server-ca.pem> -o qa-test-ca.crl "https://<base>/ejbca/publicweb/webdist/certdist?cmd=crl&issuer=CN%3DQA_Test_CA"
openssl crl -in qa-test-ca.crl -inform DER -noout -text

# Verify with CRL checking
openssl crl -in qa-test-ca.crl -inform DER -out qa-test-ca-crl.pem
cat qa-test-ca-chain.pem qa-test-ca-crl.pem > chain-with-crl.pem
openssl verify -crl_check -CAfile chain-with-crl.pem leaf.pem
```

If `openssl ocsp` complains about the HTTPS URL, use `-url http://...` if HTTP is exposed, or send the request with curl (`openssl ocsp -reqout req.der`, then POST with `Content-Type: application/ocsp-request`).

A new revocation appears in the CRL only after a CRL is generated — trigger **CA Functions → Create CRL** (or wait for the CRL update service) before REV-004.

---

## Relying party revocation (REV-006, REV-007)

Add to the relying party's nginx: `ssl_crl /etc/nginx/tls/qa-test-ca-crl.pem;` then reload. A revoked client cert should be rejected.

**Define the policy for REV-007 before testing** (nginx with an `ssl_crl` file that is expired behaves differently from a missing file):

- If the CRL is expired or unavailable, the relying party should: ______ (fail closed / fail open)
- Observed: ______

---

## Exit criteria

- OCSP good / revoked / unknown observed and recorded.
- CRL contains revoked serial after regeneration.
- Relying party rejects a revoked cert; REV-007 behavior compared against your stated policy.
- REV-002 and REV-003 scripted or automated.

## Results log

| Date | ID | Result | Evidence | Notes |
|---|---|---|---|---|
| | | | | |
