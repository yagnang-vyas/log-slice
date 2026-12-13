# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Tag-triggered GitHub Actions **Publish** workflow that re-runs lint, type checks and tests, builds
  the sdist and wheel, and uploads them to PyPI with Trusted Publishing (OIDC).
- `Changelog` project URL in the package metadata.

## [0.1.0] - Unreleased

### Added

- JSON Lines and nginx/Apache access log parsers, with automatic format detection (override with
  `--format`).
- Plain and gzip input; gzip is detected from file contents, and truncated files load what was
  readable with a warning.
- Schema inference: nested JSON flattened to dot-notation columns, arrays kept as JSON text, and
  types widened from integer to double to text as needed.
- Timestamp detection (ISO 8601, nginx time, epoch seconds to nanoseconds) normalized to a UTC `ts`
  column.
- Streaming ingestion into DuckDB in bounded-size batches, in memory or persistent
  (`--database`), with an ingest report.
- Malformed lines kept as rows with the original text in `_raw`; `--drop-malformed` skips them.
- Interactive SQL shell with multi-line statements, history, and schema and stats commands.
- Shortcuts such as `top errors` and `rate by 1m` that translate to SQL against the detected schema
  and print the SQL they ran.
- Streamed exports to CSV, JSON and JSON Lines.
- SQL access to files on disk is disabled after ingest.
- Dockerfile and GitHub Actions CI (lint, type check, tests on Linux, macOS and Windows with Python
  3.11 to 3.13, package build, Docker build).
