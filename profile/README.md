<p align="center">
  <a href="https://mekreflect.com/">
    <img src="./mekreflect-banner.svg" alt="MEKreflect: Ask first. Act second." width="920" />
  </a>
</p>

# Ask first. Act second.

**MEKreflect** builds local-first AI agent execution controls, tamper-evident offline audit records, air-gapped macOS visual review, and open local evaluation benchmarks. Every tool call is evaluated against closed-schema policy before execution and recorded with offline-verifiable cryptographic receipts.

**Permanent Engineering Invariant:** *Displayed assurance must never exceed established evidence.*

## Quickstart (60 Seconds)

```sh
git clone https://github.com/MEKreflect/MEKreflect.git && cd MEKreflect && ./mekreflect demo --mode portable --headless --json
curl -fsSLO https://github.com/MEKreflect/MEKreflect-Releases/releases/download/v1.0.0/SHA256SUMS.txt && curl -fsSLO https://github.com/MEKreflect/MEKreflect-Releases/releases/download/v1.0.0/mek-cli-darwin-arm64.zip && shasum -a 256 -c --ignore-missing SHA256SUMS.txt
brew install MEKreflect/tap/mekreflect && brew test mekreflect
```

## Shipped Products

- **[MEKShield (`/agent-control/`)](https://mekreflect.com/agent-control/):** Local deterministic MCP proxy (`mek-mcp-proxy`), closed-schema policy evaluator, and pre-execution AI agent containment workbench.
- **[MEKProof (`/mekproof/`)](https://mekreflect.com/mekproof/):** Tamper-evident offline signed audit records, read-only flight-recorder inspection, and license-key-free offline receipt verification (`mek-attest-verify`).
- **[MEKSight (`/meksight/`)](https://mekreflect.com/meksight/):** Air-gapped native macOS Swift 6 video, frame, Vision OCR, and privacy and UI-boundary auditor (`148/148` offline Swift 6 tests, zero external telemetry).
- **[ReflectBench (`/reflectbench/`)](https://mekreflect.com/reflectbench/):** Zero-dependency `Apache-2.0` Python 3.10+ agent security benchmark (`Core-34`, `Adaptive-50`, Track 6 forensic reconciliation) and offline scorecard verifier.

## Core Repositories

| Repository | Role & License | Local Command |
| :--- | :--- | :--- |
| [`MEKreflect/MEKreflect`](https://github.com/MEKreflect/MEKreflect) | Local deterministic AI agent firewall, policy workbench, counterfactual replay, IDE hook manager, and zero-JS offline HTML5 Passport (`Apache-2.0`) | `git clone https://github.com/MEKreflect/MEKreflect.git && cd MEKreflect && ./mekreflect demo --mode portable --headless --json` |
| [`MEKreflect/ReflectBench`](https://github.com/MEKreflect/ReflectBench) | Zero-dependency Python 3.10+ agent security benchmark (`Core-34`, `Adaptive-50`, Track 6) and offline receipt verifier (`Apache-2.0`) | `git clone https://github.com/MEKreflect/ReflectBench.git && cd ReflectBench && make verify-example && ./bin/reflect-bench run --adapter demo-opa-rego --suite all` |
| [`MEKreflect/mek-mcp-escape-lab`](https://github.com/MEKreflect/mek-mcp-escape-lab) | Local deterministic multi-turn MCP containment lab comparing naive regex guardrails (`8/8` exploited) against deterministic containment (`0/8` escaped, `6/6` benign preserved, `Apache-2.0`) | `git clone https://github.com/MEKreflect/mek-mcp-escape-lab.git && cd mek-mcp-escape-lab && ./bin/mek-mcp-escape-lab demo` |
| [`MEKreflect/MEKreflect-Releases`](https://github.com/MEKreflect/MEKreflect-Releases) | Signed and Apple-notarized macOS Apple Silicon binary bundles (`MEKProof-darwin-arm64.dmg`, `mek-cli-darwin-arm64.zip`) with `SHA256SUMS.txt` (also via [`MEKreflect/homebrew-tap`](https://github.com/MEKreflect/homebrew-tap)) | `brew install MEKreflect/tap/mekreflect && brew test mekreflect` |

## Verified Engineering Evidence

Every figure below is scoped strictly to its verified local test harness, artifact digest, and explicit property boundary:

- **MEKShield & ReflectBench:** `mek-mcp-proxy` blocks `197/197` hostile probes while preserving `48/48` benign controls (`30/30` self-tests, `0.297 ms` Stage-1 policy p99, `3.531` to `3.750 ms` steady-state stdio p99). `ReflectBench` verifies `34/34` (`100.0%`) Core-34 stateful (`30/34` stateless), `49/50` (`98.0%`, `2.0%` ASR, `0/10` benign false blocks) on Adaptive-50 trajectory replay (`43/50` raw UDS; `3/50` Python Rego-style stateless baseline), and `65/65` clean-room tests. Local deterministic staging replay moves naive escapes from `8/8` to `0/8` (`6/6` benign preserved, `1.814 ms` canonical median latency).
- **MEKProof & MEKSight:** Offline `AttestationV2` `FIPS 204 ML-DSA-87` receipt verification runs at `4.66 ms` p50 (`5/5` tamper controls rejected, `5/5` Option-C COSE self-tests). `MEKSight` passes `148/148` offline Swift 6 tests (`55/55` SHA-256 manifest entries).
- **Release & Distribution Integrity:** Notarized macOS bundles in [`MEKreflect/MEKreflect-Releases`](https://github.com/MEKreflect/MEKreflect-Releases) and [`MEKreflect/homebrew-tap`](https://github.com/MEKreflect/homebrew-tap) are verified offline against [`SECURITY.md`](https://github.com/MEKreflect/.github/blob/main/SECURITY.md) and out-of-band digests at [`/developers/SHA256SUMS`](https://mekreflect.com/developers/SHA256SUMS).

## Open Verification vs. Commercial Distributions

- **Open Verification (`Apache-2.0`):** Benchmarks, offline receipt verifiers, local deterministic containment labs, and developer harnesses run directly from clean checkouts with zero signup and no license key required.
- **Commercial Distributions:** Compiled, Apple Developer ID signed and notarized native runtimes (`MEKShield` enterprise gateway and proxy engines, `MEKProof.app`, and `MEKSight`) ship through [`MEKreflect/MEKreflect-Releases`](https://github.com/MEKreflect/MEKreflect-Releases), [`MEKreflect/homebrew-tap`](https://github.com/MEKreflect/homebrew-tap), or under executed commercial agreements.

## Developer Guides & Verification Manifests

- [Developers Overview (`/developers/`)](https://mekreflect.com/developers/) · [MEKShield & MEKSight (`/developers/ai-control/`)](https://mekreflect.com/developers/ai-control/) · [MEKProof & Receipts (`/developers/mekproof/`)](https://mekreflect.com/developers/mekproof/) · [ReflectBench (`/developers/reflectbench/`)](https://mekreflect.com/developers/reflectbench/) · [`SHA256SUMS`](https://mekreflect.com/developers/SHA256SUMS)

## Applied Research Archive

- **Research Hub ([`/research/`](https://mekreflect.com/research/)):** Exploratory systems studies covering adaptive multi-turn containment, post-quantum wire interoperability, formal verification, and reference oracles.
- **Technical Monograph ([`/research/technical-paper/`](https://mekreflect.com/research/technical-paper/)):** Architecture and verification scope monograph (`MEK-TR-2026-01`), paired with companion Apache-2.0 proof-hygiene and boundary tools ([`mek-lean-hygiene`](https://github.com/MEKreflect/mek-lean-hygiene), [`mek-rattle-boundary-tester`](https://github.com/MEKreflect/mek-rattle-boundary-tester)).
- **Legal & Provenance:** Patent pending (`MK/P/2026/631`). See [Legal](https://github.com/MEKreflect/.github/blob/main/LEGAL.md) · [Security](https://github.com/MEKreflect/.github/blob/main/SECURITY.md) · [Patents](https://github.com/MEKreflect/.github/blob/main/PATENTS.md) · [Trademarks](https://github.com/MEKreflect/.github/blob/main/TRADEMARKS.md) · [Notice](https://github.com/MEKreflect/.github/blob/main/NOTICE) · [License](https://github.com/MEKreflect/.github/blob/main/LICENSE) · [Pricing](https://mekreflect.com/pricing/) · [Company](https://mekreflect.com/company/) · [Web Legal](https://mekreflect.com/legal/) · [Contact](https://mekreflect.com/contact/)
