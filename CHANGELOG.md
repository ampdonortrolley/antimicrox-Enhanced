# Changelog

All notable changes to **AntiMicroX — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 3.5.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [3.5.1] — 2026-12-05

### Added
- Macro test pass: `Run test` reports drift and dropped events before binding.
- Battery-saver preset (250 Hz when unplugged).

### Fixed
- Gyro recalibration ran before the pad reported its first frame, leaving drift on cold boot.
- Auto-apply could fire twice on rapid alt-tab between two bound games.
- Adaptive trigger state stuck after a profile switch in one title.

### Changed
- Installer signed; first-run driver prompt explains what is installed per component.

## [Unreleased]

### Added

### Changed

### Fixed

## [3.5.0] — 2026-11-19

### Added
- Per-game auto-apply on window focus with revert on unfocus.
- Gyro → mouse / gyro → right stick, DPI-equivalent scaling, drift recalibration.
- Macro recorder: on-pad recording, step editor, conflict check, loops, cooldown.
- 1 000 Hz raw HID path and latency monitor (p50 / p95, 60 s window).
- Per-axis deadzone and response-curve presets.
- Steam Input profile import; clean hand-off with Steam Input disabled per title.
- `--apply-profile-for-exe`, `--import-steam`, `--export`, `--bench-latency`.
- Portable build with local profile folder.

### Changed
- Profile storage moved to `%APPDATA%\antimicrox-enhanced` (upstream import on first run).
- Default polling 250 Hz; raw path raises it to 1 000 Hz when wired.

### Removed
- Legacy 32-bit build.

## Upstream baseline (inherited)

* 3.4.1 — 2025-11-02 — SDL3 migration, Switch 2 pad ids.
* 3.4.0 — 2025-06-14 — Qt 6.6 build.
