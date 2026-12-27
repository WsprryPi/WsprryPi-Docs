# Development installation

Use [Install WsprryPi](index.md#developer-builds) to build packages from a local checkout. A bare devel installer command now enrolls a Raspberry Pi OS station in testing and converts an eligible installation. For ordinary updates use [APT](station_updates.md).

Review [hardware and band limits](../Advanced_Operations/output.md#band-qualification) before enabling output.

Development source uses one coordinated Pi/Pico control schema. A previously published Pico release is not automatically compatible with a later development schema. Use the [compatibility guidance](pico.md#compatible-software) for the selected source pair. Review the conversion and startup rules in [Install or update](index.md). A local package build leaves the installed node unchanged. Firmware programming is separate.

If the installed SQLite state belongs to a previous Pi device ID, make an encrypted backup with the installed version before replacing it. The new ID requires a fresh installation and new pairings. Use the [backup and move procedure](../User_Interface/Maintenance/backup_restore.md) to restore portable settings.

## Pico USB firmware tools

The installer supplies the independent Pico USB maintenance tools. Use the [standalone Pico installation workflow](https://wsprrypico.readthedocs.io/en/devel/install.html) with its exclusive-access and recovery procedure. Firmware programming remains a separate deliberate action. See [Pico firmware over USB](../User_Interface/Setup/Transmitter/index.md#install-or-update-pico-firmware-over-usb).



## Startup and recovery after a failed update

Follow [Interrupted updates](station_updates.md#interrupted-updates). Never replace an APT executable with a downloaded binary.

## Testing scope and reports

Software integration and executable checks do not establish physical USB, GPIO, timing, spectral, or RF qualification. Keep transmission disabled during setup and review the selected hardware's operating limits.

Report reproducible problems through [GitHub issues](https://github.com/WsprryPi/WsprryPi/issues/new/choose). Include the installed build identity, selected backend, and relevant device identity. Use [Create and Share a Support Bundle](../User_Interface/Maintenance/support_bundle.md) to share diagnostic information privately.
