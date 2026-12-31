# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Updated `hono`, `@hono/node-server`, `cheerio`, and the MCP SDK packages to clear the published advisories that have a compatible fix. Advisories in `domutils`, `css-what`, and `parse5` remain: they arrive through `cheerio`, whose latest release still requires the affected major versions. The `semver` update is tracked separately ([#70](https://github.com/cameronsjo/media-mcp/issues/70)).
- The Docker image now builds on `node:22-slim` instead of `node:20-slim`. Node 20 is end-of-life and gets no fix for the October and November 2026 Node.js security releases. CI runs on Node 22 only, and `engines.node` is now `>=22` (CAM-721).
- **Breaking:** the HTTP server now supports bearer-token authentication with `MCP_AUTH_TOKEN` on every route except `GET`/`HEAD /health` (exact path) and CORS preflight, compared in constant time. It refuses to start on a non-loopback host without a token unless `MCP_ALLOW_UNAUTHENTICATED=1` is set. The Docker image listens on `0.0.0.0` inside the container, so Docker deployments must set `MCP_AUTH_TOKEN` and configure clients to send it ([#47](https://github.com/cameronsjo/media-mcp/issues/47)).
- Removed the `/.well-known/oauth-protected-resource` metadata route, which described OAuth support the server does not have.
- Goodreads scraping no longer backtracks quadratically on hostile page text. The series-link parser collapses whitespace and skips text over 500 characters (a 50,000-space link took about 4 s), and the rating-count and page-count fallbacks now start a match only at the first digit of a run (a 50,000-digit run took about 9 s per pattern) ([#58](https://github.com/cameronsjo/media-mcp/issues/58)).

### Fixed

- Hardcover title searches now accept book IDs returned as decimal strings and send numeric IDs to the book details query (#78).
- Series names from `(Name, #N)` and `(Name, Book N)` no longer keep a trailing comma, and a parenthetical series name can no longer swallow an earlier parenthetical, so `Fourth Wing (Part 1 of 2) [Dramatized Adaptation] (The Empyrean, #1)` yields series `The Empyrean` (#48).
- Added an attributed exact-record-title corpus and regression matrix for series parsing (#48).
- Structured series metadata from a book source now takes precedence over title parsing from another source.
- Preserve non-retryable TMDB not-found errors for explicit movie/TV IDs and default unclassified exceptions to non-retryable.

- Standardized tool and batch application errors on the shared error-code schema, including source and retryability metadata; preserved source fallbacks and SDK protocol errors.

- Removed an unreachable series-extraction pattern and added a regression test pinning existing colon-subtitle behavior (for example, `Dune: Messiah (Book 2)`).
- Goodreads scraping now emits warning diagnostics when search or detail selectors produce no usable data.
- Fixed non-ASCII fuzzy similarity by preserving Unicode letters and combining marks, with NFC normalization for equivalent spellings.

### Added

- Series parsing now recognizes `Name - Series Name Series Book N` (also `Series, Book N`) and `Name: Part N of the Series Name Series`. Both require the literal word "Series" to close the series name, so subtitles, `Part 1 of 2` counts, and "the Series" are left alone. Each rule is pinned by a corpus of real Open Library and Goodreads titles (#48).

- Documented manual Semantic Versioning and changelog updates, with npm version-bump scripts that do not create commits or tags.

- Docker Compose for local and homelab deployment
- Makefile with dev/build/test/docker targets
- OCI labels on container image
- Cosign image signing and SLSA provenance attestation
- ARM64 container image support
- `.env.example` for onboarding
- CONTRIBUTING guide and LICENSE file
- Runtime validation for upstream media source responses

### Changed

- Removed the unused exported `cleanTitle` helper from `src/utils/fuzzy-match.ts`. Nothing called it, and its trailing-parenthetical regex backtracked quadratically on whitespace runs.
- Replaced the custom frontmatter YAML serializer with the maintained `yaml` library, including round-trip coverage for escaped, multiline, nested, and ambiguous values.
- Consolidated CI workflows (merged test.yml into ci.yml)
- HTTP `logging/setLevel` now announces `log_level_changed`, matching stdio; omitted `tools/call` arguments now reach `executeToolCall` as `undefined` instead of `{}`.
- Added periodic cleanup for expired cache entries
- Reserve rate-limit slots before dispatching outbound requests.
- Migrated MCP serving to the v2 stateless SDK while retaining stdio and legacy HTTP clients
- Stateless `GET` and `DELETE /mcp` now return HTTP 405; use `POST`.
- Validate HTTP Host/Origin against localhost and explicit LAN allowlists; reject foreign preflights and return JSON parse errors for malformed bodies.
- Breaking HTTP migration: LAN clients must configure `MCP_ALLOWED_HOSTS`; `/health` and `/api/widget` also apply Host/Origin guards. These guards are not authentication. Docker Compose now publishes on loopback by default.
- Return sanitized JSON errors for HTTP handler exceptions and body-parser failures.
- Retain body-parser 4xx statuses and log structured HTTP error messages/stacks server-side without exposing them in client responses.
- Updated grouped dependency security fixes and migrated telemetry initialization to OpenTelemetry 2 APIs
- Aligned the declared Node minimum with the production dependency requirement of 20.18.1

## [1.0.0] - 2024-12-01

### Added

- MCP server with stdio and HTTP transports
- `lookup_book` tool with Open Library, Google Books, and Goodreads sources
- `lookup_movie` and `lookup_tv` tools via TMDB
- `generate_frontmatter` tool for Obsidian YAML output
- `batch_lookup` tool for concurrent multi-item lookups
- SQLite response cache with configurable TTL
- OpenTelemetry tracing and metrics
- Homepage dashboard widget endpoint (`/api/widget`)
- Health check endpoint (`/health`)
- Graceful shutdown with SIGTERM/SIGINT handling
