# WsprryPi

WsprryPi turns a Raspberry Pi into a low-power amateur radio transmitter for WSPR propagation experiments and slow Morse-code modes. Configure a station and transmission schedule in its web interface, then use reception reports to see where the signal was heard.

The Pi can generate RF through a GPIO clock output or use an external Si5351 clock generator. Fleet manages the settings and native schedules of other Pi and WsprryPico devices. Each device schedules and executes its own transmissions. Each output needs suitable RF filtering and a band and mode supported by that hardware.

## Start with one station

1. Read [About WsprryPi](About_Wsprry_Pi/index.md) to check Raspberry Pi model compatibility. Use [Output and Band Limits](Advanced_Operations/output.md) to choose an output for the intended band and mode. For an introduction to reception reports and the protocol, see [About WSPR](About_WSPR/index.md).
2. Check [What you need](requirements.md) and prepare the RF path for the selected output.
3. Choose how to operate the Pi.
   - **Web interface** — [Install WsprryPi](Install/index.md#fresh-install), then follow [Your first WSPR transmission](first_transmission.md) to configure and operate the station.
   - **CLI only** — Follow [Command-Line Quick Start](Command_Line_Operations/quick_start.md) to install the core packages and run WSPR over SSH or at the Pi console. No browser or separate controller is required.

For an existing APT station, see [Updates and recovery](Install/station_updates.md).

## Find a task on an installed station

| Task | Where to go |
| --- | --- |
| Change station settings | Choose the [device](User_Interface/Setup/index.md), then configure [WSPR](User_Interface/Setup/Signal_Setup/wspr.md), [CW](User_Interface/Setup/Signal_Setup/cw.md), or the [transmitter output](User_Interface/Setup/Transmitter/index.md). |
| Change when a station transmits | Open [Scheduling](User_Interface/Setup/Scheduling/index.md) to review, save, or enable the device’s schedule. |
| Start, monitor, or stop output | Open [Operation](User_Interface/Operations/index.md). Use [Spots](User_Interface/Spots/index.md) to check reception reports. |
| Investigate a problem | Check [Logs](User_Interface/Logs/index.md), then look up the symptom in [Configuration Troubleshooting](Advanced_Operations/configuration_troubleshooting.md) or [FAQ and Known Errors](FAQ/index.md). |
| Maintain or recover a station | Use [Maintenance](User_Interface/Maintenance/index.md) for a test tone, update checks, or repair. See [Backup and restore](User_Interface/Maintenance/backup_restore.md) for saved station data. |

## Other operating paths

To add an external Pico 2 W after installing the Pi, use [Add a WsprryPico](Install/pico.md). Begin with {ref}`standalone operation <start-with-standalone-operation>` to learn the Pico's local capabilities before using Fleet. Its companion [manual](https://wsprrypico.readthedocs.io/en/devel/) covers device setup and recovery.

Qualification depends on the backend, Raspberry Pi clock profile, band, and transmission mode. Check the [Band qualification](Advanced_Operations/output.md#band-qualification) table before choosing hardware or a mode for a band. See [GPIO Band Capabilities and Signal Quality](FAQ/why_12m_looks_noisy.md) for the measured GPIO findings.

:::{note}
The saved-settings, separate browser service, and backup/restore procedures apply to builds that support SQLite state. Check the installed executable's help for these commands, and follow the installation instructions for that version.
:::

## Slow Morse-code modes

WsprryPi also supports these slow Morse-code modes:

- QRSS: The name “QRSS” derives from the Q code “QRS”, a phrase Morse code operators send to indicate the transmitter needs to slow down. The extra “S” means slow way, way down.
- FSKCW: Frequency Shift Keying CW is a variant of QRSS. Instead of switching the carrier on and off, FSKCW keeps it active for the transmission and shifts the frequency downward during gaps between elements and characters.
- DFCW: Dual Frequency CW sends dots and dashes of equal duration. The dash uses a higher frequency than the dot.

To configure these modes, see [Configure WSPR and CW](User_Interface/Setup/Signal_Setup/index.md). For their direct command-line controls, see [CW Mode Options](Command_Line_Operations/cw_modes.md). [Scott Harden's AJ4VD website](https://swharden.com/blog/tags/#qrss) provides additional QRSS background and experiments.

```{toctree}
:maxdepth: 2
:caption: Start Here
:hidden:

About_Wsprry_Pi/index
requirements
Install/index
Install/station_updates
Install/beta7
Install/package_signing
first_transmission
```

```{toctree}
:maxdepth: 2
:caption: Station Settings and Controls
:hidden:

Web Interface and Setup <User_Interface/index>
Start, Monitor, and Stop Transmissions <User_Interface/Operations/index>
Reception Reports (Spots) <User_Interface/Spots/index>
Station Maintenance <User_Interface/Maintenance/index>
Command-Line Operation <Command_Line_Operations/index>
```

```{toctree}
:maxdepth: 2
:caption: Troubleshooting and Support
:hidden:

View Logs <User_Interface/Logs/index>
Advanced_Operations/configuration_troubleshooting
FAQ/index
Support/index
```

```{toctree}
:maxdepth: 1
:caption: Optional Setups
:hidden:

Install/controller
Install/pico
Install/linux_si5351
Install/macos_si5351
```

```{toctree}
:maxdepth: 2
:caption: Advanced and Reference
:hidden:

About_WSPR/index
Advanced_Operations/output
Advanced_Operations/index
Additional_Reading/validation_platform
Internals/index
Development/index
Additional_Reading/index
```
