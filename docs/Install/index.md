# Installing WsprryPi

:::{note}
The saved-settings, separate browser service, and backup/restore procedures apply to builds that support SQLite state. Check the installed executable's help for these commands, and follow the installation instructions for that version.
:::

For a first local station, check [What you need](../requirements.md), review the prerequisites and system changes below, then follow [Install WsprryPi](#install-wspr) for the stable channel. After installation, continue with [Your first WSPR transmission](../first_transmission.md).

For a development build, use [Development installation](beta7.md). For the pinned prerelease, use [RC.2 installation](rc2.md). For a host that manages remote transmitters without local output, use [Install a Controller-Only Host](controller.md).

For the WsprryPi APT archive fingerprints, see [Package Signing and Verification](package_signing.md).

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

The remaining steps on this page configure a Raspberry Pi. For other roles or hosts, use the controller-only or USB I2C guides above.

This section may be the most challenging part of the whole installation.  *You must have a working Raspberry Pi with Internet access.* It can be hard-wired or on Wi-Fi.  There is no better place to learn how to set up your new Pi than from the people who make it themselves.  [Go here](https://www.raspberrypi.com/documentation/computers/getting-started.html) and learn how to install the operating system with the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).  To enable SSH access, pre-configure your image with your local/time zone, Wi-Fi credentials, and a unique hostname.

WsprryPi supports Raspberry Pi OS Trixie and Bookworm. Precompiled executables cover supported 32-bit ARMv6 and 64-bit AArch64 installations, including Pi 1 and Pi Zero systems.

Use the [development installer](beta7.md) for automatic binary downloads. The stable-channel commands on this page continue to build the current stable application from source. OS support does not qualify every transmitter or band; see the [band qualification table](../Advanced_Operations/output.md#band-qualification).

You can use a full-featured desktop version with all the bells and whistles, or WsprryPi runs on the Lite version on an SD card as small as 2 GB (although a minimum of 8 GB seems more comfortable these days).  You can even run it headless without a keyboard, mouse, or monitor.  If you enable SSH, you can use your command line from Windows 10/11, macOS, or another Pi.

Whatever you do, you need command-line access to your Pi to proceed via SSH or the console.  Once you are up and running and connected to the Internet, you may proceed with WsprryPi installation.  Follow the Raspberry Pi Imager instructions for your chosen operating system.  You only need command-line (SSH) access to the Pi, but you are welcome to use any other configuration.

## System Changes

Aside from the obvious, installing WsprryPi, the install script makes these changes:

- **Install Apache2**, a popular open-source, cross-platform web server that is the most popular web server by the numbers.  The [Apache Software Foundation](https://www.apache.org/) maintains Apache.  Apache is used to control WsprryPi from an easy-to-use web page.  Additionally, if you have not previously used the Apache installation, a redirect from the root of the web server to `/wsprrypi/` is created for ease of use.  Finally, the script creates proxy mappings and a managed access policy for communication between the web page and application:
  - `http://127.0.0.1:31415/config` to `/wsprrypi/config` for getting/setting the configuration
  - `http://127.0.0.1:31415/version` to `/wsprrypi/version` to retrieve the running version.
  - `ws://127.0.0.1:31416/socket` to `/wsprrypi/socket` for WebSocket communications.
  - A managed privileged-network-safety policy that restricts protected HTTP operations and the entire browser-facing WebSocket endpoint to directly connected Ethernet/Wi-Fi networks by default. The installer validates the complete Apache configuration before reloading it.
- **Install Chrony**, [a replacement for ntpd](https://chrony-project.org/).
- **Install PHP**, a popular, general-purpose scripting language that is especially suited for web development.  The [PHP Group](https://www.php.net/) maintains PHP.  I wrote the web pages in PHP.
- **Install required packages and tools**, including `git` and runtime libraries. Application source builds and RP1 GPIO driver preparation also require their respective development packages.
- **Supply Pico USB firmware tools with the [development installer](beta7.md#pico-usb-firmware-tools).** It installs Python and libusb and supplies prebuilt picotool when a compatible copy is not already installed.
- **Install and configure WsprryPi.** See [Release binary or source build](#release-binary-or-source-build) for executable selection and compilation options.
- **Install and validate RP1 GPIO support on Raspberry Pi 5-family systems.** The installer resolves a compatible RP1-GPCLK-DKMS provider, verifies its source and installed artifacts, and first establishes route-neutral administration. Fresh setup has no selected route. An explicitly saved RP1 GPIO4/GPIO20 selection can then be restored, with transmission disabled. Package installation, neutral activation, and route restoration are separate; none grants output authorization. Automatic provider installation is independent of the selected transmit backend, including Si5351. `INSTALL_RP1_GPCLK_DKMS=false` explicitly omits provider installation.
- **Disable the Raspberry Pi's built-in sound card.** WsprryPi uses the RPi PWM peripheral to time the frequency transitions of the output clock.  The Pi's sound system also utilizes this peripheral; any sound events during a WSPR transmission interfere with the WSPR transmission.

(install-wspr)=
## Install WsprryPi

You may use this command to install WsprryPi (one line):

```bash
curl -fsSL installwspr.aa0nt.net | sudo bash
```

This shorter URL relies on my hosted DNS for a redirect to GitHub.  If my DNS is broken for some reason, you may see an error like this:

`curl: (22) The requested URL returned error: 404`

If that happens, this longer form should work:

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/main/scripts/install.sh | sudo bash
```

This install command is idempotent; running it again updates the application without requiring you to remove an exact installer-owned RP1 provider first. On Pi 5-family systems, the installer safely returns any exact owned route to a neutral, inhibited state before replacing provider or application files. It refuses foreign, modified, mixed, or otherwise unproven provider state instead of adopting or removing it. If an update is released, re-run the installer to take advantage of the new release.

Use a clean provider installation for RP1-GPCLK-DKMS 2.x or later. If an earlier provider is present, keep transmission disabled and use its original lifecycle tools to recover and remove it. Verify removal before installing the new provider. Stop if ownership or recovery inputs are uncertain. Never rename or edit receipts. Preserve application settings, both SQLite databases, History, credentials and unrelated station files.

By default, the installer selects [RP1-GPCLK-DKMS v2.0.0](https://github.com/WsprryPi/RP1-GPCLK-DKMS/releases/tag/v2.0.0) and verifies the exact source commit pinned by WsprryPi. Explicit `release` selection chooses the latest eligible published release, including prereleases, without a development fallback. The provider reports its version and verifies interface compatibility, exact native ownership, recovery inputs, and predecessor absence. Repeated identical inputs retain the owned installation; changed inputs at the same version replace it; a compatible higher version upgrades it. Unexpected changes to installed code are preserved and stop replacement. See [RP1 installation and ownership](../Advanced_Operations/rp1_gpclk.md#installation-and-ownership) for source selection, version ordering, and recovery.

The installer installs its pinned qualification evidence locally, including updates that skip an unchanged provider. No separate qualification-release download or cache refresh is needed. The evidence cannot authorize transmission. See [installed evidence and status](../Advanced_Operations/rp1_gpclk.md#installed-evidence-and-status). Missing or corrupt evidence is an installation-integrity problem, rather than a new band-unavailability result.

### Pico USB firmware tools

The [development installer](beta7.md) keeps an existing compatible USB-enabled picotool. If no compatible copy is available, it downloads the packaged tool with its required support files. Prebuilt packages cover Bookworm and Trixie, each with 32-bit ARMv6 and 64-bit AArch64 userspace. The installer selects the matching package and verifies the download and packaged files before installing them.

Picotool is never compiled on the Pi, including when you request a WsprryPi application source build. A missing or invalid picotool download stops installation without a compilation fallback. No separate picotool setup is needed with the development installation command.

To program a Pico, use the standalone Pico installer and follow its exclusive-access and recovery procedure. See [Pico firmware over USB](../User_Interface/Setup/Transmitter/index.md#install-or-update-pico-firmware-over-usb).

### Upgrading a customized web interface

Every installed web interface includes an immutable manifest describing the UI files supplied by that installation. Before replacing the web interface, the installer classifies the existing files:

- `packaged`: all covered files match the prior packaged manifest.
- `locally_modified`: a valid prior manifest exists, but covered files were modified, added, or deleted.
- `unknown`: the prior installation cannot be compared safely, for example because its manifest is missing, malformed, unreadable, or unsupported.

For a `locally_modified` installation, the installer creates a unique verified backup under `/var/backups/wsprrypi/ui` before changing the live web files. The backup preserves modified and added files and the prior manifest. A machine-readable `modification-report.json` records modified, added, and missing paths. Missing files have no bytes to copy, so the report is their recovery record.

For an `unknown` installation, the installer backs up the complete covered UI tree before replacement. Runtime and installer-backup directories are excluded from UI identity and are not folded into this covered-tree backup.

The installer verifies the backup before replacing the live UI. If backup creation or verification fails, replacement does not begin. After a successful backup, the installer installs the complete new packaged UI; it does not merge customizations into new files. Recover any desired customization manually by comparing the reported backup with the new installation.

The installer stays quiet when the existing UI matches the packaged files and no backup is needed. If it finds local modifications, the final output shows a short **Customized UI backed up** notice with change counts, the backup directory, and the detailed modification report. An `unknown` installation instead shows **Existing UI backed up**, because the installer preserved the prior files but could not prove whether they were customized. Keep the reported locations until you have reviewed or recovered the files. A UI publication error is always reported, even when no backup was created.

To refuse replacement when the existing UI is `locally_modified` or `unknown`, pass:

```bash
sudo ./scripts/install.sh \
  --fail-on-ui-modifications
```

This option leaves the existing UI in place instead of creating a replacement backup and publishing the new UI. Resolve or preserve the reported installation state, then run the installer again without the option when ready to replace it.

### Release binary or source build

The [development installer](beta7.md) downloads the newest published executable for the selected branch that matches your Pi's operating-system release and userspace architecture. Prereleases for that branch are eligible. Published builds cover Trixie and Bookworm on supported 32-bit and 64-bit Pis. The `devel` installer uses this selection; the stable-channel commands above build from source.

With a compatible release executable, installation skips application compilation, its build dependencies, build-memory and swap checks, temporary build-swap preparation, and compilation-time and parallelism estimates. This also applies to Pi 5-family systems when the RP1 GPIO driver is selected. This can save up to an hour on older hardware such as the Pi 1 and Pi Zero. It still installs runtime dependencies and supporting files. Pi 5-family RP1 GPIO driver preparation remains separate and can still require compilation tools and matching kernel headers.

If no compatible published executable exists, the development installer builds from source. A failed release lookup, download, or validation stops installation instead of triggering a source build.

Source builds can take longer on older or low-memory Pis. When compilation is needed, the installer reports available resources and planned parallelism before starting its progress steps.

The installer reports progress for each operation. The following excerpt shows executable replacement during an update; other installation steps are omitted:

```text
[  ✔  ] Complete: Stage executable for /usr/local/bin/wsprrypi.
[  ✔  ] Complete: Back up existing executable at /usr/local/bin/wsprrypi.
[  ✔  ] Complete: Stop wsprrypi.service.
[  ✔  ] Complete: Install executable at /usr/local/bin/wsprrypi.
```

The backup message appears only when an executable already exists at the destination. The service-stop message appears only when the service is running. Other messages vary with your Pi, installed packages, and installation options. Each `Complete:` message confirms that an operation succeeded; executable replacement alone does not mean the entire installation has finished. If an operation fails, the installer reports `Failed:` for that operation. See [development startup and recovery](beta7.md#startup-and-recovery-after-a-failed-update) for the startup checks and executable recovery limits.

You may see:

```text
*Important Note:*

WsprryPi uses the same hardware as the sound system to generate
radio frequencies.  This soundcard has been disabled.  You must
reboot the Pi with the following command after install for this
to take effect:

'sudo reboot'

Press any key to continue.
```

The [development installer](beta7.md) finishes with a summary like this:

```text
Installation successful: Wsprry Pi.

To configure Wsprry Pi, open the following URL in your browser:

  http://wspr3.local/wsprrypi/
  http://10.0.0.52/wsprrypi/

If the hostname URL does not work, try using the IP address.
Ensure your device is on the same network and that mDNS is
supported by your system.
```

The web addresses vary with your installation. The installer validates the selected executable before reporting success.

If the script prompts you to reboot, do that now.  At this point (and if you rebooted if prompted), WsprryPi is installed and running.

Note the URL for the configuration UI, listed as `{name}.local`, and the IP address choice.  You can access your system using the `{name}.local` name without needing to remember the IP address.  The `{name}.local` is convenient for automatically assigned IP addresses in most home networks.  The IP address of your Raspberry Pi may change over time, but its hostname stays the same unless you change it.

Some Windows systems can use this naming standard without additional work, but others may need to install Apple's [Bonjour Print Services](https://support.apple.com/kb/dl999) to enable this helpful tool.  If you encounter a 'host not found' error, try installing Bonjour.

Connect to your new web page from your favorite computer or cell phone using the IP address or the `{name}.local` name, and you can begin setting things up.  Continue with [Your first WSPR transmission](../first_transmission.md).

## Uninstall WsprryPi

Run the normal installer in uninstall mode:

```bash
curl -fsSL installwspr.aa0nt.net | sudo env ACTION=uninstall bash
```

Uninstall removes unchanged WsprryPi-owned application, service, configuration, and web files while retaining operator data and shared operating-system packages. By default, on Pi 5-family systems, it also removes the RP1 provider and runtime administration when the installer can prove that the installed identity is still the one WsprryPi owns. Foreign, modified, mixed, or unproven provider state is preserved, and the uninstall reports a failure instead of deleting it.

RP1-GPCLK-DKMS owns the provider installation receipt and absence checks. WsprryPi maintains separate application file ownership. Uninstall removes unchanged owned files and generated defaults while preserving existing or modified operator data, configured fleet records, shared packages, and `picotool`. Failed required cleanup stops the uninstall; it does not report provider removal without proof. See [RP1 installation and ownership](../Advanced_Operations/rp1_gpclk.md#installation-and-ownership).

## Additional Hardware

While the TAPR Hat is optional, an antenna is not. Choosing an antenna is beyond the scope of this documentation. The direct GPIO backend can use GPIO4 (header pin 7) or GPIO20 (header pin 38), but its square-wave output requires the filtering, DC blocking, and protection described in the [RF and Electrical Reference](../Advanced_Operations/rf_electrical.md). Do not connect an antenna directly to an unfiltered GPIO pin.

On Raspberry Pi 5-family systems, the WsprryPi installer installs and validates the compatible [RP1 GPCLK provider](../Advanced_Operations/rp1_gpclk.md) and route-management service. Fresh installation leaves both GPIO routes unselected and output disabled; an update may restore an explicitly saved `rp1-gpclk` route while staying idle. For a new selection, choose and apply GPIO4 or GPIO20 from **Setup > Transmitter** after installation. A route change is complete only after WsprryPi confirms the same requested, persisted, configured, and active route after startup. You may instead use Si5351 without selecting an RP1 route.

## Optional network diagnostic logging

The installer packages the separate unprivileged UDP logging worker with the application and UI. New installations leave export and listening disabled. Enabling it requires working journald access and enforceable memory/PID cgroup controllers. Read the local installation state in **Logs → Logging on this Pi** before configuring it. The [Logs guide](../User_Interface/Logs/index.md#receive-udp-logs-on-this-pi) covers explicit bind/peer setup, plaintext trust, forwarding, service removal, retained policies and journal storage pressure.

## Optional Wsprry Insights observations

Each participating Linux transmitter supplies its own observations, including a Pi managed from another host. With Pico receipt collection enabled, the same read-only socket exposes receipts from enrolled Picos. Committed Pi publications and Pico receipts share the local SQLite History store and survive a backend restart. Reading or forwarding a publication leaves it subject to the station’s retention policy.

For station account provisioning, enrollment, and retention limits, see [Forward station history](#forward-station-history). For local collection with an administrator-managed backend, see [Configure Wsprry Insights observations](../Command_Line_Operations/service_test_controls.md#configure-wsprry-insights-observations).

## SQLite source installations

The SQLite implementation installs `wsprrypi.service` (backend), `wsprrypi-web.service` (browser HTTP/WebSocket process), and independent `wsprrypi-maintenance.service` (backup/recovery worker). Apache/PHP continues to serve the existing UI and proxy URLs. The browser service is part of WsprryPi, not an Apache module. See [System Internals](../Internals/index.md) for paths and data flow.

Runtime installation needs SQLite 3.31 or newer (`libsqlite3-0`); source builds also need `libsqlite3-dev`. Recovery packaging includes its fixed helper and Python modules; operators do not install Go at runtime. `--no-web` omits the browser/Apache/PHP installation while retaining backend and maintenance operation.

The installer admits private application state, imports an existing INI once, and retains its original migration backup. Updates and uninstall preserve application generations, private identity/recovery assets, and backup jobs. An active maintenance job or an unavailable maintenance owner blocks replacement. Finish or recover the existing job before updating.

If a state transition is established or incomplete, a failed update retains the compatible new executable and prior recovery assets and withholds automatic service restart. Correct the reported error before rerunning the installer. If first state admission was interrupted, [resume its original operation](../Command_Line_Operations/saved_settings.md#resume-interrupted-initial-state-admission) first; the installer does not automatically resume an incomplete existing root. Do not replace it with an older INI-writing executable or remove private state to force initialization. The older version-specific rollback instructions do not apply after this transition.

These source instructions do not establish installed-service or Pi/RF qualification of an unpublished build. Use the intended release's installation instructions and qualification status when it is published.

## Forward station history

Use 64-bit Raspberry Pi OS Bookworm or Trixie with the distribution’s Python 3 and `python3-venv` for the Insights station package. Use the Linux transmitter installer and a compatible WsprryPi executable with the bare `--history-observation` option. Reserve 512 MiB for the queue plus a 1 GiB free-space floor on the station filesystem. The reader and forwarder run locally. The collector and PostgreSQL run on a separate host.

Budget a further 256 MiB for the protected local History database and its SQLite working files. The Pi and its enrolled Picos share this allocation. The Pi retains publications for seven days of trusted elapsed time when space permits. Under space pressure it expires the oldest publications first, including younger ones. [Initialize local History](../Command_Line_Operations/service_test_controls.md#initialize-local-history) before starting collection on a previously RAM-only station.

Open `config/history-station.json` in the WsprryPi checkout you will install. From a Wsprry Insights checkout containing the recorded revision, run the manifest’s `build` command exactly as shown. Compare the station artifact’s SHA-256 digest with `sha256` in that manifest. The same file identifies the compatible producer. Copy the station artifact to the Pi. Supply its absolute path during the first installation.

```sh
sudo env HISTORY_STATION_ARTIFACT=/root/wsprry-history-station-0.1.0.pyz \
  bash scripts/install.sh
sudo /opt/wsprry-history/bin/python -I -m wsprry_history.station_control status
```

When upgrading from the previous History reader, stop old capture and let the existing forwarder deliver every queued item to the previous collector. Verify the queue has drained and the collector has acknowledged the deliveries before switching the collector, station package, and producer. If the collector is offline, retain the queue and resume the drain when it returns. Supply the matching station archive when upgrading an enabled station.

A fresh station starts with forwarding off. Supplying the archive provisions the station accounts and services. The installer runs without a forwarding question. An ordinary WsprryPi rerun retains the saved choice, including an enabled station awaiting enrollment. Existing unattended installations can still use `--forward-station-history` and `--no-forward-station-history`. The station control reports enrollment, worker state, and the last recorded durable collector acknowledgment.

Follow [Enroll a station](https://github.com/WsprryPi/Wsprry-Insights/blob/main/docs/transmission.md#enroll-a-station) to configure the verified Pi identity, the collector endpoint, trust, and the credential. An attached Pico requires its own explicit assignment under that Pi. A collector outage leaves queued observations and both source checkpoints on the Pi. Use [Setup → Insights](../User_Interface/Setup/index.md#insights) to read station status, enable or disable forwarding, or move a station to a different collector. For unattended installation, use `--forward-station-history` to enable an enrolled station or `--no-forward-station-history` to stop forwarding and remove installer-managed activation. The queue, trust, credentials, and assignments remain available for later opt-in. An administrator-owned observation override stays in place on opt-out. The station services still stop.
