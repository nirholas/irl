# Security policy

## Reporting a vulnerability

Do not open a public issue for a security problem. Use GitHub's private report form:
https://github.com/nirholas/irl/security/advisories/new

Include the affected version, a minimal reproduction and the impact you expect. You will get an acknowledgement within three business days and a fix or mitigation plan within fourteen.

## Supported versions

The latest published minor version of `@three-ws/irl` receives fixes.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0`. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| Application signatures | This package is an HTTP client. It forwards the presence fix token in the `x-irl-fix` header and returns the signature fields the three.ws API produces (funding transfer and claim signatures, agent-signed world-line proofs). It generates, stores and verifies no keys and signs nothing itself. | The signatures are made server side by the agent wallet (Solana Ed25519), so they follow the on-chain protocol and cannot change here. Nothing to migrate in this package. |
| API keys and device tokens | An optional `apiKey` is sent as an `Authorization: Bearer` header and the anonymous device token as a header. Both are supplied by the caller, never logged or persisted by the package. The default API origin is https://three.ws, so they travel over TLS. | Transport keys are negotiated by the TLS stack of the host runtime (see the Transport row). The browser demo draws its device token from `crypto.randomUUID`. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
