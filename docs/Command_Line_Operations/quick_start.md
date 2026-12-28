# Command-Line Quick Start

Run WSPR directly over SSH or at the Pi console. A core-only installation supports direct operation without a browser or separate controller. Each command supplies its own station and output settings. It does not create a saved schedule.

## Install on a new Pi

Check [What you need](../requirements.md), including model compatibility, band support, and RF preparation. Leave the transmitter disconnected during installation. On Raspberry Pi OS Bookworm or Trixie, follow [Core only](../Install/index.md#core-only), then return here. The installer enrolls the Pi in the testing channel and installs Chrony and the managed backend without the local web interface.

Already installed? Skip installation on a full or core-only station. For an older installation, review [conversion and update precautions](../Install/index.md#move-an-existing-installation-to-the-new-apt-packages) before changing packages.

## Check the installation

On an existing station, check the saved startup policy before restarting. A reboot can resume a schedule. Keep the RF path safe throughout startup.

After installation, shut down the Pi before wiring. Connect the selected output through the [prepared RF path](../requirements.md#prepare-the-station-and-rf-path) to a suitable dummy load for the first test. Start the Pi with the load connected.

- **Pi 5 or Compute Module 5 GPIO** — After restarting with the driver installed, [check the driver from the terminal](../Advanced_Operations/rp1_gpclk.md#check-the-driver-from-a-terminal).
- **Header-connected Si5351** — Use `sudo raspi-config` to enable I2C and check that the selected bus exists. For bus 1, run `ls /dev/i2c-1`.

Run these checks after any restart.

```bash
wsprrypi --version
wsprrypi --help
wsprrypi --list-backends
chronyc tracking
chronyc sources -v
```

Check that the installed version offers the options below. The backend list shows compiled support only. Stop if the required backend or option is missing. Confirm normal leap status and a selected time source marked `*` with recent observations. If the clock is unsynchronized, {ref}`verify Chrony <configure-and-verify-chrony>` before continuing.

## Stop the managed transmitter

Check the service and let any active transmission finish. Record whether the service was running and enabled at boot.

```bash
systemctl --no-pager status wsprrypi
systemctl is-enabled wsprrypi
sudo systemctl stop wsprrypi
systemctl is-active wsprrypi
```

Expect `inactive` from the last command. It returns a nonzero status for an inactive unit. Resolve any stop error before continuing. Keep the service stopped during direct operation and run only one transmitter process. Recheck after a reboot or package update.

## Run one WSPR transmission

Choose **one** example below. Each command requests real output.Confirm that the filter and load match the selected output before running it.

Replace `N9NNN` with the station callsign, `EM10` with its four-character Maidenhead locator, and `13` with the reported power in dBm. WsprryPi rounds the report to a standard WSPR step. The report neither sets nor measures RF power. For a single frame, use a callsign that fits a standard Type 1 message. [Other identity formats](wspr_options.md) can require paired frames.

Use `20m` only with authorization and an output and filter suitable for that band. Check [band qualification](../Advanced_Operations/output.md#band-qualification) before changing bands. The examples use `--no-web` to disable browser listeners for this run.

### Pi 1–4 GPIO

For a compatible Pi with the RF path on GPIO4 (header pin 7), select `gpio` even if the compiled list calls it `rpi-gpio`. Drive level 0 is the lowest drive setting. It still requests RF output. For a supported GPIO20 route (header pin 38), change the pin number to `20`.

```bash
sudo wsprrypi --no-web \
  --backend gpio \
  --transmit-gpio 4 \
  --gpio-power-level 0 \
  --terminate 1 \
  N9NNN EM10 13 20m
```

### Pi 5 or Compute Module 5

Use `rp1-gpclk` with the installed driver. This example requests GPIO4 at 2 mA. Use `20` for GPIO20 only when the wiring matches. Startup can select a route when none is active. If another route is active or output is inhibited, stop and [check RP1](../Advanced_Operations/rp1_gpclk.md#troubleshooting) before retrying.

```bash
sudo wsprrypi --no-web \
  --backend rp1-gpclk \
  --transmit-gpio 4 \
  --rp1-gpio-drive-ma 2 \
  --terminate 1 \
  N9NNN EM10 13 20m
```

### External Si5351

This example uses I2C bus 1, address `0x60`, a 25 MHz crystal with a 10 pF load setting, and CLK0. Match the [Si5351 options](transmitter_backends.md#si5351-backend) to the board and connected output before running it. An external Si5351 does not require the RP1 driver.

```bash
sudo wsprrypi --no-web \
  --backend si5351 \
  --si5351-i2c-bus 1 \
  --si5351-i2c-address 0x60 \
  --si5351-reference-source crystal \
  --si5351-reference-frequency 25000000 \
  --si5351-crystal-load-capacitance 10 \
  --si5351-tx-output CLK0 \
  --si5351-power-level 1 \
  --terminate 1 \
  N9NNN EM10 13 20m
```

## Verify the result

Keep the terminal open. WSPR uses two-minute slots starting on even UTC minutes, so output can take time to begin. Look for `Started transmission`, then `Completed transmission`, and check for errors through process exit. `WSPR loop running.` alone only confirms scheduler startup. If the command reports a failure, check the first error, selected backend, pin or I2C settings, and service state before retrying.

If a receiver is available, confirm the callsign, locator, and power report with a local WSPR decoder using a suitably attenuated sample. Check that output stops. Terminal messages cannot establish RF power, frequency accuracy, or spectral purity. A dummy-load test does not require a public reception report.

## Repeat or return to managed operation

- **Repeat in the foreground** — Replace `--terminate 1` with `--repeat`. The repeat option overrides the count. Press Ctrl+C to request shutdown, wait for the command to exit, and verify that output has stopped.
- **Stay in direct mode** — Leave the service stopped. To prevent automatic service startup at boot, use `sudo systemctl disable wsprrypi`. The foreground command does not restart at boot.
- **Return to managed operation** — Saved settings and schedules can resume. When safe, use `sudo systemctl start wsprrypi` if the service was running. Restore boot startup separately with `sudo systemctl enable wsprrypi` if previously enabled and disabled for this test.

Keep the backend running for [saved settings and local maintenance](saved_settings.md). The local settings command covers selected advanced values. Use [Setup](../User_Interface/Setup/index.md) on a web installation or separate controller for ordinary saved station settings and scheduling.

## Command reference

```text
wsprrypi [options] CALLSIGN GRID POWER FREQ [FREQ...]
```

### Positional arguments

- `CALLSIGN` identifies the station.
- `GRID` gives its Maidenhead locator.
- `POWER` gives the reported power in dBm.
- `FREQ` accepts a band alias or dial frequency. Add more entries to specify a sequence. A `0` entry skips a slot.

See [General and WSPR Options](wspr_options.md), [Transmitter Backend Options](transmitter_backends.md), [CW Mode Options](cw_modes.md), and [Test Tone](service_test_controls.md#test-tone).
