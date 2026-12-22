# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `src/lib.fc` re-exports the fastC prelude's `mod crypto`, so the package can be added with `fastc add` and imported under its own name: SHA-256 (one-shot and streaming), HMAC-SHA-256, constant-time compare and secure random bytes. This is the first version with code; `fastc.toml` is at 0.2.0 and requires fastC 1.3 or later.
- `examples/smoke.fc`, a runnable example.
- CI that fails if `src/lib.fc` has no code, type-checks and format-checks the package, adds it to a new project with `fastc add` and runs the example, on Linux and macOS, against the latest fastC release (cosign-verified) and fastC main built from source.

### Fixed

- README and AGENTS.md now say what the package is: a facade over the fastC prelude, with no implementation of its own. Earlier text described it as an independent or finished implementation.

## [0.1.0] - 2026-06-06

### Added

- Preview of the planned API (SHA-256, HMAC, constant-time compare and secure random), documented in the README.

Note: `src/lib.fc` in this tag contained comments only, so the package had no code to vendor. See the correction on the [v0.1.0 release](https://github.com/fastc-lang/fastc-core-crypto-primitives/releases/tag/v0.1.0).

[Unreleased]: https://github.com/fastc-lang/fastc-core-crypto-primitives/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/fastc-lang/fastc-core-crypto-primitives/releases/tag/v0.1.0
