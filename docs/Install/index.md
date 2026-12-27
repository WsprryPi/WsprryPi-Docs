# Install or update

(install-wspr)=
## Install WsprryPi

For a separate controller, see [Controller-only installation](controller.md). Review [hardware](#gather-hardware), [prerequisites](#prerequisites), and [archive fingerprints](package_signing.md) before enrollment.

## Before conversion

APT selects the candidate for the subscribed channel. The testing release is `v4.0.0-rc.2.8` with these package versions.

- Bookworm — `4.0.0~rc.2.8-1+bookworm.1`
- Trixie — `4.0.0~rc.2.8-1+trixie.1`

**Stop if RP1 is managed by an earlier installation or ownership is uncertain.** This includes RC.2.7 nodes with both the managed driver and APT admission hooks. Do not upgrade either package, remove hooks, or run the installer. Keep the existing client, driver, receipts, and recovery tools together. Ask the maintainer to establish a supported retirement procedure first.

Use Raspberry Pi OS Bookworm or Trixie on armhf or arm64. If silence is required, turn off **Transmit enabled** on the intended node before maintenance. Allow active work to finish and save changes. Services may restart and saved schedules may resume during ordinary APT upgrades.

On a new node, the command enrolls APT in testing and installs the full node with the web interface. It converts eligible v1–v4 script installations in place without another prompt. RC.2.2 can convert directly. Conversion stops services and retains valid settings and scheduling intent. It uses established SQLite settings first. Invalid established state stops conversion. Without that state it uses `/usr/local/etc/wsprrypi.ini`, then `/usr/local/etc/wspr.ini`, then defaults. After a successful import, conversion removes the imported INI and obsolete files without an automatic backup. Conversion sets `Transmit = False` and `Enable on Boot = Never`.

On an eligible RC.2.7 node with admission hooks, finish recovery and review holds first. Run the command below directly in a shell before using APT to update the node. It retires old hooks during the upgrade. It does not retire managed RP1. Existing subscriptions and profiles are preserved. Conflicting selections are refused.

**New nodes and testing subscribers** can use this command. For an existing subscription on another channel, omit `--channel testing`. Stable does not offer this release candidate.

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh | sudo env REPO_BRANCH=devel bash -s -- --channel testing
```

The default for fresh enrollment is testing. `REPO_BRANCH` selects the matching installer companion. APT selects the package version. For a fresh node, append `--core-only` to omit the web interface or `--repository-only` to configure the source and keyring without changing node packages, hooks, or script ownership. RP1 is optional and installed separately.

Existing subscriptions without node components keep their installed node and driver versions. Run the installer once on eligible nodes, including those without old hooks, to enable updates on the same channel. Do not add components by hand.

Once the node is enrolled and the old hooks are gone, use `sudo apt update && sudo apt upgrade`. Check proposed changes and respect holds. Saved policy persists. A normal node update does not initiate a reboot. A standalone RP1 upgrade leaves the running modules in place. Schedule a maintenance reboot to load the new modules. Verify both modules and route readiness afterward.

On the controller, select the intended node under **Device** when available. Keep transmission off while checking identity, settings, schedule, backend, readiness, and the active route under **Setup → Transmitter** and **Operation**. Once ready to transmit, deliberately switch on **Transmit enabled** in **Operation**. Choose **Reboot behavior** separately. Leave **Disable transmission on (re)boot** selected to prevent automatic startup.

If interrupted, keep output off, retain recovery files, and inspect APT and service errors. Resolve ownership, signature, or hold conflicts before retrying. Never bypass a failed check.

See [Updates and recovery](station_updates.md) for existing APT nodes. On a full installation open `http://<pi-hostname>.local/wsprrypi/` and complete [Setup](../User_Interface/Setup/index.md).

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

## System Changes

Enrollment installs the verified archive keyring and a source scoped to that keyring. The full profile includes web services. Review local service overrides before conversion. Check [RP1 requirements](../Advanced_Operations/rp1_gpclk.md) separately for Pi 5 GPIO output.

### Pico USB firmware tools

APT installs picotool as a separate dependency. Installing the station does not flash a Pico.

To program a Pico, use the standalone Pico installer and follow its exclusive-access and recovery procedure. See [Pico firmware over USB](../User_Interface/Setup/Transmitter/index.md#install-or-update-pico-firmware-over-usb).

### Repository-only enrollment

After staging the source on a fresh node, rerun the bootstrap with the intended profile when ready to install.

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
