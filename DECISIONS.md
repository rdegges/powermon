# Decisions

- **December 27, 2025 -- License it under MIT.** The license was the first commit in the repository.
- **December 27, 2025 -- Build it in Go as a CLI for macOS, Linux, and Windows.** Builds set `CGO_ENABLED=0`, so one codebase cross-compiles to a single binary per platform.
- **December 27, 2025 -- Put each platform behind one `Monitor` interface.** Build tags pick the macOS, Linux, or Windows code. The UI only knows the interface, so tests can use a mock monitor.
- **December 27, 2025 -- Read power from what the operating system already provides.** macOS uses `pmset`, `ioreg`, and `powermetrics`. Linux uses sysfs. Windows uses PowerShell and WMI.
- **December 27, 2025 -- Ask for `sudo` only on desktop Macs.** They have no battery to read, and `powermetrics` needs root. Without `sudo`, the app still runs, shows 0 W, and prints a tip.
- **December 27, 2025 -- Build the UI with Bubble Tea, Lip Gloss, and Bubbles.** They provide the terminal UI framework, the styles, and the components.
- **December 27, 2025 -- Ship releases with GoReleaser.** One config builds the archives and checksums. It covers `amd64` and `arm64`, except Windows, which is `amd64` only.
- **December 27, 2025 -- Lower the `go.mod` version from 1.25.4 to 1.24.0, and run CI on Go 1.22.** The change was made for CI compatibility.
- **December 27, 2025 -- Publish to Homebrew as a cask in my own tap, not a formula.** GoReleaser updates the cask on each release. The binary is unsigned, so the cask removes the macOS quarantine attribute after install.
- **December 28, 2025 -- Ship `.deb` and `.rpm` packages.** GoReleaser builds them from the same config as the other release files.
- **December 28, 2025 -- Check the GoReleaser config in CI.** Every pull request validates the config and runs a snapshot build. A release cannot start until that job passes.
- **February 2, 2026 -- Prefer power telemetry over battery current on MacBooks.** This fixed the readings when a MacBook is plugged in. The battery voltage and current calculation stays as a fallback.
