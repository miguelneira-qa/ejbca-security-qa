# Phase 8 — Policy Enforcement (Negative Testing)

**Objective:** Prove profile and permission restrictions can't be bypassed — the negative counterpart to Phase 2's configuration.

**Status:** Not started
**Prerequisites:** Phase 2 expected-properties table (the oracle); Phase 3 REST enrollment working.

**Tests:** POL-001 – POL-008

---

## Approach

For each restriction in the Phase 2 table, craft a request that tries to exceed it, then check:

1. Was it rejected? With what message?
2. If accepted, does the issued certificate follow the profile (values overridden) or the request (a policy failure)?

Test via both RA Web and REST where possible — POL-008 checks that both paths enforce the same rules.

---

## Crafting CSRs

```bash
# Weak RSA (POL-001)
openssl req -new -newkey rsa:1024 -nodes -keyout weak-key.pem -out weak.csr -subj "/CN=qa-pol-001"

# Disallowed curve (POL-002) — pick one your profile doesn't permit
openssl ecparam -name secp384r1 -genkey -noout -out ec-key.pem
openssl req -new -key ec-key.pem -out ec.csr -subj "/CN=qa-pol-002"

# Extra EKU and SAN requested in CSR (POL-004, POL-005)
openssl req -new -newkey rsa:2048 -nodes -keyout extra-key.pem -out extra.csr \
  -subj "/CN=qa-pol-004" \
  -addext "extendedKeyUsage=serverAuth,codeSigning" \
  -addext "subjectAltName=DNS:not-allowed.example"

# Inspect what you're sending
openssl req -in extra.csr -noout -text
```

After issuance, compare with `openssl x509 -noout -ext keyUsage,extendedKeyUsage,subjectAltName`.

---

## Exit criteria

- Every Phase 2 restriction has at least one negative test.
- Results show whether EJBCA rejects or overrides, per path (UI vs REST).

## Results log

| Date | ID | Path (UI/REST) | Result | Evidence | Notes |
|---|---|---|---|---|---|
| | | | | | |
