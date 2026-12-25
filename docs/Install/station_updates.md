# Station updates and recovery

Use this procedure for a Raspberry Pi OS station already managed by APT. For a script installation, start with [conversion prerequisites](index.md#before-conversion). Controller-only computers and Pico firmware use separate procedures.

## Ordinary updates

Review the proposed changes before accepting. APT may also offer operating system updates. No manual route release, driver download, or installer rerun is needed.

```bash
sudo apt update
apt policy wsprrypi-core rp1-gpclk-dkms
sudo apt upgrade
```

If the station must remain silent, disable transmission first. Save edits before maintenance. A driver change can suspend output and abandon an interrupted slot. After verification an enabled schedule can resume at the next eligible slot. The most recent accepted operator choice takes precedence, including disabling transmission or clearing a route. An unsaved draft is not applied. **Enable on Boot** is a separate preference.

Service enablement and running state are independent. An affected running service may restart even if disabled at boot. Stopped services remain stopped and masks remain in place. Check the intended service policy before changing it.

## Select an exact version

For RC.2.7 revision 7, use only the command matching the installed suite and profile. Check `cat /etc/os-release` and `apt-mark showhold` first. Stop on a conflict, unexpected removal, or downgrade. Keep all installed station packages at one version.

**Bookworm, full**

```bash
sudo apt install wsprrypi=4.0.0~rc.2.7-1+bookworm.7
```

**Bookworm, core only**

```bash
sudo apt install wsprrypi-core=4.0.0~rc.2.7-1+bookworm.7
```

**Trixie, full**

```bash
sudo apt install wsprrypi=4.0.0~rc.2.7-1+trixie.7
```

**Trixie, core only**

```bash
sudo apt install wsprrypi-core=4.0.0~rc.2.7-1+trixie.7
```

### Administrative channel selection

The RC uses WsprryPi `testing` alongside `main`. Stable excludes the RC. Development also includes development builds. These choices affect the project packages, not the operating system suite. Check the current source and candidate versions before requesting a subscription change.

```bash
cat /etc/apt/sources.list.d/wsprrypi.sources
apt policy wsprrypi-core
```

Keep channel administration separate from installation. Rerunning the installer does not switch subscriptions, release holds, change Insights enrollment, or force an older version. Never override a hold or a signature error to obtain a candidate.

## Interrupted updates

1. Keep transmission disabled while investigating. Allow APT and automatic recovery to finish. Check [Maintenance](../User_Interface/Maintenance/index.md#update-checker) and the journal. A configured package may still be waiting for a valid driver, a route, or a reboot.
2. If the installer stopped while preparing DKMS, resolve missing matching headers or compiler packages using the reported error. Rerun the same bootstrap after correcting the cause. Do not substitute headers for another kernel.
3. If dpkg reports interrupted configuration and no package manager is running, run `sudo dpkg --configure -a`. For a failed unpack, follow the reported repair instructions for the same reviewed packages. Stop if the proposed repair would remove the station. Do not delete locks, ownership records, or recovery files.
4. If the station requests a reboot, wait for package work to finish and arrange an administrator reboot. On a headless station, check the terminal notice, `/run/reboot-required`, and the service journal. Recovery retries at startup. Transient failures have a limited automatic retry period. After correcting the cause, use **Retry** when offered.
5. If route validation fails, keep the configured packages. In **Setup → Transmitter**, correct the selection, save it, and verify readiness. Explicitly re-enable transmission only after the correction is accepted and the RF path is safe.

```bash
sudo dpkg --audit
systemctl status wsprrypi wsprrypi-maintenance
sudo journalctl -b -u wsprrypi -u wsprrypi-apt-recovery
```

On a full installation also check `systemctl status wsprrypi-web`. If indexes expire, check UTC and refresh them. If fresh signed metadata is unavailable, wait for the maintainer. Keep signature and expiry checks enabled.

## Removal and reset

Disable transmission, finish recovery, and save an encrypted backup outside the station first. The following actions are alternatives. Removing only the `wsprrypi` metapackage leaves core and web installed. Avoid an automatic dependency sweep.

**Remove web only** and keep core installed and marked as manually selected.

```bash
sudo python3 -IB \
  /usr/local/lib/wsprrypi-apt/enrollment.py \
  remove-web
```

**Remove the station** when no managed RP1 runtime needs retirement.

```bash
sudo python3 -IB \
  /usr/local/lib/wsprrypi-apt/enrollment.py \
  remove-station
```

**For a managed RP1 runtime**, use the following procedure instead. If the provider will also be removed, first retain its matching client and requirements in a private directory. Keep this shell open.

```bash
owner=$(sudo mktemp -d /root/wsprrypi-owner.XXXXXXXX)
sudo cp \
  /usr/lib/wsprrypi/rp1_gpclk_dkms_install.py \
  /usr/lib/wsprrypi/rp1-provider-requirements.json \
  "${owner:?}/"
```

Run the coordinated station removal command. It retires the runtime before removing its station companion. If it fails, correct the reported condition and retry this same operation. Removing the provider package itself is a separate owner operation. Do not purge an owned provider directly.

```bash
sudo python3 -IB \
  /usr/local/lib/wsprrypi-apt/enrollment.py \
  remove-station --prepare-rp1
```

Only to remove the station-owned provider as well, run the retained client after successful station removal. Stop if the owner refuses. Leave independent installations to their original owner.

```bash
sudo python3 -I "${owner:?}/rp1_gpclk_dkms_install.py" remove --remove true
```

Removal preserves station data and enrollment. To purge remaining full-profile package configuration after removal, use `sudo apt purge wsprrypi wsprrypi-web wsprrypi-core`. For core only use `sudo apt purge wsprrypi-core`. Purging does not erase station records. Reinstall the matching profile to reuse retained state.

### Permanently erase a removed station

This offline operation is separate from the configuration reset in Maintenance. Use a trusted checkout matching the installation. Run the preview from the checkout root after station removal. Review every path before proceeding.

```bash
sudo python3 -IB scripts/station_factory_reset.py
```

**This deletes station data**, including verified pairing records and managed support bundles. Existing backups, exported files, recovery archives, unrelated files, and repository enrollment remain. Use a new private backup filename outside the station directories. Type `RESET WsprryPi` only after checking the preview.

```bash
sudo python3 -IB scripts/station_factory_reset.py --apply --backup /root/wsprrypi-before-reset.tar
```

An unknown file, changed identity, or unfinished transaction can block reset. Preserve the records and resolve ownership or recovery first.
