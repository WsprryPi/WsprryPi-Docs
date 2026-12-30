# Install or update

Before installing, check [What you need](../requirements.md). On Raspberry Pi OS Bookworm or Trixie, open a terminal on the Pi or connect over SSH. For a separate computer, see [Install a controller](controller.md).

**Time synchronization.** Both core-only and web installations require Chrony. When installing the station packages, the installer automatically replaces `systemd-timesyncd` if present. If another time service conflicts with Chrony, the installer stops for administrator review. Repository-only enrollment leaves the time service unchanged.

**Choose one starting point.** A fresh install already enrolls the Pi in APT. You do not need a separate enrollment step.

- [Fresh install with the web interface](#fresh-install) or [core only for CLI operation or remote management](#core-only)
- [Enroll in APT without installing WsprryPi](#repository-only-enrollment)
- [Move an existing installation to the new APT packages](#move-an-existing-installation-to-the-new-apt-packages)
- [Update a node already using the new APT packages](#routine-updates)

(install-wspr)=
(install-wsprrypi)=
## Fresh install

Use this on a Pi without WsprryPi. Leave the transmitter disconnected. This command enrolls the Pi in the **testing** channel and installs WsprryPi with the web interface.

**Pi 5 and Compute Module 5** — On a supported new station, the installer also installs the [RP1 GPCLK driver](../Advanced_Operations/rp1_gpclk.md). Restart the Pi before using GPIO output. An external Si5351 works with the driver installed and idle. To skip driver installation, replace `sudo bash` with `sudo bash -s -- --no-rp1` below.

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh | sudo bash
```

Open `http://<pi-hostname>.local/wsprrypi/` using your Pi’s hostname, then [check the node](#after-installation).

### Core only

Leave the transmitter disconnected. Choose this **instead of the full install** to run commands directly on the Pi or to manage the node from a separate controller. Direct CLI operation requires no controller. The installer enrolls the Pi in testing and installs WsprryPi without a local web interface.

**Pi 5 and Compute Module 5** — On a supported new station, the installer also installs the [RP1 GPCLK driver](../Advanced_Operations/rp1_gpclk.md). Restart the Pi before using GPIO output. An external Si5351 works with the driver installed and idle. To skip driver installation, add `--no-rp1` after `--core-only` below.

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh | sudo bash -s -- --core-only
```

For CLI-only operation, continue with [Check the installation](../Command_Line_Operations/quick_start.md#check-the-installation). For remote management, continue with [After installation](#after-installation).

## Repository-only enrollment

Use this to prepare a Pi for **later** installation. It adds the testing source and its signing key. It does not install WsprryPi, convert a script installation, or remove old APT hooks.

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh | sudo bash -s -- --repository-only
```

When ready, run the [full](#fresh-install) or [core-only](#core-only) command. If WsprryPi is already installed, use the next section instead.

(before-conversion)=
## Move an existing installation to the new APT packages

**Stop if WsprryPi manages your RP1 driver or ownership is uncertain.** This includes RC.2.7 stations with managed RP1 2.0.6-1 and APT admission hooks. Do not upgrade either package, remove admission hooks, or run the installer. Leave the existing client, driver, and recovery tools installed. Preserve the hooks, receipts, and ownership records. A managed retirement procedure exists, but it has not been qualified for existing production stations. Contact the maintainer before attempting migration.

Turn off **Transmit enabled** if the node must stay silent. Let active work finish, save changes, and resolve [interrupted updates](station_updates.md#interrupted-updates) and package holds before continuing.

- **Installed by script, versions 1–4, including RC.2.2:** The command below converts the node directly, without another prompt. It stops services, retains valid settings and scheduling intent, and disables transmission and automatic startup. It removes imported INI and obsolete files after successful import. There is no automatic backup.
- **Already using the previous WsprryPi APT repository:** Run the same command once, outside APT. It keeps the channel and installed profile, enables the node packages, and retires old admission hooks during an eligible upgrade. It does not retire a managed RP1 driver. Services may restart and saved schedules can resume.

**Pi 5 and Compute Module 5** — Conversion leaves your driver setup unchanged. For GPIO output, [check or install the RP1 GPCLK driver](../Advanced_Operations/rp1_gpclk.md). An external Si5351 does not need it.

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh | sudo bash
```

A new subscription defaults to testing. An existing subscription stays on its current channel. If the installer reports that APT already manages the node, continue with [routine updates](#routine-updates). Do not edit the source by hand.

## Routine updates

Use this after a fresh install or the one-time transition above. If you still need to move an existing node, [check eligibility first](#move-an-existing-installation-to-the-new-apt-packages).

Turn off **Transmit enabled** first if silence is required. Updates retain saved policy. Services may restart and active schedules can resume. Review proposed changes before accepting.

```bash
sudo apt update && sudo apt upgrade
```

If APT keeps WsprryPi back because Chrony needs to replace `systemd-timesyncd`, follow the [Chrony upgrade steps](station_updates.md#switch-to-chrony).

A WsprryPi update does not initiate a reboot. If you update the separate RP1 driver, schedule a maintenance reboot to load both new modules. Check route readiness afterward. See [Updates and recovery](station_updates.md).

## After installation

Time synchronization can pause during the switch to Chrony. {ref}`Verify synchronization and the selected time source <configure-and-verify-chrony>` before transmitting.

**CLI only** — [Check the installation and run one WSPR transmission](../Command_Line_Operations/quick_start.md#check-the-installation). Skip the browser steps below.

**Web interface or separate controller** — On the controller, select the intended node under **Device** when available. Keep transmission off while checking identity, settings, schedule, backend, readiness, and the active route under **Setup → Transmitter** and **Operation**. Complete [Setup](../User_Interface/Setup/index.md) before enabling output.

Conversion sets `Transmit = False` and `Enable on Boot = Never`. When ready, switch on **Transmit enabled** in **Operation**. Choose **Reboot behavior** separately. Leave **Disable transmission on (re)boot** selected to prevent automatic startup.

## Package versions and settings

The testing channel offers `v4.0.0-rc.3` as `4.0.0~rc.3-1+bookworm.1` on Bookworm and `4.0.0~rc.3-1+trixie.1` on Trixie. Stable does not include this release candidate. APT selects packages from the subscribed channel. Check the [archive fingerprints](package_signing.md).

Conversion uses established SQLite settings first and stops if that state is invalid. If no SQLite state exists, it uses `/usr/local/etc/wsprrypi.ini`, then `/usr/local/etc/wspr.ini`, then defaults.

## System Changes

Chrony takes over clock synchronization from `systemd-timesyncd`. If the Pi uses custom time servers, check the Chrony configuration and selected source after installation. On a node already managed by APT, follow the [Chrony upgrade steps](station_updates.md#switch-to-chrony) if the update is held back.

Enrollment installs the verified archive keyring and a source scoped to that keyring. The full profile includes web services. Review local service overrides before conversion. Check [RP1 requirements](../Advanced_Operations/rp1_gpclk.md) separately for Pi 5 GPIO output.

### Pico USB firmware tools

APT installs picotool as a separate dependency. Installing the station does not flash a Pico.

To program a Pico, use the standalone Pico installer and follow its exclusive-access and recovery procedure. See [Pico firmware over USB](../User_Interface/Setup/Transmitter/index.md#install-or-update-pico-firmware-over-usb).

### Developer builds

From a local checkout, `sudo ./scripts/install.sh --binary-source build` builds and tests the edited source as the invoking user. Add `--debug` for debug packages. Output goes to `~/wsprrypi-packages`. This command neither installs packages nor substitutes a download if the build fails.

## Uninstall WsprryPi

See [Removal and reset](station_updates.md#removal-and-reset) before removing packages. Removing the metapackage alone leaves the application installed.


## Optional network diagnostic logging

The installer packages the separate unprivileged UDP logging worker with the application and UI. New installations leave export and listening disabled. Enabling it requires working journald access and enforceable memory/PID cgroup controllers. Read the local installation state in **Logs → Logging on this Pi** before configuring it. The [Logs guide](../User_Interface/Logs/index.md#receive-udp-logs-on-this-pi) covers explicit bind/peer setup, plaintext trust, forwarding, service removal, retained policies and journal storage pressure.

## Optional Wsprry Insights observations

Each participating Linux transmitter supplies its own observations, including a Pi managed from another host. With Pico receipt collection enabled, the same read-only socket exposes receipts from enrolled Picos. Committed Pi publications and Pico receipts share the local SQLite History store and survive a backend restart. Reading or forwarding a publication leaves it subject to the station’s retention policy.

For station account provisioning, enrollment, and retention limits, see [Forward station history](#forward-station-history). For local collection with an administrator-managed backend, see [Configure Wsprry Insights observations](../Command_Line_Operations/service_test_controls.md#configure-wsprry-insights-observations).

## Forward station history

Use 64-bit Raspberry Pi OS Bookworm or Trixie with the distribution’s Python 3 and `python3-venv` for the Insights station package. Use the Linux transmitter installer and a compatible WsprryPi executable with the bare `--history-observation` option. Reserve 512 MiB for the queue plus a 1 GiB free-space floor on the station filesystem. The reader and forwarder run locally. The collector and PostgreSQL run on a separate host.

Budget a further 256 MiB for the protected local History database and its SQLite working files. The Pi and its enrolled Picos share this allocation. The Pi retains publications for seven days of trusted elapsed time when space permits. Under space pressure it expires the oldest publications first, including younger ones. [Initialize local History](../Command_Line_Operations/service_test_controls.md#initialize-local-history) before starting collection on a previously RAM-only station.

Wsprry Insights owns its station software, accounts, and collector enrollment. Installing or removing WsprryPi does not enroll or remove Insights. Follow [Enroll a station](https://github.com/WsprryPi/Wsprry-Insights/blob/main/docs/transmission.md#enroll-a-station) and verify the destination in [Setup → Insights](../User_Interface/Setup/index.md#insights). Keep queued observations and credentials until the collector confirms delivery.
