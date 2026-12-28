# Install the RP1 GPCLK driver for Raspberry Pi 5

**Where does your radio signal come from?**

- **A GPIO pin on the Pi 5 or Compute Module 5** — The WsprryPi installer normally installs the driver on a new station. If it reported **RP1 installed**, restart the Pi when you can interrupt the station, then [check the driver](#check-driver).
- **An external Si5351 clock generator** — You can skip this page. The optional RP1 driver can stay installed and idle without interfering with the Si5351.
- **Not sure yet?** Finish setting up WsprryPi with **Transmit** off. You can leave the driver installed and decide later.

If you skipped driver setup or have an existing station without the driver, [install it separately](#manual-rp1). Normal APT updates keep the driver and its supporting files up to date. Restart the Pi after a driver update.

(check-driver)=
## 1. Check the driver

Keep **Transmit** off and the transmitter disconnected. After restarting, open a terminal on the Pi or reconnect over SSH and run:

```bash
sudo rp1-route status
```

Look for `"error": 0` and `"rebootRequired": false`. If you see `"rebootRequired": true`, restart the Pi and check again. If the command fails or the problem persists, leave **Transmit** off and [ask for help](#driver-help).

## 2. Choose the output pin

On a first installation, no pin is selected yet. Open **Setup → Transmitter** in WsprryPi. Select **GPIO** and match **Transmit Pin** to your wiring.

| GPIO number | Physical pin on the 40-pin header |
| --- | --- |
| GPIO4 | 7 |
| GPIO20 | 38 |

If **Active** already shows the correct pin, no change is needed. Otherwise, with the transmitter idle, select the pin and choose **Switch route**. Wait for **Active** to show the pin you chose. If it does not, leave **Transmit** off. See [Transmitter settings](../User_Interface/Setup/Transmitter/index.md#transmit-pin).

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

Wait for the installation to finish. If it reports an error, [ask for help](#driver-help) before restarting. When you can interrupt the station, restart the Pi to load the driver. This closes your SSH connection.

```bash
sudo reboot
```

After restarting, [check the driver](#check-driver) before selecting your pin.

(diagnostic-evidence)=
(qualification-cache-and-installed-commands)=
(driver-help)=
## Troubleshooting

If the installer stopped during RP1 setup, check the first error before trying again. To finish installing WsprryPi for Si5351 use, [run the installer with `--no-rp1`](../Install/index.md#fresh-install). This leaves any packages already installed in place.

If APT cannot find the driver or you are unsure whether it is installed, run:

```bash
apt-cache policy rp1-gpclk-dkms
```

- **Installed** shows the version on your Pi. If it shows a version number, [check that the driver loaded](#check-driver). `(none)` means it is not installed.
- **Candidate** shows the version APT would install. If it says `(none)` or no package appears, check that you [installed WsprryPi on this Pi](../Install/index.md#fresh-install) and that `sudo apt update` completed without errors.

If the driver is still unavailable, include the command output when asking for help.

### If you need help

Keep **Transmit** off. Copy the command that failed and its full output, including the first error. In **Maintenance**, [create a support bundle](../User_Interface/Maintenance/index.md) if the web interface is available. Include the error and the bundle when you ask the maintainer for help.
