# Changelog

This project does only document the changes that are relevant for the user.

## Unreleased

### Changed

-   The description of the app (launcher app list) no longer repeats the notice
    that this is an unofficial tool. The notice stays in the README, the About
    and Support tabs and the side panel.

## 1.3.1 - 2026-12-21

### Added

-   Releases are published in the repository
    `olleheugene/pc-nrfconnect-rfphy-test-mode-release`, and the README
    describes what the app does and how to use it.
-   The notice that this is an unofficial tool is also in the About tab
    (Documentation, with a link to GitHub). The description of the app now
    says "Unofficial, not made or supported by Nordic Semiconductor".
-   A notice that this is a personal project and not an official tool of
    Nordic Semiconductor, provided as is without warranty or support. It is
    at the top of the README, in the Support tab, as a line at the bottom of
    the side panel and in the description of the app.
-   The `LICENSE` file (Nordic license) and its identifier in all source files.

## 1.3.0 - 2026-12-21

### Added

-   Install from the launcher: add the source
    `https://raw.githubusercontent.com/olleheugene/pc-nrfconnect-rfphy-test-mode-release/main/source.json`
    (Settings > App sources > Add source) and install RFPHY Test Mode from the
    app list. The launcher then updates it, and **Uninstall** is in the menu
    next to **Open**.

### Removed

-   The update dialog at start-up (update from GitHub). The launcher updates
    the app.

## 1.2.0 - 2026-12-20

### Removed

-   The average RSSI measurement (modified firmware) and the target level
    setting. The Test Environment tab plans an Rx test for about -60 dBm at
    the receiver.

### Added

-   Updates from GitHub: at start-up the tool looks for a newer release. A
    dialog shows its release notes and asks whether to update; download and
    installation share one progress bar. A version can be skipped. Restart
    nRF Connect for Desktop after an update.
-   Test Environment tab that draws how to wire the test: DK to DK or DK to
    RF tester, conducted or radiated, with the tester or this tool sending
    the DTM commands, an attenuator suggestion and step-by-step setup notes.
-   Companion device (second device with DTM firmware) in the side panel. The
    tool drives it: it receives while the DUT transmits (PER per channel)
    and transmits while the DUT receives.
-   More precise PER: two decimals, the expected packet count is based on the
    measured listening window instead of the nominal run time, and a warning
    when the 15-bit packet counter of the receiver is full. The PER limit can
    be a decimal.

## 1.0.0 - Initial release

### Added

-   First release as an nRF Connect for Desktop app (Electron / TypeScript),
    replacing the standalone PyQt application.
-   Transmitter / receiver test, single and multi (Low/Mid/High) channel,
    PHY, bit pattern, payload length, Tx power, run time, continuous Tx.
-   PER measurement.
-   Direction finding (CTE) configuration.
-   Supported feature list of the target.
-   Sequence chart of the DTM commands and events, with hex view.
