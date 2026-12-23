# Changelog

All notable changes to sound are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Dependabot runs on Mondays at 06:00 (Europe/Prague).
- The release workflow tests the Arch Linux package in an image pinned to a digest.

## [0.0.1] - 2026-11-26

First release.

### Added

- `sound`: terminal UI for switching the default audio output on PipeWire and PulseAudio
  (speakers, HDMI, Bluetooth, USB) with one key; playing streams move to the new output
  and the new output is unmuted.
- Scriptable commands `sound next` and `sound set …` that work without the UI.
- Packages: `.deb` and Arch Linux, built by the release workflow.

### Fixed

- The `pulseaudio-utils` dependency no longer requires a specific version.

[Unreleased]: https://github.com/Icenux/sound/compare/0.0.1...HEAD
[0.0.1]: https://github.com/Icenux/sound/releases/tag/0.0.1
