# Security Policy

MEKREFLECT CONSULTANTS DOOEL Skopje takes security vulnerabilities in our open-source benchmarks, verification harnesses, and commercial software seriously.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue, pull request, or public discussion for suspected security vulnerabilities (including sandbox escapes, policy bypasses, verifier bypasses, parser crashes, or cryptographic flaws).

Instead, report vulnerabilities privately through one of two channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** Open the affected repository on `github.com/MEKreflect`, navigate to `Security -> Advisories -> Report a vulnerability`, and submit a private advisory.
2. **Direct Email:** Send a report to `info@mekreflect.com` with the subject line `[SECURITY] <repository or component name>`.

Please include:

- Affected repository, release tag or commit SHA, and operating system (`uname -srm`).
- Minimal, reproducible steps that run strictly locally (loopback or disposable temporary directories only).
- Expected fail-closed behavior versus observed behavior.

## Response Targets

- **Acknowledgment:** Within 72 hours of receipt.
- **Triage and Remediation:** Within 14 days for confirmed high-severity issues, paired with automated regression tests and updated integrity manifests (`SHA256SUMS.txt`).
- **Coordinated Disclosure:** We coordinate public disclosure timelines with the reporter once a verified fix is ready.

## Safe Harbor

Good-faith security research conducted exclusively against local copies of MEKreflect software (without targeting third-party infrastructure, external networks, or user data) is welcomed and authorized under this policy.
