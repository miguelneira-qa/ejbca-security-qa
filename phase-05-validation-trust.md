# Phase 5 — Certificate Validation and Trust

**Objective:** Verify valid certificates are accepted and invalid or untrusted ones are rejected — by a real relying party, not only by OpenSSL.

**Status:** Not started
**Prerequisites:** Phase 2 (`QA_Test_CA`, TLS client/server profiles).

**Tests:** CERT-001 – CERT-009

---

## Why a relying party

OpenSSL checks alone test OpenSSL. A small service that **trusts `QA_Test_CA` and requires client certificates** gives Phases 5 and 6 a system under test: does it accept good certs, reject bad ones, and honor revocation?

### Relying party sketch

An nginx Deployment in the same kind cluster (separate from EJBCA's sidecar):

- Server cert from `QA_Test_CA` (`QA_Test_TLS_Server` profile) with SAN `localhost` or `qa-rp`.
- `ssl_client_certificate` = `QA_Test_CA` chain; `ssl_verify_client on;`
- Phase 6 adds `ssl_crl` (CRL from EJBCA).
- Exposed via a second NodePort + kind port mapping (e.g., host 9443). Adding a port mapping to kind requires recreating the cluster — alternatively use `kubectl port-forward` for this service only, since it's disposable.

Minimal nginx server block:

```nginx
server {
  listen 443 ssl;
  ssl_certificate     /etc/nginx/tls/rp.pem;
  ssl_certificate_key /etc/nginx/tls/rp-key.pem;
  ssl_client_certificate /etc/nginx/tls/qa-test-ca-chain.pem;
  ssl_verify_client on;
  ssl_verify_depth 3;
  location / { return 200 "client=$ssl_client_s_dn verify=$ssl_client_verify\n"; }
}
```

The response echoes the client DN and verification result — useful evidence.

---

## Producing bad certificates

| Case | How |
|---|---|
| Untrusted (CERT-003) | Rogue OpenSSL CA from Phase 1 |
| Expired (CERT-004) | Validity override on a test profile (start/end in the past), or OpenSSL-signed by a test CA you control |
| Not yet valid (CERT-005) | Validity override with a future start date |
| Bad signature (CERT-006) | Flip a byte in the DER signature (below) |
| Wrong hostname (CERT-007) | Connect to the relying party using a name not in its SAN |
| Wrong EKU (CERT-009) | Use a `QA_Test_TLS_Server` cert as a client cert |

Tamper a signature:

```bash
openssl x509 -in good.pem -outform DER -out good.der
cp good.der bad.der
# flip the last byte (signature is at the end of the DER)
python3 -c "import sys;b=bytearray(open('bad.der','rb').read());b[-1]^=0xFF;open('bad.der','wb').write(b)"
openssl x509 -in bad.der -inform DER -out bad.pem
openssl verify -CAfile qa-test-ca-chain.pem bad.pem   # expect signature failure
```

---

## Commands

```bash
# Chain verify
openssl verify -CAfile qa-root.pem -untrusted qa-test-ca.pem leaf.pem

# Client cert against relying party
curl --cacert qa-test-ca-chain.pem --cert leaf.pem --key leaf-key.pem https://localhost:9443/

# Hostname check
openssl s_client -connect localhost:9443 -servername wrong-name -verify_hostname wrong-name -CAfile qa-test-ca-chain.pem
```

---

## Exit criteria

- Relying party deployed (or documented reason for deferring).
- Valid and invalid trust scenarios executed with evidence.
- Several checks scripted (OpenSSL/curl or Playwright `request` with client certs).

## Results log

| Date | ID | Result | Evidence | Notes |
|---|---|---|---|---|
| | | | | |
