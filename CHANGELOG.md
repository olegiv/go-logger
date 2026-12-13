# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Raised the minimum Go version from 1.27.1 to 1.27.5
- Updated `github.com/mattn/go-colorable` from v0.1.15 to v0.1.16
- Updated `golang.org/x/sys` from v0.48.0 to v0.51.0

## [0.3.0] - 2026-10-03

### Added

- Go CI for builds, module verification, vet, race tests, golangci-lint, and govulncheck
- golangci-lint configuration matching ocms-go
- CodeQL analysis of GitHub Actions and weekly Dependabot updates for Actions
- AGENTS.md with project guidance and validation commands

### Changed

- Raised the minimum Go version from 1.25.6 to 1.27.1
- Updated github.com/rs/zerolog from v1.35.0 to v1.35.1
- Updated github.com/mattn/go-colorable from v0.1.14 to v0.1.15
- Updated github.com/mattn/go-isatty from v0.0.20 to v0.0.24
- Updated golang.org/x/sys from v0.42.0 to v0.48.0 and removed obsolete checksums
- Updated and pinned workflow Actions; dependency monitoring reads Go's version from go.mod

### Fixed

- Updated contributor prerequisites, dependency versions, and CI documentation
- Corrected the documented rotation behavior: rotated logs are not compressed
- Simplified WithFields and strengthened tests for emitted fields and context isolation

## [0.2.2] - 2026-03-29

### Changed

- Updated github.com/rs/zerolog from v1.34.0 to v1.35.0
- Updated golang.org/x/sys from v0.40.0 to v0.42.0
- Updated claude-code-support-tools submodule

### Fixed

- Corrected outdated CLAUDE.md documentation (Close(), global
  level setting, caller info, dependency versions, line references,
  missing DirMode/DisableCaller defaults)
- Updated SECURITY.md with current versions, dates, and supported
  versions table

## [0.2.1] - 2026-01-26

### Changed

- Updated Go version from 1.25.5 to 1.25.6
- Updated golang.org/x/sys from v0.39.0 to v0.40.0
- Updated copyright year range to 2025-2026
- Migrated Claude Code shared tools to git submodule

## [0.2.0] - 2025-12-12

### Security

- Fixed path traversal vulnerability in LogDir configuration (SEC-001)
- Fixed insecure default directory permissions, changed from 0755 to 0750 (SEC-002)
- Fixed global state pollution via SetGlobalLevel (SEC-003)
- Fixed silent fallback to stderr with structured error logging (SEC-004)
- Added Dependabot for automated dependency monitoring (SEC-005)
- Added optional caller info control via `DisableCaller` config (SEC-006)
- Implemented proper Close() method with file writer cleanup (SEC-007)
- Updated Go toolchain from 1.25.4 to 1.25.5 (SEC-008)

### Added

- `DirMode` config field for custom directory permissions (default: 0750)
- `DisableCaller` config field to disable file path disclosure
- Dependabot configuration for weekly dependency checks
- Dependency monitoring workflow with govulncheck
- 15+ new security-focused tests

### Changed

- Per-logger level configuration instead of global state
- Close() method now properly flushes and closes log files

## [0.1.0] - 2025-11-16

### Added

- Configurable log filename via `Filename` field in `Config` struct
- Default filename remains "go.log" for backward compatibility
- New tests: `TestFilenameDefault` and `TestCustomFilename`
- pkg.go.dev reference badge to README

### Changed

- Updated documentation to reflect configurable filename option

## [0.0.0] - 2025-11-15

### Added

- Initial release of go-logger
- Core `Logger` struct wrapping zerolog with enhanced functionality
- `Config` struct for flexible logger configuration
- `New()` factory function with multi-writer support (file + console)
- Automatic log rotation using lumberjack
  - Configurable max file size (default: 10MB)
  - Configurable max backups (default: 5)
  - Automatic cleanup of logs older than 30 days
- Structured logging with zerolog integration
- Context methods for immutable logger instances:
  - `WithField()` - Add single field to log context
  - `WithFields()` - Add multiple fields to log context
  - `WithError()` - Add error to log context
- Support for standard log levels: debug, info, warn, error, fatal, panic
- Case-insensitive log level parsing
- Graceful fallback to stderr if log directory creation fails
- Console output support with human-readable timestamps
- Automatic caller information in all logs
- Comprehensive test suite with >80% coverage
- MIT License
- Complete documentation and README
- GitHub Actions workflows for CodeQL and Dependency Review

[Unreleased]: https://github.com/olegiv/go-logger/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/olegiv/go-logger/releases/tag/v0.3.0
[0.2.2]: https://github.com/olegiv/go-logger/releases/tag/v0.2.2
[0.2.1]: https://github.com/olegiv/go-logger/releases/tag/v0.2.1
[0.2.0]: https://github.com/olegiv/go-logger/releases/tag/v0.2.0
[0.1.0]: https://github.com/olegiv/go-logger/releases/tag/v0.1.0
[0.0.0]: https://github.com/olegiv/go-logger/releases/tag/v0.0.0
