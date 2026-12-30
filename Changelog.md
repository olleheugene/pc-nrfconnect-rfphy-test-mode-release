# Changelog

This project does only document the changes that are relevant for the user.

## 1.3.2 - 2026-12-30

### Added

-   Channel Mode tab: in the Low/Mid/High sweep the **L**, **M** and **H**
    marks of the channel list can be dragged with the mouse to another
    channel. The channel fields of the side panel follow.

### Changed

-   Channel Mode tab: the **Apply to** selector is removed. The channels are set
    in the side panel only, the channel list shows them.
-   In the Low/Mid/High sweep the timeout is now labelled **Time per channel**
    (at least 100 ms) and shows the total time, so it is clear how long each
    channel is tested before the next one. It is in the side panel, also on the
    Channel Mode tab.

## 1.3.1 - 2026-12-21

### Added

-   Releases are published in the repository
    `olleheugene/pc-nrfconnect-rfphy-test-mode-release`, and the README
    describes what the app does and how to use it.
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
