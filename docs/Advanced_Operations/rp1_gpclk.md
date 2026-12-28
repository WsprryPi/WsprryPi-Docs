# Raspberry Pi 5 RP1 GPCLK

## Installation and ownership

**Stop if an earlier installation manages RP1 or ownership is uncertain.** Preserve the driver, client, and records. See [Install or update](../Install/index.md#move-an-existing-installation-to-the-new-apt-packages) before any package work.

Pi 5 and CM5 GPIO output needs an independently installed RP1 driver. A node upgrade does not install it. Si5351 output does not require RP1 GPCLK. The driver is optional and will not conflict with Si5351 operation when installed and idle. Use the [driver release instructions](https://github.com/WsprryPi/RP1-GPCLK-DKMS/releases/tag/v3.0.0) and verify the signed candidate and matching kernel headers. Bookworm armhf remains inactive. Trixie armhf requires a compatible 64-bit kernel. Keep output disconnected during verification. Check both DKMS modules, schedule a maintenance reboot, then confirm both loaded modules and neutral startup before reviewing the desired route. Keep transmission off if any check fails.

After moving a card or cloning a station, review the board and transmitter in Setup. A changed board requires explicit confirmation before transmission can resume. A saved GPIO selection alone cannot authorize output.

RP1 plans use nominal **200 MHz pll_sys**, with intrinsic `-46.245 ppm` plus separately selected additional correction. That default is not a board-specific calibration or a new qualification result. See [calibration accounting](timing_calibration.md). Runtime readiness, exclusive ownership, and the application's bounded operation confirmation remain necessary. Saving a route or starting the application does not authorize transmission.

## Route identities

GPIO4 (header pin 7) and GPIO20 (header pin 38) are separate routes. A saved choice alone does not confirm active output.

## Understand the status

Confirm the intended node, backend, and active route. If readiness is uncertain, leave output disabled and check driver status and the boot log.

## Change or remove a route

Keep transmission disabled while reviewing **Setup → Transmitter**. Verify the resulting route before enabling output. Do not use commands for a retired managed provider.

## Diagnostic evidence

<span id="qualification-cache-and-installed-commands"></span>
### Installed evidence and status

Record the board, kernel, driver version, module build results, boot log, and observed route. Software readiness cannot establish RF performance.
