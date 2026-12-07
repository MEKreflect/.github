<p align="center">
  <a href="https://mekreflect.com">
    <img src="./mekreflect-banner.svg" alt="MEKreflect: Ask first. Act second." width="880" />
  </a>
</p>

# MEKreflect

**Ask first. Act second.**

We build the safety layer that lets people hand work to AI and machines without losing control: every command decided before it runs, and recorded with receipts anyone can check offline.

## Five Plain Answers

### 1. What It Is
Standalone macOS (Apple Silicon) and Linux (`x86_64`) software built by **MEKREFLECT CONSULTANTS DOOEL Skopje** for deterministic AI agent control, post-quantum cryptography, encrypted computing, and reproducible formal verification.

### 2. What It Does
It stops AI agents from reading protected files, running unauthorized shell commands, sending data out to unapproved destinations, or crossing budget limits without explicit rules, and writes tamper-evident audit receipts for every decision.

### 3. Where It Goes
It runs locally on your own workstation or server between your AI tools (including Model Context Protocol `MCP` clients and servers), your files, and your operating system. Zero cloud lock-in and zero third-party telemetry.

### 4. How It Runs
Commercial systems ship as self-contained macOS and Linux binaries verified offline. Open-source verification harnesses (such as `ReflectBench` under `Apache-2.0`) run directly from a clean checkout using Python `3.9+` standard library only, with zero external dependencies and zero signup walls.

### 5. What It Can Become
A verifiable execution layer spanning AI tool boundaries, post-quantum signed receipts (`FIPS 203`, `FIPS 204`, `FIPS 205`), homomorphic computation, constant-time low-level kernels, and machine-checked mathematical proofs in Lean `4.36.0`, bounded strictly by what is measured and proved.

## Public Engineering Focus

| Area | Scope | Verification Posture |
| :-- | :-- | :-- |
| **AI Agent Control & Benchmarks** | Deterministic tool-call mediation, `MCP` stdio/HTTP/UDS policy gates, crash-durable quotas, and `ReflectBench` (`Apache-2.0`) | Physical filesystem `lstat`/SHA-256 diffs, Track 6 transcript reconciliation, offline `ML-DSA-87` receipt checks |
| **Post-Quantum Cryptography** | Pure-C11 implementations of `FIPS 203` (`ML-KEM`), `FIPS 204` (`ML-DSA`), `FIPS 205` (`SLH-DSA`), and hybrid KEMs | Verified against Wycheproof, NIST ACVP, multi-implementation wire interop, and dual-OS constant-time (`Dudect`) testing |
| **Encrypted & Scientific Computing** | Pure-C11 lattice homomorphic encryption (`pq128` parameter sets) and deterministic scientific kernels | Reproducible unit parity suites, strict error-return failure handling, and verified bounds |
| **Formal Verification (`Lean 4.36.0`)** | Machine-checked mathematical and systems proofs with zero `sorry` and zero custom axioms | Exact two-tier reporting: `610` choice-free core theorems (`19` files) and `8,503` deduplicated first-party theorems (`514` files) |

Open-source benchmarks, verification harnesses, and public Lean `4.36.0` formalizations are published under this organization.

## Honest Scope & Boundaries

- **Cryptographic Certification Status:** Pure-C11 `FIPS 203` / `FIPS 204` / `FIPS 205` libraries are tested against Wycheproof, ACVP, and cross-implementation wire vectors; formal FIPS 140-3 CMVP laboratory validation is not claimed.
- **Rust Memory-Safety Boundary:** Zero-`unsafe` pure-Rust compilation (`#![forbid(unsafe_code)]`) applies strictly to the core policy, proxy, and CLI binaries. Optional Linux OS-containment daemons use scoped `unsafe` OS syscalls (Landlock, `seccomp`, namespaces) and platform libraries where required by the kernel ABI.
- **Threat-Model Clarity:** Runtime mediation governs tool calls passing through the monitored boundary and cannot by itself prevent out-of-band host compromise occurring outside that boundary unless paired with OS kernel confinement.

## Links & Documentation

- Website: [mekreflect.com](https://mekreflect.com)
- Developers Hub: [mekreflect.com/developers/](https://mekreflect.com/developers/)
- R&D & Technical Paper: [mekreflect.com/whitepaper/](https://mekreflect.com/whitepaper/)
- Security Policy: [SECURITY.md](https://github.com/MEKreflect/.github/blob/main/SECURITY.md)
- Contributing: [CONTRIBUTING.md](https://github.com/MEKreflect/.github/blob/main/CONTRIBUTING.md)

## Legal Entity & Contact

`MEKREFLECT CONSULTANTS DOOEL Skopje` | `EMBS 7416075` | `EDB 4032020544922`
`Bulevar Kuzman Josifovski - Pitu br. 19-6/29, 1000 Skopje - Aerodrom, Republic of North Macedonia`
Patent Priority Reference: `MK/P/2026/631` (filed `20-11-2026`)
General & Security Contact: `info@mekreflect.com`
