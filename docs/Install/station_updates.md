# Node updates and recovery

**Stop before any command if RP1 is managed or ownership is uncertain.** Do not upgrade either package, remove admission hooks, or run the installer. Leave the existing client, driver, and recovery tools installed. Preserve the hooks, receipts, and ownership records. A managed retirement procedure exists, but it has not been qualified for existing production stations. Contact the maintainer before attempting migration.

## Ordinary updates

If you installed by script or still use the RC.2.7 repository, follow [Move an existing installation](index.md#move-an-existing-installation-to-the-new-apt-packages) once before ordinary upgrades.

For an enrolled node that has completed the transition, turn off **Transmit enabled** before maintenance if silence is required. Services may restart and saved schedules can resume. Review proposed package changes before accepting.

```bash
sudo apt update && sudo apt upgrade
```

### Switch to Chrony

Both station profiles require Chrony. If `apt upgrade` keeps WsprryPi back because switching to Chrony requires removing `systemd-timesyncd`, check which station packages are installed with `apt policy wsprrypi wsprrypi-web wsprrypi-core`. Choose the first matching command below.

- If `wsprrypi` is installed, run `sudo apt install wsprrypi`.
- If only `wsprrypi-web` and `wsprrypi-core` are installed, run `sudo apt install wsprrypi-web`.
- For a core-only node, run `sudo apt install wsprrypi-core`.

These commands run directly through APT without the installer’s removal checks. Review the proposed changes before confirming. Accept removal of `systemd-timesyncd` only if APT installs Chrony in the same transaction. If APT proposes removing anything else, decline and ask the administrator to review the conflict.

{ref}`Verify Chrony synchronization <configure-and-verify-chrony>` before resuming transmission.

## Select an exact version

Check the installed suite, profile, `apt-mark showhold`, and `apt policy wsprrypi-core wsprrypi-web wsprrypi`. Use only an available matching version across the installed node packages. Stop on unexpected removals, a downgrade, or conflicting holds.

### Administrative channel selection

Stable uses `main node`, testing uses `main testing node node-testing`, and development uses `main testing development node node-testing node-development`. Stable excludes the RC. Development also includes development builds. These choices affect the project packages, not the operating system suite. Check the current source and candidate versions before requesting a subscription change.

```bash
cat /etc/apt/sources.list.d/wsprrypi.sources
apt policy wsprrypi-core
```

Keep channel administration separate from installation. Rerunning the installer does not switch subscriptions, release holds, change Insights enrollment, or force an older version. Never override a hold or a signature error to obtain a candidate.

## Interrupted updates

Keep output off. Wait for package work to finish. Inspect `sudo dpkg --audit`, `systemctl status wsprrypi`, and `sudo journalctl -b -u wsprrypi`. Check `wsprrypi-web` on full nodes. Resolve reported conflicts before retrying. If dpkg requests it and ownership is clear, run `sudo dpkg --configure -a`. For expired indexes, check UTC and refresh signed metadata. Keep signature checks enabled. Preserve all recovery files.

## Removal and reset

Disable transmission, finish recovery, and save an encrypted backup off the node first. Review the simulated removal with `apt -s remove wsprrypi wsprrypi-web wsprrypi-core` for a full node or `apt -s remove wsprrypi-core` for core only. Stop on unrelated removals. To proceed, run the reviewed command with sudo and omit `-s`. Removing the metapackage alone leaves the application installed.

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
