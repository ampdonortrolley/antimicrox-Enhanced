# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 3.5.x | ✅ |
| 3.4.x (upstream) | upstream tracker |

## Reporting

Private advisory. Include version, pad model and connection type, Windows build, and whether virtual output or hide-physical-device was on.

In scope: virtual device driver handling, profile file parsing, macro injection, updater trust.

## Targets

Ack 72 h · assessment 7 days · high-severity fix 14 days.

## Build provenance

* Tag linked in release notes; `cmake` build on a clean VM (Windows 11 23H2, MSVC 2022, Qt 6.7 pinned).
* Third-party components: SDL3, ViGEmBus — versions fixed in `vcpkg.json` and listed in the release notes.
* `SHA256SUMS.txt` per release; SHA-256 sums in each release note.
