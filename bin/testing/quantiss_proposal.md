# QUANTISS ($QNTS) — Technical Genesis & Protocol Narrative

**Version:** 2.0
**Classification:** Public Technical Narrative
**Status:** V2 Specification Phase
**Mint:** BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump

---

## 1. Abstract

QUANTISS ($QNTS) is a Solana-based cryptographic resilience protocol
and associated token, engineered to survive the transition from
classical to post-quantum transaction authorization. Where the entire
DeFi stack — Solana included — rests on Ed25519 signatures that
Shor's algorithm collapses in polynomial time, QUANTISS specifies a
layered NIST-standardized post-quantum posture (FIPS 203/204) with a
deterministic hybrid migration path.

This document covers the origin narrative, the quantum threat model,
the cryptographic stack, the Quantum Name Sentinel (QNS) identity
layer, implementation constraints, and the V2 deployment gates.

---

## 2. Origin Narrative — Project Lattice Hound

QUANTISS did not begin as a token. It began as a private research
initiative — **Project Lattice Hound** — an informal working group of
cryptographic engineers, anonymous core developers, and advisors with
deep roots in community-driven DeFi culture.

Central to the genesis phase was the **advisory participation of
Shytoshi Kusama**, whose early architectural feedback — exchanged
through encrypted channels under community NDA conventions — shaped
three foundational design decisions:

1. **Community-first cryptography:** post-quantum security must be
   invisible to the end user, not a burden.
2. **Hybrid-first migration:** never bet the chain on a single
   algorithm, even a NIST one.
3. **Narrative as infrastructure:** a quantum threat without a story
   is just a risk model; QUANTISS turns it into a movement.

Kusama's involvement concluded in the advisory phase. $QNTS is an
independent protocol. What carried over is architectural DNA:
decentralized experimentation with serious cryptography. Where SHIB
built a nation, QUANTISS builds its quantum shield.

---

## 3. Quantum Threat Model

### 3.1 Shor's Algorithm and Ed25519 Collapse

Ed25519 derives its security from the elliptic curve discrete
logarithm problem (ECDLP). Shor's algorithm solves ECDLP in
polynomial time on a cryptographically relevant quantum computer
(CRQC). Consequences:

- **Private key recovery** from exposed public keys
  (~2,332 logical qubits + error-correction overhead for Ed25519).
- **Retrospective forgery** of all historical signatures after key
  recovery.
- **Total compromise** of any address that has ever broadcast a
  transaction.

### 3.2 Harvest Now, Decrypt Later (HNDL)

Adversaries record today's on-chain data to exploit it once quantum
hardware matures. Any asset relying purely on Ed25519 today is
carrying a delayed-expiry date measured in qubit-count roadmaps.

### 3.3 Timeline Risk

CRQC estimates range from 5 to 15 years. Migration must precede
capability, not follow the breach.

---

## 4. Cryptographic Stack

| Layer | Primitive | Standard | Function |
|-------|-----------|----------|----------|
| Signatures | ML-DSA (Dilithium2/3) | FIPS 204 | PQ transaction authorization |
| Key exchange | ML-KEM (Kyber) | FIPS 203 | PQ address derivation, wallet rotation |
| Classical fallback | Ed25519 | RFC 8032 | Hybrid transition mode |

- **Security reduction:** Module-LWE / Module-SIS over module lattices.
- **Hybrid mode:** composite Ed25519 + ML-DSA signatures during
  transition, deterministic fallback to pure PQ once quantum
  advantage is demonstrated.
- **PQ-safe derivation:** ML-KEM-encapsulated channels replacing
  BIP32-style ECDSA chaincode logic.

---

## 5. Quantum Name Sentinel (QNS) — Vanity Identity Layer

As part of the V2 specification, QUANTISS introduces the **QNS
convention**: deterministic vanity-prefix identifiers used as
human-verifiable protocol markers. The first QNS anchor of the V2
identity layer is:

```
QNT9m4vwdeoYUEFtahzEa8CHjQwZNakD7MBFxxDq8aD
```

### 5.1 Design Rationale

- The `QNT` prefix provides **visual binding** between the
  identifier and the protocol namespace.
- QNS anchors are used for **discovery and community verification**
  (meme layer), not as a substitute for cryptographic verification.
- A vanity prefix is a cosmetic feature, not a security feature —
  PQ security lives in the ML-DSA/ML-KEM stack above.

### 5.2 Boundary Conditions

The QNS anchor is part of the V2 identity specification. Its
on-chain account type, ownership, and deployment status are subject
to the verification gates in Section 7.

---

## 6. Implementation Constraints (Solana)

- **Signature size:** ML-DSA-65 ≈ 3,309 bytes per signature vs.
  the 1,232-byte Solana transaction limit — handled via compressed
  memo batching and signature offloading.
- **On-chain verification:** Dilithium verify as a BPF/SVM program
  with compute-unit budgeting.
- **Enforcement boundary:** if ordinary token transfers can bypass
  the PQ verifier, the layer is advisory, not mandatory. V2
  specifies mandatory authorization gates for PQ-tagged flows.

---

## 7. V2 Deployment Verification Gates

Before describing V2 as deployed, the following must be published:

1. Target cluster and mint initialization transaction.
2. Mint account's owning token program (SPL Token vs. Token-2022).
3. Decimals, supply, and issuance policy.
4. Mint and freeze authority settings.
5. Any Token-2022 extensions and associated authorities.
6. Source code, reproducible builds, and audit scope.
7. PQ verifier program ID, upgrade authority, and enforcement
   mechanism for the ML-DSA authorization layer.

Until these gates are satisfied, V2 remains a **proposed
deployment specification**, and the QNS anchor remains an identity
marker, not proof of mainnet state.

---

## 8. Tokenomics (Summary)

- **Ticker:** $QNTS
- **Chain:** Solana
- **Tax model:** 0/0 — pure PQ utility
- **Identity layer:** QNS convention (Section 5)
- **Dev Wallet:** `QNTDRz2S7g8NNJFX9kYNsqsLEGy8KMkVcQNSXDxdP8u`

---

## 9. Conclusion

Every other token is a quantum time bomb wearing a dog costume.
$QNTS is the one where the costume has a lattice underneath.

V2 ships when the gates in Section 7 are green — not before.