(install-the-rp1-gpclk-driver-for-raspberry-pi-5)=
# Raspberry Pi 5 GPIO Output (RP1 GPCLK)

## Do I need RP1 GPCLK?

- **GPIO output on a Raspberry Pi 5 or Compute Module 5** — Yes. The WsprryPi installer normally installs the driver on a new station.
- **An external Si5351 clock generator** — You can skip this page. The optional RP1 driver can stay installed and idle without interfering with the Si5351.
- **Not sure yet?** You can leave the driver installed. Check your wiring before choosing an output to finish initial setup.

## After installation

**Stop if WsprryPi manages your RP1 driver or ownership is uncertain.** Do not upgrade either package, remove admission hooks, or run the installer. Keep the existing client, driver, receipts, and recovery tools together. A managed retirement procedure exists, but it has not been qualified for existing production stations. Contact the maintainer before attempting migration.

If the installer reported **RP1 installed**, restart the Pi before using GPIO output.

```bash
sudo reboot
```

If you skipped driver setup or have an existing station without the driver, [install it separately](#manual-rp1). On stations with a standalone driver, normal APT updates keep the driver and its supporting files up to date. Restart the Pi after a driver update.

(check-driver)=
## Check the driver

After restarting the Pi, open WsprryPi and go to **Setup → Transmitter**.

Under **RF Output Path**, look for **RP1 driver installed and operational.** You can check this before choosing a GPIO pin. If the check is deferred, WsprryPi will check again when the transmitter is idle. If you see a warning or have no web interface, see [Troubleshooting](#troubleshooting).

<span id="choose-the-output-pin"></span>
On a new station, you may also see **No GPIO output pin is active.** For GPIO output, open **Select a pin…** under **Transmit Pin** and choose **GPIO4** or **GPIO20** to match your [wiring](../User_Interface/Setup/Transmitter/index.md#transmit-pin). Once the station settings are complete, WsprryPi saves them automatically and activates the selected pin with **Transmit** off.

(manual-rp1)=
(installation-and-ownership)=
## Install the driver separately

Use these commands if you chose `--no-rp1` during [installation](../Install/index.md#fresh-install) or have an existing station without the driver. If the driver is already installed, [check that it loaded](#check-driver). On Raspberry Pi OS Bookworm, GPIO output requires the 64-bit edition. On Trixie it requires a supported 64-bit kernel.

Keep **Transmit** off and the transmitter disconnected. Open a Bash terminal on the Pi or connect over SSH. Paste the entire block. It updates the package list and selects the supporting files for your Pi automatically.

```bash
sudo apt update && (
    headers=()
    tools=(dkms make gcc-aarch64-linux-gnu device-tree-compiler)
    suffix=
    if [ "$(dpkg --print-architecture)" = armhf ] &&
       dpkg --print-foreign-architectures | grep -qx arm64; then
        suffix=:arm64
    fi
    for dir in /lib/modules/*+rpt-rpi-{2712,v8}; do
        [ -d "$dir" ] || continue
        headers+=("linux-headers-${dir##*/}$suffix"
                  "linux-headers-rpi-${dir##*-}$suffix")
    done
    [ "${#headers[@]}" -gt 0 ] || { echo "No supported kernel found."; exit 1; }
    sudo apt-get --no-remove install "${headers[@]}" "${tools[@]}" &&
    sudo apt-get --no-remove install rp1-gpclk-dkms
)
```

The first install command prepares your Pi. The second installs the driver. Review each package list when prompted. If you see unexpected changes, answer **N** to cancel. Otherwise, confirm the installation.

Wait for the installation to finish. If it reports an error, [ask for help](#driver-help) before restarting. After a successful installation, [restart the Pi](#after-installation) and [check the driver](#check-driver).

(diagnostic-evidence)=
(qualification-cache-and-installed-commands)=
(driver-help)=
## Troubleshooting

### Check the driver from a terminal

If WsprryPi reports a driver problem or you use a core-only installation, open a terminal on the Pi or connect over SSH and run:

```bash
sudo rp1-route status
```

Look for `"error": 0` and `"rebootRequired": false`. If you see `"rebootRequired": true`, restart the Pi and check again. If the command fails or the problem persists, leave **Transmit** off and [ask for help](#if-you-need-help).

### Check the installation

If the installer stopped during RP1 setup, check the first error before trying again. To finish installing WsprryPi for Si5351 use, [run the installer with `--no-rp1`](../Install/index.md#fresh-install). This leaves any packages already installed in place.

If APT cannot find the driver or you are unsure whether it is installed, run:

```bash
apt-cache policy rp1-gpclk-dkms
```

- **Installed** shows the version on your Pi. If it shows a version number, [check the driver from a terminal](#check-the-driver-from-a-terminal). `(none)` means it is not installed.
- **Candidate** shows the version APT would install. If it says `(none)` or no package appears, check that you [installed WsprryPi on this Pi](../Install/index.md#fresh-install) and that `sudo apt update` completed without errors.

If the driver is still unavailable, include the command output when asking for help.

### If you need help

Keep **Transmit** off. Copy the command that failed and its full output, including the first error. In **Maintenance**, [create a support bundle](../User_Interface/Maintenance/index.md) if the web interface is available. Include the error and the bundle when you ask the maintainer for help.
