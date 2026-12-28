# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Demo video link in the README.

## [1.0.1] - 2026-02-03

### Added

- `.deb` and `.rpm` packages for Linux (`amd64` and `arm64`), with install instructions in the README.

### Fixed

- Power readings on MacBooks that are plugged in. `powermon` now reads the power telemetry in `ioreg` first, and falls back to battery voltage and current.

## [1.0.0] - 2025-12-28

First release.

### Added

- Terminal UI that shows current power use in watts, a sparkline graph, the trend, and min, max, and average values.
- Battery percentage, charging status, and power source.
- Support for macOS, Linux, and Windows.
- Power readings on desktop Macs through `powermetrics`, which needs `sudo`.
- `-interval`, `-history`, and `-version` options.
- Keyboard shortcuts to quit (`q`, `Ctrl+C`) and to clear the history (`c`).
- Prebuilt binaries for macOS and Linux (`amd64` and `arm64`) and Windows (`amd64`).
- Homebrew install through `rdegges/tap/powermon`.

[Unreleased]: https://github.com/rdegges/powermon/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/rdegges/powermon/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/rdegges/powermon/releases/tag/v1.0.0
