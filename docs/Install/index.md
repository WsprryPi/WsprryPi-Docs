# Installing WsprryPi

For Raspberry Pi OS stations, start with [Before conversion](#before-conversion), then [install RC.2.7](#install-wsprrypi). For existing APT installations use [Updates and recovery](station_updates.md). For a computer that manages remote transmitters use [Controller-only installation](controller.md).

## Gather Hardware

For installation on a Raspberry Pi, you need the following:

- A Raspberry Pi
- An SD card for the OS image
- A power supply for the Pi.  Pay attention to potentially noisy power supplies here.  Use a well-regulated supply with sufficient ripple suppression.  You may see supply ripple as mixing products centered around the transmit carrier, typically at 120Hz (60Hz mains frequency) and 100Hz (50Hz mains frequency).

To use a Pico 2 W as an external output, follow [Add a WsprryPico](pico.md). It covers connection and Fleet setup on an installed Pi and links to the Pico's firmware and hardware instructions.

If you choose the Si5351 backend, you also need an Si5351 clock generator. While I have provided a KiCad design for a Pi HAT with a purpose-built circuit surrounding the Si5351, you may also use one of the common breakout boards:

- [Adafruit Si5351 Clock Generator Breakout](https://learn.adafruit.com/adafruit-si5351-clock-generator-breakout/overview) - This board uses a 25 MHz crystal.
- [QRP Labs Si5351A Synthesizer](https://www.qrp-labs.com/synth.html) - This kit is supplied with a 27 MHz crystal and supports optional TCXO configurations.

The Pi header I2C connection uses GPIO2 and GPIO3. For a USB-connected Si5351, follow the host-specific guide:

- [Linux USB I2C setup](linux_si5351.md): kernel driver, stable adapter identity, permissions, and qualification limits.
- [macOS USB I2C setup](macos_si5351.md): native MCP2221A transport, source build, direct CLI and saved settings, and qualification limits.

## Prerequisites

Use Raspberry Pi OS Bookworm or Trixie with internet access, synchronized time, and a local console or SSH. Lite and Desktop are supported. The installer detects the userspace with `dpkg`. A 32-bit installation uses armhf even on a 64-bit kernel. Leave the transmitter disconnected during first setup. Review [station requirements](../requirements.md) before connecting hardware.

## Before conversion

**Running the RC.2.7 installer is consent to APT enrollment and mandatory in-place conversion.** A new station or an eligible script station joins WsprryPi’s `testing` channel. There is no confirmation prompt or option to stay script-managed. Services may restart. A verified migration can restore an enabled schedule. Disable transmission first if the station must stay silent.

1. Save an encrypted backup off the Pi. Finish any pending application or driver recovery. Record custom web files and service overrides. Stop if ownership is unclear.
2. Check the RP1 version with `dpkg-query -W rp1-gpclk-dkms`. An absent package needs no removal. For **1.x**, follow the [provider-only removal instructions](https://github.com/WsprryPi/RP1-GPCLK-DKMS/releases/tag/v2.0.0) for the original owner. Use the matching WsprryPi helper for script ownership or the standalone procedure for an independently installed package. Verify removal before installing 2.x. Do not uninstall the station, delete recovery records, or force a driver upgrade or downgrade.
3. Check the script release. RC.2.3 through RC.2.6 can convert when their executable, supporting files, and service ownership pass review. Older Betas and RCs need a supported predecessor first. Stop if the installer cannot identify the installation. Preserve the existing station and request help with the reported mismatch.

### RC.2.2 only

RC.2.2 lacks the persistent protection needed during conversion. On a script-managed RC.2.2 station only, run the pinned bridge first. It keeps script ownership. Verify the station starts with the expected settings before continuing to RC.2.7. Never run this command on an APT station.

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh |
  sudo env REPO_BRANCH=devel bash -s -- \
    --binary-source release --release-tag v4.0.0-rc.2.3
```

## System Changes

The installer verifies the pinned keyring digest and primary fingerprint, installs the verified keyring, configures `https://apt.wsprrypi.net` for the detected suite, and refreshes package indexes. The source uses `Signed-By` with `/usr/share/keyrings/wsprrypi-archive-keyring.gpg`. This confines trust to the project source. The operating system supplies dependencies including a time service. Full installations also use Apache, PHP, and the browser service.

APT supplies project picotool 2.3.1 and RP1 2.0.6. On eligible Pi 5 systems the installer prepares DKMS, running-kernel headers, and any required cross-compiler before installing the station. The provider stays inactive on older boards. No separate driver download or board selection is needed.

(install-wspr)=
## Install WsprryPi

**Release candidate v4.0.0-rc.2.7** uses APT for Raspberry Pi OS stations. Read [Before conversion](#before-conversion) and compare the [signing fingerprints](package_signing.md) first. Running this command accepts testing enrollment and conversion of eligible installations. Saved settings stay in place. Services may restart.

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh |
  sudo env REPO_BRANCH=devel bash -s -- \
    --binary-source release --release-tag v4.0.0-rc.2.7
```

The installer and supporting files follow `devel`. For a new headless station append `--no-web` to the command. To leave RP1 inactive on a new station append `--no-rp1`. These options select initial preferences. For unattended use, arrange authorized noninteractive sudo access first. The installer never reboots the Pi or changes the OS release automatically.

A rerun preserves the APT channel, web profile, holds, and administrator choices. Use [Updates and recovery](station_updates.md) for an installed station. A successful package transaction alone does not establish transmit readiness.

### First startup

Open `http://<pi-hostname>.local/wsprrypi/` on the local network, replacing the hostname with the Pi’s name. Complete [Setup](../User_Interface/Setup/index.md). On Pi 5, select GPIO4 or GPIO20 only when using [RP1](../Advanced_Operations/rp1_gpclk.md). A saved pin can coexist with a neutral controller. Confirm the active route before enabling transmission.

### Pico USB firmware tools

The station package supplies picotool. Installing the station does not flash a Pico.

To program a Pico, use the standalone Pico installer and follow its exclusive-access and recovery procedure. See [Pico firmware over USB](../User_Interface/Setup/Transmitter/index.md#install-or-update-pico-firmware-over-usb).

### Repository-only enrollment

For administrative staging on a fresh Pi, append `--repository-only` to the RC command, plus `--no-web` for a core-only profile. This refreshes the indexes without installing a station or converting a script installation. To complete a fresh installation, rerun the RC command without `--repository-only`. On Pi 5 this ensures the driver prerequisites are ready before APT admits the station.

After enrollment and prerequisite preparation, the full package command is

```bash
sudo apt install wsprrypi
```

For a core-only profile use

```bash
sudo apt install wsprrypi-core
```

### Developer builds

From a local checkout, `sudo ./scripts/install.sh --binary-source build` builds and tests the edited source as the invoking user. Add `--debug` for debug packages. Output goes to `~/wsprrypi-packages`. This command neither installs packages nor substitutes a download if the build fails.

## Uninstall WsprryPi

See [Removal and reset](station_updates.md#removal-and-reset) before removing packages. Removing the metapackage alone leaves the application installed.


## Additional Hardware

The direct GPIO backend can use GPIO4 (header pin 7) or GPIO20 (header pin 38), but its square-wave output requires the filtering, DC blocking, and protection described in the [RF and Electrical Reference](../Advanced_Operations/rf_electrical.md). Do not connect an antenna directly to an unfiltered GPIO pin.


## Optional network diagnostic logging

The installer packages the separate unprivileged UDP logging worker with the application and UI. New installations leave export and listening disabled. Enabling it requires working journald access and enforceable memory/PID cgroup controllers. Read the local installation state in **Logs → Logging on this Pi** before configuring it. The [Logs guide](../User_Interface/Logs/index.md#receive-udp-logs-on-this-pi) covers explicit bind/peer setup, plaintext trust, forwarding, service removal, retained policies and journal storage pressure.

## Optional Wsprry Insights observations

Each participating Linux transmitter supplies its own observations, including a Pi managed from another host. With Pico receipt collection enabled, the same read-only socket exposes receipts from enrolled Picos. Committed Pi publications and Pico receipts share the local SQLite History store and survive a backend restart. Reading or forwarding a publication leaves it subject to the station’s retention policy.

For station account provisioning, enrollment, and retention limits, see [Forward station history](#forward-station-history). For local collection with an administrator-managed backend, see [Configure Wsprry Insights observations](../Command_Line_Operations/service_test_controls.md#configure-wsprry-insights-observations).

## Forward station history

Use 64-bit Raspberry Pi OS Bookworm or Trixie with the distribution’s Python 3 and `python3-venv` for the Insights station package. Use the Linux transmitter installer and a compatible WsprryPi executable with the bare `--history-observation` option. Reserve 512 MiB for the queue plus a 1 GiB free-space floor on the station filesystem. The reader and forwarder run locally. The collector and PostgreSQL run on a separate host.

Budget a further 256 MiB for the protected local History database and its SQLite working files. The Pi and its enrolled Picos share this allocation. The Pi retains publications for seven days of trusted elapsed time when space permits. Under space pressure it expires the oldest publications first, including younger ones. [Initialize local History](../Command_Line_Operations/service_test_controls.md#initialize-local-history) before starting collection on a previously RAM-only station.

Wsprry Insights owns its station software, accounts, and collector enrollment. Installing or removing WsprryPi does not enroll or remove Insights. Follow [Enroll a station](https://github.com/WsprryPi/Wsprry-Insights/blob/main/docs/transmission.md#enroll-a-station) and verify the destination in [Setup → Insights](../User_Interface/Setup/index.md#insights). Keep queued observations and credentials until the collector confirms delivery.
