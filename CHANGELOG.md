# Changelog

## 1.0.0 (2026-12-17)

First release.

- Composite action that runs markdownlint-cli2 0.24.2 and lychee 0.24.2 (offline)
  from Docker images pinned by digest, with networking off and the repository
  mounted read-only.
- Inputs `globs`, `markdownlint`, `check-links` and `config`.
- Bundled default markdownlint configuration in `default-config/`.
- Self-test workflow and test fixtures.
