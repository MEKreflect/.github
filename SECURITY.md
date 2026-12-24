# Security Policy

**MEKreflect** treats security vulnerabilities across its open-source verification repositories (`MEKreflect/MEKreflect`, `MEKreflect/ReflectBench`, `MEKreflect/homebrew-tap`, `MEKreflect/mek-lean-hygiene`, `MEKreflect/mek-rattle-boundary-tester`, `MEKreflect/mek-mcp-escape-lab`) and notarized binary distributions (`MEKreflect/MEKreflect-Releases`) as highest-priority engineering defects.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue, pull request, or public discussion for suspected security vulnerabilities (including sandbox escapes, policy bypasses, verifier bypasses, parser crashes, timing leaks, or cryptographic flaws).

Instead, report vulnerabilities privately through one of two channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** Open the affected repository under `https://github.com/MEKreflect`, navigate to `Security -> Advisories -> Report a vulnerability`, and submit a private advisory.
2. **Direct Email:** Send a report to `info@mekreflect.com` with the subject line `[SECURITY] <repository or component name>`.

Please include:

- Affected repository, release tag or commit SHA, and operating system (`uname -srm`).
- Minimal, reproducible steps that run strictly locally (loopback or disposable temporary directories only).
- Expected fail-closed behavior versus observed behavior.

## Offline Artifact and Signature Verification

Before running any downloaded MEKreflect binary or benchmark bundle, verify its integrity offline:

1. **Source Repository Integrity:** Every public code repository ships a root `SHA256SUMS.txt` manifest verifiable with `shasum -a 256 -c SHA256SUMS.txt` (macOS) or `sha256sum -c SHA256SUMS.txt` (Linux).
2. **macOS Apple Developer ID & Notarization (`MEKreflect/MEKreflect-Releases`):** All official macOS artifacts are signed by `MEKREFLEKT KONSULTANTS D.O.O.E.L.` with Hardened Runtime enabled (see [`LEGAL.md`](LEGAL.md) and [`https://mekreflect.com/legal/#entity-alignment`](https://mekreflect.com/legal/#entity-alignment)). Verify offline:
   - `codesign --verify --strict --verbose=2 -R '=anchor apple generic and certificate leaf[subject.OU] = "UQBGWBWKAD"' <artifact>`
   - `xcrun stapler validate MEKProof-darwin-arm64.dmg`
   - `spctl --assess --type open --context context:primary-signature -vv MEKProof-darwin-arm64.dmg`
3. **Post-Quantum Offline Attestation Receipts (`FIPS 204 ML-DSA-87`):** Public signer key SHA-256 fingerprint is pinned at [`https://mekreflect.com/developers/SHA256SUMS`](https://mekreflect.com/developers/SHA256SUMS) (`41741af288a7aa050b3ffe25aeee03eeee02bc1493cdce595a6bf7a99ff2fec1`). See [`https://mekreflect.com/developers/`](https://mekreflect.com/developers/) for the full artifact registry and verification checklist.

## Response Targets

- **Acknowledgment:** Within 72 hours of receipt.
- **Triage and Remediation:** Within 14 days for confirmed high-severity issues, paired with automated regression tests and updated integrity manifests (`SHA256SUMS.txt`).
- **Coordinated Disclosure:** We coordinate public disclosure timelines with the reporter once a verified fix is ready.

## Safe Harbor

Good-faith security research conducted exclusively against local copies of MEKreflect software (without targeting third-party infrastructure, external networks, or user data) is welcomed and authorized under this policy.
