# WsprryPi 4.0 RC.2 installation

:::{warning}
Historical instructions for this release only. For RC.2.7 use [Install WsprryPi](index.md#before-conversion). On an APT station use [Updates and recovery](station_updates.md).
:::


Use this procedure to install or update WsprryPi on a Raspberry Pi. For a station with a Pico 2 W, the companion firmware is [WsprryPico RC.4 (`v1.0.0-rc.4`)](https://github.com/WsprryPi/WsprryPico/releases/tag/v1.0.0-rc.4). Installing Pico firmware is a separate step.

## Install or update

Run the command from the [WsprryPi RC.2 release](https://github.com/WsprryPi/WsprryPi/releases/tag/v4.0.0-rc.2) on the Pi:

```bash
curl -fsSL https://raw.githubusercontent.com/WsprryPi/WsprryPi/refs/heads/devel/scripts/install.sh | sudo env REPO_BRANCH=devel bash -s -- --binary-source release --release-tag v4.0.0-rc.2
```

`--release-tag v4.0.0-rc.2` pins the Pi executable. The installer selects the binary for the installed Raspberry Pi OS release (Bookworm or Trixie) and userspace architecture (ARMv6 or AArch64). The URL fetches the installer from `devel`, and `REPO_BRANCH=devel` selects that branch for supporting files. Rerunning the command installs the same executable version with the installer and supporting files available on `devel` at that time.

After an upgrade, **Transmit** starts off. The Pi retains its saved **Enable on Boot** preference. If the local transmitter needs initial setup, select **Review initial settings** to open [Setup](../User_Interface/Setup/index.md). Review the station settings. Valid edits save automatically after a short pause. Transmission stays off after the save.

For the earlier Pi RC.1 and Pico RC.3 pair, see the [historical RC.1 installation guide](rc1.md).
