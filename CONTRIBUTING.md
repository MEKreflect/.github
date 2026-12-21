# Contributing to MEKreflect Open-Source Projects

Thank you for your interest in contributing to open-source repositories under `github.com/MEKreflect`.

## Engineering Principles

1. **Offline Reproducibility:** Tests and verification harnesses should run cleanly offline without silent network calls or hidden external state.
2. **Evidence Before Claims:** Any performance, security, or formal-proof claim in a pull request must include reproducible local commands and observed outputs.
3. **Clean Artifact Hygiene:**
   - Run Python tools with `PYTHONDONTWRITEBYTECODE=1 python3 -I -B` so no `__pycache__` directories or `.pyc` files enter the repository.
   - Never commit credentials, private signing files, personal paths, or temporary build artifacts.
4. **Fail-Closed Engineering:** Prefer explicit error returns, bounded inputs, and regression tests paired with benign negative controls.
5. **Licensing:** Public open-source repositories under `MEKreflect` generally use `Apache-2.0` unless otherwise noted in the repository `LICENSE` file. Contributions are accepted under the target repository's license.

## Before Opening a Pull Request

- Check repository-specific `CONTRIBUTING.md` and `SECURITY.md` files for local test commands.
- Keep pull requests focused, minimal, and easy to verify independently.
- Include exact test commands and results in the pull request description.

Questions can be directed to `info@mekreflect.com`.
