# RFPHY Test Mode (nRF Connect for Desktop app)

> **This is a personal project and not an official tool of Nordic
> Semiconductor. It is provided as is, without warranty, and Nordic
> Semiconductor does not provide support for it.**

RFPHY Test Mode is an [nRF Connect for Desktop](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-Desktop)
app for Bluetooth Direct Test Mode (DTM) on Nordic nRF devices. It talks the DTM
2-wire UART protocol with a device that runs a DTM firmware, so that you can
test the radio of a product without a host stack.

This repository holds the releases of the app (the packages and the files of the
launcher source). Questions and bug reports: use
[Issues](../../issues).

## What it does

-   **Transmitter** and **Receiver** tests with a chart per channel: Tx power
    for the transmitter, packet error rate (PER) with a limit for the receiver.
-   A single channel, or a sweep over the Low / Mid / High channels with a time
    per channel. The **Channel Mode** tab shows the channels on the 2.4 GHz
    band, where the L / M / H marks can be dragged to another channel, and
    switches between link layer and physical channel numbers.
-   1M, 2M and Coded (S8, S2) PHYs, bit patterns (PRBS9, 11110000, 10101010,
    constant carrier), packet length, Tx power (including Bluetooth 5.2 and the
    vendor fallback), continuous Tx and a run time or no timeout.
-   **Direction finding**: CTE (AoA/AoD), CTE length, slots and antenna pattern.
-   **Companion device**: a second device with DTM firmware that the tool drives.
    It receives while the device under test (DUT) transmits, and transmits while
    the DUT receives, so that you get the PER without an RF tester.
-   **Test Environment**: draws how to wire the test (DK to DK or DK to RF
    tester, conducted or radiated) and gives an attenuator suggestion and
    step-by-step setup notes.
-   **Sequence Chart**: the DTM commands and events that were exchanged.

## Requirements

-   nRF Connect for Desktop 5.2.0 or later.
-   A Nordic development kit (or device) with a DTM firmware, connected with
    USB. The tool is meant to be used with Nordic Semiconductor devices only.

## Install

Requires nRF Connect for Desktop 5.2.0 or newer and an internet connection. The
launcher installs and updates the app from this repository.

1. Open nRF Connect for Desktop, then **Settings** > **App sources** >
   **Add source**.
2. Enter this URL and click **Add**:

    ```
    https://raw.githubusercontent.com/olleheugene/pc-nrfconnect-rfphy-test-mode-release/main/source.json
    ```

3. The source is listed as `eugene-rfphy-test-mode`. Find **RFPHY Test Mode** in
   the app list and click **Install**, then **Open**.

The launcher updates the app: an **Update** button appears when there is a new
version, and **Install other version** and **Uninstall** are in the menu next to
**Open**.

Without a launcher source you can install a package by hand: download
`pc-nrfconnect-rfphy-test-mode-<version>.tgz` from
[Releases](../../releases) and drag and drop it into nRF Connect for Desktop.

## How to use

1. Flash the DTM firmware to the device and connect it with USB.
2. Select the device with the device selector (top left). Its serial port is
   chosen for you; change it under **Serial port** when the device has several.
   The baud rate must be the one of the firmware.
3. Choose **Transmitter** or **Receiver**, then set the **Radio** settings in
   the side panel: channel (single, or Low/Mid/High), PHY, bit pattern, packet
   length, Tx power and the timeout (the test stops by itself after it; in the
   Low/Mid/High sweep it is the time per channel before the next channel).
4. Press **Start**. The **Status** shows *Running*, then *Passed* or *Failed*
   (the PER of a receiver test is compared with the PER limit). **Stop** or
   **Cancel** ends a test.
5. For a receiver test, switch on the **Companion device** and select its
   serial port: the tool then makes the companion transmit to the DUT and shows
   the PER. For a transmitter test the companion receives and reports the PER
   of the DUT.
6. Open **Test Environment** for the wiring of your setup, and **Sequence
   Chart** to look at the messages that were exchanged.

## Notes

-   The target is the first serial port of the selected device.
-   Settings are not kept between sessions.

## License

The app is provided under the Nordic Semiconductor 4-clause license, see
[LICENSE](LICENSE). It must only be used with a Nordic Semiconductor integrated
circuit. The app is provided in binary form; it must not be reverse engineered,
decompiled, modified or disassembled.
