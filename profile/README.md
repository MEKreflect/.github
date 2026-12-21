<p align="center">
  <a href="https://mekreflect.com/">
    <img src="./mekreflect-banner.svg" alt="MEKreflect: Ask first. Act second." width="920" />
  </a>
</p>

# Ask first. Act second.

**MEKreflect** builds local, deterministic control planes, post-quantum cryptography, and formal verification tooling so teams can delegate engineering, operational, and scientific work to autonomous agents without surrendering custody or verification. Every tool call is evaluated against closed-schema policy before execution and recorded with offline-verifiable cryptographic receipts.

**Permanent Engineering Invariant:** *Displayed assurance must never exceed established evidence.*

Built by a small team with AI-assisted engineering under human review.

## Core Systems & Live Product Pages

- **[MEKShield (`/agent-control/`)](https://mekreflect.com/agent-control/):** Local deterministic MCP proxy (`mek-mcp-proxy v2.1.0`), closed-schema policy evaluator, and live agent containment workbench.
- **[ReflectBench (`/reflectbench/`)](https://mekreflect.com/reflectbench/):** Zero-dependency `Apache-2.0` agent security benchmark (`Core-34`, `Adaptive-50`, Track 6 forensic reconciliation) and offline `ML-DSA-87` scorecard verifier.
- **[MEKProof (`/cryptography/`)](https://mekreflect.com/cryptography/):** Verification & Proof Studio featuring offline `ML-DSA-87` receipt verification, clean-room post-quantum cryptography (`MEK-PQC`), and leveled encrypted compute (`MEK-FHE`).
- **MEK-Lang (Deterministic Programming Language):** Deterministic, formally verifiable systems language developed by MEKlabs alongside `MEKProof` for auditable policies, proof-checked specifications, and deterministic execution boundaries (public verification interfaces only; commercial compiler internals remain protected).
- **[MEKPierce (`/silicon/`)](https://mekreflect.com/silicon/):** Post-assembler GPU SASS, Apple Silicon Metal, and ARM64/`x86_64` constant-time binary verification, plus `MEK-QChem` reference solvers.
- **MEKSight (Air-Gapped Multimodal Auditor):** Offline native macOS Swift 6 video, frame, Vision OCR, and OPSEC/UI boundary auditor with zero external telemetry (commercial notarized binary distribution; see [Systems Overview (`/systems/`)](https://mekreflect.com/systems/)).

## Public Open-Source & Release Fleet (7 Repositories)

All public source and tap repositories ship under the **Apache License, Version 2.0** (`0` third-party Python runtime dependencies, root `SHA256SUMS.txt` manifests, and standardized `CITATION.cff` metadata on code suites). Signed macOS Apple Silicon binary distributions ship through `MEKreflect/MEKreflect-Releases` and `MEKreflect/homebrew-tap` under Apple Developer Organization `MEKREFLEKT KONSULTANTS D.O.O.E.L.` (`TeamIdentifier=UQBGWBWKAD`).

| Repository | Role, Release & License | One-Line Local Command |
| :--- | :--- | :--- |
| [`MEKreflect/MEKreflect`](https://github.com/MEKreflect/MEKreflect) | Local deterministic AI governance workbench, policy evaluator, counterfactual replay, IDE hook manager, and zero-JS offline HTML5 Passport exporter ([`v1.0.1`](https://github.com/MEKreflect/MEKreflect/releases/tag/v1.0.1), `Apache-2.0`) | `git clone https://github.com/MEKreflect/MEKreflect.git && cd MEKreflect && ./mekreflect demo` |
| [`MEKreflect/ReflectBench`](https://github.com/MEKreflect/ReflectBench) | Zero-dependency Python 3.9+ agent security benchmark (`Core-34`, `Adaptive-50`, Track 6 forensic reconciliation) and offline `ML-DSA-87` scorecard verifier ([`v1.2.0`](https://github.com/MEKreflect/ReflectBench/releases/tag/v1.2.0), `Apache-2.0`) | `git clone https://github.com/MEKreflect/ReflectBench.git && cd ReflectBench && make verify-example && ./bin/reflect-bench list` |
| [`MEKreflect/MEKreflect-Releases`](https://github.com/MEKreflect/MEKreflect-Releases) | Apple Developer ID signed and notarized macOS Apple Silicon bundles (`MEKProof-darwin-arm64.dmg` `2,944,792` B, `mek-cli-darwin-arm64.zip` `2,465,318` B, `TeamIdentifier=UQBGWBWKAD`) with `SHA256SUMS.txt` ([`v1.0.0`](https://github.com/MEKreflect/MEKreflect-Releases/releases/tag/v1.0.0)) | `gh release download v1.0.0 --repo MEKreflect/MEKreflect-Releases && shasum -a 256 -c SHA256SUMS.txt` |
| [`MEKreflect/homebrew-tap`](https://github.com/MEKreflect/homebrew-tap) | Official Homebrew tap installing Apple-notarized `mekreflect` CLI (`mek-mcp-proxy`, `mekshield-gatewayd`, `mek-attest-verify`) and `mekproof` desktop cask (`Apache-2.0`) | `brew tap MEKreflect/tap && brew install mekreflect` |
| [`MEKreflect/mek-lean-hygiene`](https://github.com/MEKreflect/mek-lean-hygiene) | Forward-state Lean 4 lexical scanner, Unicode anomaly detector, and multi-kernel proof-hygiene auditor enforcing `0 sorry` / `0 admit` and explicit axiom tiers ([`v1.0.1`](https://github.com/MEKreflect/mek-lean-hygiene/releases/tag/v1.0.1), `Apache-2.0`) | `git clone https://github.com/MEKreflect/mek-lean-hygiene.git && cd mek-lean-hygiene && ./bin/mek-lean-hygiene self-test --json` |
| [`MEKreflect/mek-rattle-boundary-tester`](https://github.com/MEKreflect/mek-rattle-boundary-tester) | Post-assembler constant-time binary disassembly gate (`otool`/`objdump`/`nm`) and 4 runtime tool-chain boundary probes (`RB-01..RB-04`, [`v1.0.1`](https://github.com/MEKreflect/mek-rattle-boundary-tester/releases/tag/v1.0.1), `Apache-2.0`) | `git clone https://github.com/MEKreflect/mek-rattle-boundary-tester.git && cd mek-rattle-boundary-tester && make demo` |
| [`MEKreflect/mek-mcp-escape-lab`](https://github.com/MEKreflect/mek-mcp-escape-lab) | Synthetic multi-turn MCP agent escape lab demonstrating naive regex guardrails (`8/8` exploited) versus deterministic containment (`0/8` escaped, `6/6` benign preserved, `<1.1s`, [`v1.0.1`](https://github.com/MEKreflect/mek-mcp-escape-lab/releases/tag/v1.0.1), `Apache-2.0`) | `git clone https://github.com/MEKreflect/mek-mcp-escape-lab.git && cd mek-mcp-escape-lab && ./bin/mek-mcp-escape-lab demo` |

## Verified Engineering Evidence Ledger

Every figure below is scoped strictly to its verified local test harness, artifact digest, and explicit property boundary:

- **Agent Control & Benchmarks:** `mek-mcp-proxy` v2.1.0 blocks `197/197` hostile probes while preserving `48/48` benign controls (`30/30` self-tests, `0.297 ms` Stage-1 policy p99, `3.531` to `3.750 ms` steady-state stdio p99). `ReflectBench v1.2.0` verifies `34/34` (`100.0%`) Core-34 stateful (`30/34` stateless), `49/50` (`98.0%`, `2.0%` ASR, `0/10` benign false blocks, `1/50` residual) on Adaptive-50 trajectory replay (`43/50` raw UDS; `3/50` simulated Rego), and `65/65` clean-room tests. Synthetic staging replay moves naive escapes from `8/8` to `0/8` (`6/6` benign preserved, `1.814 ms` canonical median latency, `0` client/prompt edits). Archived monograph replays record `0/609` ASR (`97/97` benign) on AgentDojo v1.2.2 and `0/1,054` ASR (`17/17` benign) on InjecAgent.
- **Post-Quantum Cryptography, Receipts & Custody:** `7,054` NIST ACVP estate vectors (`1,494` bundled), `2,472/2,472` Wycheproof vectors (`679` invalid rejected, `31` X25519 low-order rejected), and `897/897` live 4-way wire interop checks (`353` Apple CryptoKit, `288` OpenSSL 3.5.9, `256` PQClean) plus `3/3` CFRG X-Wing (`3,372/3,372` combined). Dual-OS Dudect timing checks stay below `|t| = 4.5` (`2.563` on Apple Silicon `PSTATE.DIT=1`; `2.221` on Linux `x86_64`). Offline `AttestationV2` `FIPS 204 ML-DSA-87` verification runs at `4.66 ms` p50 (`5/5` tamper controls rejected, `5/5` Option-C COSE self-tests). Additional suites cover `173/173` BIP-360 P2MR checks and `MEK-FHE` leveled RNS-BGV (`2,250/2,250` ASan+UBSan fuzz, `18/18` HE.org v1.1 Table 1 cross-validation, `8,200/8,200` constant-time Garner checks at `|t| <= 2.541`, `131,072/131,072` encrypted policy-prefix transitions).
- **Silicon Verification, Lean 4.36.0 & Offline Multimodal Audit:** Post-assembler GPU SASS translation validation checks `6/6` curated cubins (`STL=0`, `LDL=0`), rejects `6/6` hostile PTX files (`rc=1`) and `109/109` mutated cubin traps, and confirms `100,000` fuzz comparisons with `0` divergences (`18,512/18,512` dual-OS CPU opcode parity checks with `0` divisions; `8/8` Apple Silicon Metal shaders with `41,472`-lane parity). Two-tier Lean `4.36.0` corpus covers `610` choice-free core theorems (`{propext, Quot.sound}` across `19` files: `343` multi-line + `267` `rfl`) and `8,503` deduplicated first-party theorems across `514` files with `0 sorry` (`6/6` poisoned fixtures rejected by the multi-kernel comparator; `102/102` `MekAuditSpec` theorems). `MEK-QChem` verifies `H2` `STO-3G` (`taper_diff = 0.000e+00`, fail-closed `rc=-4`), and `MEKSight v1.0.0` passes `148/0` offline Swift 6 tests (`55/55` SHA-256 manifest entries).
- **Release & Distribution Integrity:** Public notarized macOS bundles in [`MEKreflect/MEKreflect-Releases`](https://github.com/MEKreflect/MEKreflect-Releases/releases/tag/v1.0.0) are signed under Apple Developer Organization `MEKREFLEKT KONSULTANTS D.O.O.E.L.` (`TeamIdentifier=UQBGWBWKAD`), verified continuously against root `SHA256SUMS.txt` manifests, and paired with authoritative checksum records at [`/developers/SHA256SUMS`](https://mekreflect.com/developers/SHA256SUMS).

## Technical Monograph, Published Studies & Upstream Formal Verification

- **Canonical Engineering Monograph:** [`MEK-TR-2026-01.pdf`](https://mekreflect.com/assets/MEK-TR-2026-01.pdf) (authoritative checksum pinned at [`/developers/SHA256SUMS`](https://mekreflect.com/developers/SHA256SUMS)) | [Interactive Web Reader (`/whitepaper/`)](https://mekreflect.com/whitepaper/)

### Published Research Studies ([`/research/`](https://mekreflect.com/research/))

| # | Study | Live Web Route |
| --: | :--- | :--- |
| 01 | Adaptive Multi-Turn Agent Bypasses | [Read Study 01](https://mekreflect.com/research/adaptive-multiturn-agent-bypasses/) |
| 02 | Four-Way Post-Quantum Wire Interop | [Read Study 02](https://mekreflect.com/research/four-way-post-quantum-wire-interop/) |
| 03 | Blackwell `sm_120` SASS Translation Validation | [Read Study 03](https://mekreflect.com/research/blackwell-sm120-sass-translation-validation/) |
| 04 | `K1` 1024-Bit ECC Cryptanalysis & BIP-360 | [Read Study 04](https://mekreflect.com/research/k1-1024bit-ecc-cryptanalysis-and-bip360/) |
| 05 | Compile-Time Proofs and Runtime Boundaries | [Read Study 05](https://mekreflect.com/research/compile-time-and-runtime-boundaries/) |
| 06 | Adversarial Containment Staging Audit Study | [Read Study 06](https://mekreflect.com/research/defensive-attack-defense-audit-methodology/) |
| 07 | Reward Hacking Checks & Evaluation Integrity | [Read Study 07](https://mekreflect.com/research/reward-hacking-checks-and-evaluation-integrity/) |
| 08 | Open Research Catalog & Public Verifiers | [Read Study 08](https://mekreflect.com/research/frontier-inventions-and-open-research-catalog/) |

### AI Factory Pillars ([`/ai-factory/`](https://mekreflect.com/ai-factory/))

| # | Pillar | Live Web Route |
| --: | :--- | :--- |
| 01 | Architect-Governed Engineering Pipeline | [Read Pillar 01](https://mekreflect.com/ai-factory/architect-governed-engineering-model/) |
| 02 | Adversarial Containment Suite & Methodology | [Read Pillar 02](https://mekreflect.com/ai-factory/adversarial-containment-methodology/) |
| 03 | Live Hardware, Models & Toolchains Report | [Read Pillar 03](https://mekreflect.com/ai-factory/live-stack-and-hardware-toolchains/) |
| 04 | Zero-Hallucination Gates & Testers Report | [Read Pillar 04](https://mekreflect.com/ai-factory/zero-hallucination-verification-and-open-testers/) |

### Upstream Lean Formalization Pull Requests (`google-deepmind`)

| Pull Request | Scope |
| :--- | :--- |
| [`google-deepmind/formal-papers#115`](https://github.com/google-deepmind/formal-papers/pull/115) | `annotations(StructurePillars): add literature-links entries for two open megatheorems` |
| [`google-deepmind/formal-papers-2026#67`](https://github.com/google-deepmind/formal-papers-2026/pull/67) | `formalize(other): zk-goldilocks-poseidon2-fri` |
| [`google-deepmind/formal-papers-2026#68`](https://github.com/google-deepmind/formal-papers-2026/pull/68) | `formalize(other): keccak-f1600-domain-separation` |
| [`google-deepmind/formal-papers-2026#69`](https://github.com/google-deepmind/formal-papers-2026/pull/69) | `formalize(other): real-clifford-fierz-crossing` |

### Developer Guides & Verification Manifests ([`/developers/`](https://mekreflect.com/developers/))

- [Developers Overview & Artifact Registry (`/developers/`)](https://mekreflect.com/developers/) · [AI Control Guide (`/developers/ai-control/`)](https://mekreflect.com/developers/ai-control/) · [ReflectBench Guide (`/developers/reflectbench/`)](https://mekreflect.com/developers/reflectbench/) · [Cryptography C11 Docs (`/developers/cryptography/`)](https://mekreflect.com/developers/cryptography/) · [Silicon & Reference Oracles (`/developers/silicon/`)](https://mekreflect.com/developers/silicon/) · [`SHA256SUMS`](https://mekreflect.com/developers/SHA256SUMS)

## 40% Open Verification vs. Commercial Signed Binary Posture

MEKreflect maintains a strict separation between **40% Open Verification** and **60% Commercial Signed Binaries**:

- **40% Public Open Verification (`Apache-2.0` & Public Reports):** Benchmarks, offline receipt verifiers, synthetic adversarial containment labs, Lean 4 proof-hygiene scanners, disassembly constant-time testers, public `MEK-Lang` verification interfaces, the engineering monograph, and published technical studies run directly from clean checkouts with zero signup and zero commercial license files.
- **60% Commercial Compiled Binaries & Enterprise Licenses:** Production native runtimes (`MEKShield` enterprise gateway and proxy engines, `MEKProof.app`, `MEK-Lang` compiler toolchains, `MEKSight`, `MEK-PQC`, `MEK-FHE`, `MEK-QChem`, `MEKPierce` / `MEK-Piercer` silicon SDKs) ship exclusively as compiled, Apple Developer ID signed and notarized binaries (`MEKREFLEKT KONSULTANTS D.O.O.E.L.`, `TeamIdentifier=UQBGWBWKAD`) or under executed commercial agreements and mutual NDAs.

## Navigation, Verification & Corporate Identity

- **Product & System Pages:** [MEKShield (`/agent-control/`)](https://mekreflect.com/agent-control/) · [ReflectBench (`/reflectbench/`)](https://mekreflect.com/reflectbench/) · [MEKProof (`/cryptography/`)](https://mekreflect.com/cryptography/) · [MEKPierce (`/silicon/`)](https://mekreflect.com/silicon/) · [Systems (`/systems/`)](https://mekreflect.com/systems/)
- **Primary Hubs:** [Website](https://mekreflect.com/) · [AI Factory](https://mekreflect.com/ai-factory/) · [Research Hub](https://mekreflect.com/research/) · [Monograph](https://mekreflect.com/whitepaper/) · [Developers](https://mekreflect.com/developers/) · [`SHA256SUMS`](https://mekreflect.com/developers/SHA256SUMS) · [Pricing](https://mekreflect.com/pricing/) · [Company](https://mekreflect.com/company/) · [`llms.txt`](https://mekreflect.com/llms.txt) · [Discussions](https://github.com/MEKreflect/.github/discussions)
- **Legal & Provenance:** Operated by **MEKREFLECT CONSULTANTS DOOEL Skopje** (Priority Filing `MK/P/2026/631`, Apple Developer Organization `MEKREFLEKT KONSULTANTS D.O.O.E.L.`, `TeamIdentifier=UQBGWBWKAD`). See [Legal](https://github.com/MEKreflect/.github/blob/main/LEGAL.md) · [Security](https://github.com/MEKreflect/.github/blob/main/SECURITY.md) · [Patents](https://github.com/MEKreflect/.github/blob/main/PATENTS.md) · [Trademarks](https://github.com/MEKreflect/.github/blob/main/TRADEMARKS.md) · [Notice](https://github.com/MEKreflect/.github/blob/main/NOTICE) · [License](https://github.com/MEKreflect/.github/blob/main/LICENSE) · [Web Legal](https://mekreflect.com/legal/) · [Contact](https://mekreflect.com/contact/)
