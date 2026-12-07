# Changelog

All notable changes to the CT-Editor (visual editor for `Cargo.toml` files). The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow
[Semantic Versioning](https://semver.org/). Downloads: [GitHub releases](https://github.com/Freya-TDE/CT-E/releases),
the DS-Launcher, Homebrew (`freya-tde/tap/ct-editor`) and the AUR (`ct-editor-bin`).

*Alle wichtigen Änderungen am CT-Editor, neueste Version oben. Die Einträge sind englisch wie die
Commit-Messages.*

## [Unreleased]

## [0.4.6] – 2026-12-08

### Changed
- RUF/RNCL 0.4.3 (window height on Windows after File > Quit, window fixes on Windows and macOS).
- Skill in English.
- Release workflow: the Rust cache is warmed on `main` and restored by the release runs.

## [0.4.5] – 2026-11-25

### Changed
- Translations on `ruf::i18n` (RUF 0.4); texts unchanged.

## [0.4.4] – 2026-11-20

### Fixed
- Windows: the platform drop-down no longer types backwards (the cursor jumped to the start).

## [0.4.3] – 2026-11-18

### Fixed
- Windows: no console window flashing up for `cargo metadata`.

## [0.4.2] – 2026-11-17

### Added
- AUR package `ct-editor-bin`.

### Fixed
- RUF 0.3.1: the window class matches the `.desktop` file (task bar icon on Linux).

## [0.4.1] – 2026-11-16

### Changed
- Linux archive with a `bin/` and `share/` layout (as under `/usr`).
- Releases update the Homebrew formula and notify the DS-Catalog.

## [0.4.0] – 2026-11-16

### Added
- Appearance: `--theme` and the menu "Appearance" (System, Light, Dark).

### Changed
- RUF and RNCL come from crates.io (0.2.1: combo box arrow).
- File dialogs start in the project folder.
- Moved to the Freya-TDE organization; skills in `.agents/skills`; README in German and English.

## [0.3.1] – 2026-11-10

### Added
- File menu: Save and Save as; new files ask where to save.
- First-start notes for macOS and Windows.

## [0.3.0] – 2026-11-09

First release as its own repository.

- Runs standalone (File menu: Open, Language, Quit) or embedded in Freya TDE (`--embedded`).
- Program icons for Windows (`.ico` in the `.exe`) and macOS (`.icns`); runs natively on Wayland.
- Release packages for Linux, Windows and macOS.

[Unreleased]: https://github.com/Freya-TDE/CT-E/compare/v0.4.6...HEAD
[0.4.6]: https://github.com/Freya-TDE/CT-E/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/Freya-TDE/CT-E/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/Freya-TDE/CT-E/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/Freya-TDE/CT-E/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/Freya-TDE/CT-E/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/Freya-TDE/CT-E/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/Freya-TDE/CT-E/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/Freya-TDE/CT-E/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Freya-TDE/CT-E/releases/tag/v0.3.0
