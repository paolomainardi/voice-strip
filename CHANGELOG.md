# Changelog

All notable changes to Voice Strip are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.8] - 2026-12-28

### Added

- Release files carry a proof of where they were built, which `gh attestation verify` checks.

### Changed

- The interface uses egui 0.38, and the macOS menu bar icon uses tray-icon 0.29.
- Noise removal and voice detection use tract 0.23.12.

## [0.7.7] - 2026-12-01

### Changed

- Noise removal and voice detection use tract 0.23.11.

## [0.7.6] - 2026-11-09

### Added

- Standard-view About popup with the app version, update status, microphone, output, latency and release and issue links.

## [0.7.5] - 2026-11-08

### Added

- Remember the selected microphone across launches, follow the default while it is disconnected, and keep command-line input overrides temporary.

### Changed

- On Default microphone, the calibration of the microphone actually captured is loaded.

### Fixed

- Keep capturing a real microphone when Voice Strip is the system default input, and show the microphone actually in use.

## [0.7.4] - 2026-11-06

### Fixed

- Faceplate labels no longer render as garbled glyphs after the window is closed and opened again.

## [0.7.3] - 2026-10-23

### Added

- `voice-strip --version`, `-V` and `version` print the installed version; `--help` and `-h` print usage and exit successfully.

## [0.7.2] - 2026-10-20

### Added

- Linux release archives include `share/` with the desktop launcher, icons and licences for packagers.

## [0.7.1] - 2026-10-20

### Added

- Linux `voice-strip app install`, `status` and `uninstall` commands install the desktop launcher and icons from any binary, including Homebrew and release archives.

### Removed

- `scripts/desktop.sh` and the copied desktop assets in Linux release archives, replaced by assets embedded in the binary.

## [0.7.0] - 2026-10-20

### Added

- macOS `Voice Strip.app` bundle with the Voice Strip name, icon and microphone usage description, built by `just macos-app` and shipped in the release archive.
- macOS `voice-strip app install`, `status` and `uninstall` commands, and a `just macos-app-install` recipe, to put the app in `~/Applications` so Spotlight and Launchpad open it.

### Changed

- The macOS release archive ships `Voice Strip.app` instead of a bare `voice-strip` binary, and `just start` runs the app from its bundle.

### Fixed

- macOS clone builds keep their app bundle out of Spotlight, leaving the installed copy as the search result.

## [0.6.0] - 2026-10-20

### Added

- Faceplate app icon for the window and macOS Dock, with matching tray and menu bar glyphs for processing, standby, bypass and mute.
- Linux `just install` and `just uninstall` recipes for the app, desktop launcher and icons, with a standalone launcher installer included in release archives.

## [0.5.2] - 2026-10-20

### Fixed

- On macOS, switching views draws the new view at the new window size right away, instead of clipped or stretched until the mouse moves.

## [0.5.1] - 2026-10-19

### Fixed

- On macOS, the menu bar item's menu opens while the window is hidden or the app started with `--background`.
- `just upgrade` now points to an earlier release tag, not `main`, when the clone has commits the latest release lacks.

## [0.5.0] - 2026-10-19

### Added

- Releases include a macOS arm64 build of the app and its driver.
- `voice-strip driver status|install|uninstall` manages the macOS driver from the app's own command; `install --if-needed` replaces it only when its code changed.
- The app tells you when the macOS driver is missing or a release ships a new one.

### Removed

- `scripts/macos-driver-install.sh`, replaced by `voice-strip driver install`; `just macos-driver-install --uninstall` is now `voice-strip driver uninstall`.

## [0.4.0] - 2026-10-19

### Added

- `just upgrade` moves a clone to the latest release, rebuilds, reinstalls the macOS driver only when it changed, and restarts the app.
- The app shows when a newer release exists, in both views and the tray or menu bar, checking GitHub once a day.
- `voice-strip ctl updates on|off` turns the update check on or off, and `ctl status` reports it.
- Standby: 5 s after the last application stops using the Voice Strip microphone, the physical microphone is released and nothing is processed; it comes back when an application opens Voice Strip, the monitor is on or you calibrate. The ON button reads STANDBY and `ctl status` reports `capture`.

### Changed

- The window draws its faceplate once and no longer redraws continuously, using far less CPU; in standby it redraws 4 times a second.

### Fixed

- A notice in the standard view footer no longer runs over CALIBRATE.
- Bypass no longer runs the processing chain: with processing off the app uses almost no CPU.
- Installing the macOS driver stops Voice Strip first and waits for Core Audio to settle, so a reinstall no longer leaves coreaudiod busy.
- After a restart, remote control could stay unreachable while the old instance was still exiting; the app now takes the control socket over once it is free, and `just stop` waits for the app to exit.

## [0.3.1] - 2026-10-19

### Added

- Cmd+W on macOS and Ctrl+W on Linux hide the window while the app keeps running.
- `voice-strip ctl hide` hides the window.
- `voice-strip ctl status` reports the noise removal and voice detection run times and the frames noise removal missed.

### Changed

- The Show window item in the tray and menu bar, and a click on the Linux tray icon, toggle the window; the item reads Hide window while it is shown.

### Fixed

- Noise removal switched itself off on macOS after 15 to 30 s: it now tells macOS its deadline, so the cores keep up.
- Calibration no longer reports a quiet room as too noisy: rumble, DC offset and single clicks during the silence no longer count as noise.

## [0.3.0] - 2026-10-18

### Added

- Voice detection with the Silero VAD model, built into the app and always on.
- The pause expander learns the room noise while you are silent, so pauses get quieter without calibration.
- A VOICE lamp in the input meter that lights while you speak.
- The advanced view shows the AI models at work: speech probability, room noise and run time.
- Calibrations are saved per microphone and load back when that microphone is selected.
- An amber lamp on CALIBRATE, and a "not calibrated" voice profile, until the microphone is calibrated.
- `voice-strip ctl status` reports the voice detector, speech probability, room noise and calibration.
- A "First run: calibrate" section and an "AI models" chapter in the README.

### Changed

- The leveler measures loudness only while you speak.
- The headphone switch in the standard view is labelled MONITOR.

### Fixed

- Without noise removal, pauses were left noisier relative to the speech than at the input.

## [0.2.1] - 2026-10-18

### Added

- A weekly CI check that fails when tract or upstream DeepFilterNet has a release to review.

### Changed

- Noise removal runs on tract 0.23.9 instead of 0.19, with 10 to 19% faster inference and the same output.

### Fixed

- The inference timing test loads the downloaded model.

## [0.2.0] - 2026-10-17

### Added

- Character gauges under the presets showing how much the selected preset compresses, brightens and keeps warmth, following the Intensity knob.
- Preset tooltips that say what each preset is for and what it does.
- `just record-voice` and `just test-voice` to hear every preset on your own voice, calibrated and not, on a local listening page.
- `just test-e2e`: every preset and noise removal level on noisy speech through a private PipeWire server, checking loudness, true peak, delay, dropouts, noise in pauses and each preset's character.
- `docs/presets.md`, comparing the presets with Apple Podcasts, AES TD1008, EBU R 128, Spotify and ACX.

### Changed

- Broadcast, Podcast and Narration sound clearly different: Broadcast compresses firmly with more presence, air and saturation; Podcast stays natural with moderate compression; Narration is light and nearly flat.
- Stream compresses harder and brighter than Broadcast.
- Narration limits peaks at -3 dBTP, as ACX asks for audiobooks.
- Broadcast and Podcast start with light noise removal.
- The Intensity knob has a mark every 10, so every round value points at one.
- The README links DeepFilterNet3 to its repository and paper, and has a table of contents and an install chapter per system.

### Fixed

- The leveler no longer overshoots the loudness target by about 2 LU when the room is noisy.
- Without the noise removal model, the app starts with noise removal off instead of showing a level it cannot apply.

## [0.1.0] - 2026-10-17

### Added

- Nine-stage voice chain: input filter, neural noise removal, de-plosive, de-esser, static and dynamic EQ, compressor, saturation, leveler and true-peak limiter.
- Broadcast, Podcast, Call, Stream and Narration presets with an Intensity knob and four noise removal levels.
- 15 s calibration to the microphone and room.
- Virtual microphone through PipeWire on Linux and a Core Audio driver on macOS.
- Low-latency headphone monitor.
- Standard and advanced views rendered on the GPU.
- Tray icon on Linux and menu bar item on macOS.
- `voice-strip ctl` remote control and an Omarchy bar widget.
- Noise removal model download that asks for consent first and checks the SHA-256.
- Linux x86_64 release binary.

[Unreleased]: https://github.com/paolomainardi/voice-strip/compare/v0.7.8...HEAD
[0.7.8]: https://github.com/paolomainardi/voice-strip/compare/v0.7.7...v0.7.8
[0.7.7]: https://github.com/paolomainardi/voice-strip/compare/v0.7.6...v0.7.7
[0.7.6]: https://github.com/paolomainardi/voice-strip/compare/v0.7.5...v0.7.6
[0.7.5]: https://github.com/paolomainardi/voice-strip/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/paolomainardi/voice-strip/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/paolomainardi/voice-strip/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/paolomainardi/voice-strip/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/paolomainardi/voice-strip/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/paolomainardi/voice-strip/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/paolomainardi/voice-strip/compare/v0.5.2...v0.6.0
[0.5.2]: https://github.com/paolomainardi/voice-strip/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/paolomainardi/voice-strip/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/paolomainardi/voice-strip/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/paolomainardi/voice-strip/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/paolomainardi/voice-strip/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/paolomainardi/voice-strip/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/paolomainardi/voice-strip/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/paolomainardi/voice-strip/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/paolomainardi/voice-strip/releases/tag/v0.1.0
