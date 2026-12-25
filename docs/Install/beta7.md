# Development installation

Use [Install WsprryPi](index.md#developer-builds) to build packages from a local checkout. A bare devel installer command now enrolls a Raspberry Pi OS station in testing and converts an eligible installation. For ordinary updates use [APT](station_updates.md).

Review [hardware and band limits](../Advanced_Operations/output.md#band-qualification) before enabling output.

Development source uses one coordinated Pi/Pico control schema. A previously published Pico release is not automatically compatible with a later development schema. Use the [compatibility guidance](pico.md#compatible-software) for the selected source pair. The current development installer starts an upgraded Pi with **Transmit** off and preserves the saved schedule and boot preference. Review the local schedule under [Setup → Scheduling](../User_Interface/Setup/Scheduling/index.md), then turn on **Transmit** when ready. If the selected executable lacks idle upgrade support, select a compatible executable or build the current source. This development command follows `devel` supporting files and its available executable. A published executable can predate the current control schema; confirm the matched sources before use. For Pi RC.2 and its Pico RC.4 companion, use the [pinned RC.2 installation guide](rc2.md). A source build remains an explicit choice through `--binary-source build`; it builds current `devel` under the documented build-resource policy. Installation and firmware programming are separate operator actions.

If the installed SQLite state belongs to a previous Pi device ID, make an encrypted backup with the installed version before replacing it. The new ID requires a fresh installation and new pairings. Use the [backup and move procedure](../User_Interface/Maintenance/backup_restore.md) to restore portable settings.

## Pico USB firmware tools

The installer supplies the independent Pico USB maintenance tools. Use the [standalone Pico installation workflow](https://wsprrypico.readthedocs.io/en/devel/install.html) with its exclusive-access and recovery procedure. Firmware programming remains a separate deliberate action. See [Pico firmware over USB](../User_Interface/Setup/Transmitter/index.md#install-or-update-pico-firmware-over-usb).



## Startup and recovery after a failed update

Follow [Interrupted updates](station_updates.md#interrupted-updates). Never replace an APT executable with a downloaded binary.

## Testing scope and reports

Software integration and executable checks do not establish physical USB, GPIO, timing, spectral, or RF qualification. Keep transmission disabled during setup and review the selected hardware's operating limits.

Report reproducible problems through [GitHub issues](https://github.com/WsprryPi/WsprryPi/issues/new/choose). Include the installed build identity, selected backend, and relevant device identity. Use [Create and Share a Support Bundle](../User_Interface/Maintenance/support_bundle.md) to share diagnostic information privately.
