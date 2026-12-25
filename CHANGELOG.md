# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `GET /openapi.json` now describes every REST endpoint the collector mounts. Ten report and search
  endpoints were missing, among them `/reports/calls-over-time`, `/reports/top-mcp-servers` and
  `/api/search`, which the README already pointed at. Shared query parameters are declared once under
  `components.parameters` and referenced from the endpoints.
- `scripts/ci/check-openapi-coverage.sh` fails when a mounted endpoint has no entry in the spec. It
  runs in the `cargo-test` CI job and is listed in the CONTRIBUTING validation steps, so the spec can
  no longer drift from the router unnoticed.

### Changed

- `install.sh` and `install.ps1` now check the installed Rust toolchain against the required
  minimum (1.97+) and fail fast with an actionable message instead of starting a build that will
  not compile.
- Declare `rust-version = "1.97"` in the workspace manifest and in every crate, and correct the
  documented requirement. `README.md`, `CONTRIBUTING.md` and the built-in docs page said Rust
  `1.75+`, which no toolchain could satisfy: cargo cannot even parse the v4 `Cargo.lock` before
  1.83, and `sqlx` 0.9 requires 1.94. Cargo now reports the real minimum up front instead of
  failing later with an unrelated error.

### Fixed

- Public README badges: remove the broken links to internal Jenkins and Sonar hosts and the
  Sonar token embedded in those URLs, which were unreachable outside the project network and
  exposed a credential in a public file.
- `GET /api/search` no longer answers HTTP 500 when the query contains characters that are not
  valid FTS5 syntax (for example `NEAR(`, `):(` or a NUL byte). The SQLite backend retries the
  search with every term quoted — the same input still matches literally — and reports a client
  error (`400`) instead of a server error if the query remains unusable. The Postgres backend was
  never affected, so behaviour now matches across both backends.

## [0.1.10] - 2026-10-03

### Added

- Capture quality matrix: fixture contracts + LIVE MITM + proxy-shaped e2e for cursor, antigravity, codex, claude-code, opencode, copilot-vscode, copilot-cli, copilot-eclipse, rust-rover, windsurf, jetbrains, gemini-cli.
- `scripts/ci/capture-matrix.sh` orchestrator + `capture-matrix-coverage.sh` layer alignment gate + `update-fixture-digests.sh`.
- Provider-host LIVE MITM: openrouter, deepseek, groq, gemini, mistral, fireworks, xAI (with `mcp_server` / prompt / timeline asserts).
- AI hosts: x.ai, together.xyz, perplexity.ai; Gemini/Azure model-from-path extraction.

### Changed

- Proxy marks OTLP span ERROR when upstream HTTP ≥ 400 (collector `ok=false`).
- Proxy UA→service detect expanded (windsurf, jetbrains, gemini-cli, rust-rover, eclipse).
- `detect_system` covers google/openrouter/deepseek/groq/mistral/fireworks/xai/together/perplexity/github-copilot.
- Capture LIVE asserts `/api/conversations`, timeline, `user_prompt`, and error status on 4xx.
- Jenkins / GHA wire coverage gate + expanded capture e2e.

### Security

- API key at-rest hashing: **Argon2id** (replaces SHA-256) — clears CodeQL `rust/weak-sensitive-data-hashing`.
- `keys create` writes the one-time secret to `--out PATH` (mode 0600) instead of printing it — clears CodeQL `rust/cleartext-logging`.

## [0.1.9] - 2026-07-21

### Added

- `install-full.sh` / `install-full.ps1` — one-liner for collector + HTTPS proxy.
- `AGENT_METER_WITH_PROXY=1` on `install.sh` / `install.ps1` to chain proxy install.
- Postgres smoke tests: `reset_all_events`, `top_agents`, `calls_over_time`.
- Admin middleware integration tests (loopback allow / remote 403).
- CI `install-scripts-check.sh` — `bash -n` on all installers.

## [0.1.8] - 2026-07-21

### Added

- `GET /openapi.json` — OpenAPI 3.1 spec for collector REST/query endpoints.
- `GET /api/version` — version, `require_api_key`, and links to docs/OpenAPI.
- Docker CI smoke checks for `/openapi.json` and `/api/version`.

### Fixed

- REST ingest returns `503` + `Retry-After` when the async buffer is full (parity with OTLP; no longer blocks on `send().await`).

## [0.1.7] - 2026-07-21

### Fixed

- macOS release build script syntax error (v0.1.6 macOS job failed).

## [0.1.6] - 2026-07-21

### Added

- macOS release artifacts (collector + proxy, arm64 + x86_64) via `macos-latest` CI job.
- `install-proxy.ps1` Windows installer for HTTPS proxy.
- Expanded Postgres CI smoke tests (query, top-tools, delete conversation).

### Fixed

- Release workflow SDK publish step no longer fails the run when registry secrets are missing.

## [0.1.5] - 2026-07-21

### Added

- `agent-meter-proxy` prebuilt artifacts in GitHub releases (Linux x86_64/arm64, Windows).
- `install-proxy.sh` one-liner for HTTPS proxy install.

## [0.1.4] - 2026-07-21

### Added

- REST ingest uses shared async buffer + per-IP rate limit (parity with OTLP).
- OTLP on main port (`:8081/v1/traces`) so SDKs work out of the box.
- `503` + `Retry-After` when ingest buffer is full (no silent drops).
- CI: version sync check, SDK→collector integration smoke.
- `docker-compose.secure.yml` with API key auth enabled.
- `CONTRIBUTING.md` contributor guide.

### Fixed

- SDK OTLP payloads use `execute_tool` span naming (collector-compatible).
- PyPI publish script fails on upload errors unless `ALLOW_EXISTING=1`.

## [0.1.3] - 2026-07-21

### Added

- Tag-triggered GitHub Actions release workflow (cross-build + smoke + upload).
- Maintainer release guide (`docs/RELEASE.md`) and `scripts/ci/release-tag.sh`.
- Windows installer SHA256 verification (mandatory), embedded API keys docs, keys integration test
- Embedded docs: API keys section + `AGENT_METER_API_KEY`.

## [0.1.2] - 2026-07-21

### Added

- `agent-meter keys create` and `agent-meter keys list` for API key management.

### Changed

- SDK dev-deps: TypeScript 7, `@types/node` 26.

## [0.1.1] - 2026-07-21

### Added

- Optional API key auth for ingest (`AGENT_METER_REQUIRE_API_KEY=1`).
- Postgres CI smoke test (migrate + insert + cost summary).
- `install.sh` verifies release tarball SHA256 when `SHA256SUMS` is available.
- SVG embed badges at `/badge/cost.svg` and `/badge/events.svg` (5-minute cache).
- Docker build + health smoke job in CI.
- Dependabot coverage for npm and pip SDK ecosystems.
- SQLite seeds default `personal` org for API key management.

### Security

- Admin delete/reset routes reject non-loopback clients (403).

### Changed

- README badges for CI, npm, and PyPI.
- Python CI runs `twine check` on built wheels.

## [0.1.0] - 2026-07-21

Initial public OSS release.

### Added

- SQLite-first collector with embedded dashboard and OTLP ingest.
- Proxy, MCP wrapper, Node/Python SDKs.
- Hardened Docker standalone profile (non-root, read-only rootfs, tmpfs).
- CI: rust-cache, Python wheel build, Node tarball install smoke.

### Changed

- Healthcheck uses `agent-meter check` instead of `wget` in the runtime image.
