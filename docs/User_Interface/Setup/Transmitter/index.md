# Transmitter Configuration Tab

Choose **Device** beside the tabs first. **This Pi** retains the local backend settings below. A saved Pico exposes its supported independent Si5351, amplifier timing, filter, and GPIO-drive resources with explicit reads and saves. Its complete engine/pin/GPS plan is under **Device I/O**; **Edit RF engine and pins** takes you there. Selection never changes an output backend.

A paired Pi uses the same tabs with its own explicit **Read saved settings** and **Save this Pi’s settings** controls. Read its settings and verify its identity before editing output, calibration, or band GPIO values. The selected Pi’s draft stays separate from local autosave. A Pico attached to a managed Pi uses that Pi’s existing connection automatically; selecting it does not switch this controller’s output. See [Choose and edit a device](../index.md#choose-and-edit-a-device) for saved-result recovery and retained drafts.

Open **Setup → Transmitter**. For a local output, choose **This Pi** under **Device**.

Use the **RF Output Path** switch to choose between GPIO and Si5351. The switch shows GPIO on the left and Si5351 on the right; switch it off for GPIO or on for Si5351. The same RF Output panel then shows only the settings for that hardware. On wide screens, those controls share one row. On smaller screens, they wrap or stack without changing their order.

![This Pi selected on the Transmitter tab, with GPIO selected for RF Output Path and the local GPIO controls visible](transmitter.jpg)

- **GPIO** - Available on earlier Raspberry Pi models and on Pi 5 when the independently installed RP1 GPCLK driver and selected route are eligible.
- **Si5351** - If detected, the Si5351 may be used on any supported Raspberry Pi.


## Confirm a Raspberry Pi after an SD card move

When an SD card or a copy of it boots on a different Raspberry Pi, WsprryPi compares the board’s hardware serial number with the last confirmed serial number. Even a replacement of the same model triggers **Different Raspberry Pi detected**. Transmission stays blocked while **Setup** remains available. The saved settings stay intact until confirmation.

1. Open **Setup** on the Pi that now holds the card. Under **Review transmitter settings**, check the station identity and the wiring for the transmitter and other GPIO devices. The displayed settings are a draft.
2. Under **Operation → Transmit Backend**, choose the output connected to this board. For a Pi 5, review the proposed **Raspberry Pi 5 GPIO (RP1)** selection. On a Pi 4, replace an RP1 choice marked **(saved, unavailable)** with **Raspberry Pi GPIO**. For either board, select **Si5351** if that is the attached transmitter.
3. For GPIO, check that **Transmit Pin** matches the wiring. For Si5351, check the I2C adapter and address. If the output is unavailable, [resolve the hardware problem](../../../Advanced_Operations/configuration_troubleshooting.md#different-raspberry-pi-detected) before saving.
4. Select **Confirm board and save**. A successful save records this board, keeps **Transmit** off, and sets **Enable on Boot** to **Never**.

When normal Setup returns, verify the output under **Setup → Transmitter**. On a Pi 5, check the active RP1 route before enabling GPIO transmission. Enable transmission separately when the station is ready. Review **Enable on Boot** if the station should resume automatically after future restarts.

An ordinary reboot on the confirmed board keeps that confirmation. Moving the card back to the original Pi after confirming another board requires confirmation again.

## Recover saved settings

If saved transmitter settings prevent startup, **Setup** shows **Recover saved settings**. Transmission controls remain unavailable until startup is verified. The displayed values are an unconfirmed draft. Opening the page or editing a field does not save anything.

Correct the reported values, then choose **Save corrected settings**. Review the station, output, and enable-on-boot settings before saving. After a valid save, normal startup resumes using the saved enable-on-boot policy.

- **Repair missing settings** keeps compatible saved values and fills missing settings from the installed defaults. On a Pi 5 with RP1 support, this preserves the saved onboard pin (GPIO4 or GPIO20) or an explicit Si5351 selection.
- **Restore default settings** opens a separate **Confirm restore defaults** button. Confirming replaces the saved settings and unsaved recovery edits with the installed defaults. On a Pi 5 with RP1 support, the saved output becomes onboard RP1 on GPIO4 with **Transmit** off.

Recovery remains restricted to eligible local-network clients even when **Network Safety** is saved as Off. Saving retains that preference. Recovery access does not enable the other protected management controls while it is Off.

If a save result is unconfirmed, keep the page open and use **Check saved result**. Further changes remain drafts while that result is unresolved. A successful startup alone does not confirm the save receipt. If you edited more values while waiting, returning to ordinary Setup requires explicitly discarding those later edits. Reloading or leaving the page loses unsaved drafts.

**Read-only recovery** means saved history or startup could not be verified. Save, Repair, and Restore defaults are unavailable; Restore defaults cannot erase that history. Preserve the saved files and resolve the reported startup or storage problem before attempting another change.

If **Setup** shows **Transmitter output is blocked**, startup could not verify the transmitter output. Open **View startup messages in Logs** to see the reported fault. Station settings are read-only during this hold.

## GPIO

GPIO-based transmissions are the typical method most people think of when they think of WsprryPi.  It uses a GPIO Pin attached to a clock generator on the Pi to transmit WSPR tones.

On Pi 5-family systems, a fresh installation supplies and validates the RP1 GPCLK provider and establishes neutral administration with no route selected. An update can restore an explicitly saved `rp1-gpclk` GPIO4 or GPIO20 route after neutral activation, with transmission disabled. A retained GPIO pin for another backend is not route consent. Installation alone does not qualify either route or authorize transmission.

GPIO qualification depends on the processor clock profile, band, and mode. Check the [band qualification table and numbered notes](../../../Advanced_Operations/output.md#band-qualification). Unqualified combinations are blocked by default in scheduled operation and Test Tone; an experimental override cannot enable an Unavailable plan. Si5351 has its own qualification. See [GPIO Band Capabilities and Signal Quality](../../../FAQ/why_12m_looks_noisy.md) for the retained signal-quality evidence.

The output controls select the transmit pin and drive; frequency calibration is described [below](#gpio-frequency-correction-feedback).

### Transmit Pin

On a new Pi 5 station, select **GPIO** under **RF Output Path**. Keep **Transmit** off and match **Transmit Pin** to your wiring.

| GPIO number | Physical pin on the 40-pin header |
| --- | --- |
| GPIO4 | 7 |
| GPIO20 | 38 |

On Pi 5, **Requested** shows your choice and **Active** shows the pin currently in use. A fresh installation starts with no active pin. If **Active** already matches your wiring, no change is needed.

Selecting a pin or **None** creates a draft. When the transmitter is idle, choose **Switch route** to apply a pin selection or **Remove route** to apply **None**. Choose **Cancel** to discard the draft. Keep **Transmit** off until **Active** shows the pin you wired.

The selected pin is reserved by the GPIO backend even when transmission is disabled, because WsprryPi must retain ownership of the configured RF path for startup and safe-state handling.

On the same confirmed Pi 5 with RP1 support, the first validated startup after an upgrade keeps the saved GPIO4 or GPIO20 selection and the saved **Transmit** setting when it converts an older `gpio` backend to `rp1-gpclk`. For example, a station configured for GPIO20 with transmission off comes back with GPIO20 selected and transmission still off.

Switching and removal happen in the current boot and do not require a reboot. The status dialog remains visible through the brief controller disconnect and checks the result without repeating the operation. If WsprryPi was running, successful removal brings it back online and idle. A service that was already stopped or administrator-masked remains stopped or masked.

The panel distinguishes checking, plan ready, switching, restoring, route selected, removing, route removed, service stopped, restoration failed, and recovery-required states. Transmission remains disabled during an unresolved transaction. **Recover to no route** is an exceptional fail-closed action: it leaves WsprryPi stopped and the controller inhibited for investigation. Use **Remove route** for normal removal. For driver problems, see [Raspberry Pi 5 GPIO Output (RP1 GPCLK)](../../../Advanced_Operations/rp1_gpclk.md#troubleshooting).

WsprryPi permits RP1 transmission only when the route and eligibility evidence agree exactly.

The other pin remains available on the **Device I/O** tab. Selecting the Si5351 backend releases both GPIO4 and GPIO20 for ordinary GPIO roles; the retained GPIO transmit-pin value is ignored while Si5351 is selected.

If an existing configuration assigns the selected RF pin to an enabled ordinary GPIO role, both controls remain visible and are marked invalid until one assignment is changed or disabled. Invalid edits are not saved.

### GPIO Power Level

Use the **Legacy GPIO power level** slider to select a pad drive code. The dashboard displays its nominal current for the detected Raspberry Pi. When the Pi identity is unavailable, the slider shows the code and reports that nominal drive is unavailable.

| <span class="no-break">Code</span> | Pi 1, Pi 2, Pi 3, Zero, and Zero 2 W | Pi 4, Pi 400, and Compute Module 4 |
| ---: | ---: | ---: |
| 0 | 2 mA | 1 mA |
| 1 | 4 mA | 2 mA |
| 2 | 6 mA | 3 mA |
| 3 | 8 mA | 4 mA |
| 4 | 10 mA | 5 mA |
| 5 | 12 mA | 6 mA |
| 6 | 14 mA | 7 mA |
| 7 | 16 mA | 8 mA |

The code keeps its stored value on every legacy Pi. Supported RP1 routes use a separate **RP1 GPIO drive strength** control with nominal settings of **2, 4, 8, or 12 mA**. Reported WSPR dBm is set independently. [Raspberry Pi GPIO pad drive settings](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio-pads-control)

See [Measured bare-GPIO power](../../../Advanced_Operations/output.md#measured-bare-gpio-power) for GPIO20 and GPIO4 measurements on four Raspberry Pi models. Measure RF power in the complete filtered and loaded RF path.

## Si5351

The Si5351 is selectable on all supported Pi models. Discovery establishes register communication only. Unchecked or failed discovery leaves presence unconfirmed; a completed scan with no compatible response is a different result. Neither a responding address nor successful initialization proves RF readiness under every operating condition.

### I2C adapter

Select an adapter exposed by Linux with a corresponding I2C device. A USB entry retains its stable identity and shows the current `/dev/i2c-N` node. MCP2221A requires this stable selection. Generic numeric-bus settings remain available for other adapters. An unavailable or ambiguous saved identity stays visible and blocks use; WsprryPi never selects an arbitrary identical adapter. Reload after reconnecting to refresh the resolved node.

Serial identity includes VID/PID. Without a serial, selection is tied to the host's USB topology; moving the adapter may require explicit reselection. The [Linux USB I2C setup](../../../Install/linux_si5351.md) covers the reference hardware, permissions, capability checks, and recovery limits. Listing confirms metadata presence only, not access, wiring, or physical qualification.

### I2C Address

Selecting Si5351 or loading it as the active backend requests fresh inventory after the saved bus/address is populated. Stable-identity selection probes only the selected address. If the selected address does not respond, choose the board's fitted address under **I2C Address** to check it. The control remains editable after a failed check; a single-address result does not describe the whole range. Valid address changes use the form's normal autosave. For a generic numeric bus, WsprryPi checks only `0x60` through `0x6F`. Ordinary configuration and status reads use cached observations; they do not scan an inactive Si5351 merely to fill the form.

The scan has a two-second deadline plus at most 25 ms of cleanup attempts. Unchecked, checking, busy, timeout/error, and confirmed no compatible response are distinct states. Busy or failed discovery keeps the saved address visible as **unconfirmed**; timeout does not mean missing hardware. A completed scan that does not find the saved address requires an explicit detected selection.

Wait for an outstanding worker to exit before retrying a busy scan. After a communication failure, correct the reported bus, wiring, power, or permissions problem, then select the bus again or reload to request another bounded scan. Saving a newly selected bus/address independently validates it on the server; the browser's cached list is not authority to use it.

The standard Si5351 address is `0x60`; some boards support `0x61`, and compatible devices or clones may use another address in the supported range. The Si5351 does not provide a definitive silicon-identification register, so a listed address means that a register-compatible device responded. Verify the attached hardware before transmitting.

### Reference Frequency

You must configure the reference frequency installed on the clock-generator board. QRP Labs synthesizer kits are supplied with a 27 MHz crystal and support optional TCXO configurations; Adafruit breakout boards use a 25 MHz crystal. Si5351 output on 2 m works with either a 25 MHz or a 27 MHz reference.

### Reference Source

Choose **External clock / TCXO** for a module driven by an active reference. This is the default and preserves existing behavior. Choose **Passive crystal** only when a crystal is connected across the Si5351 XA/XB pins.

When **Passive crystal** is selected, the **Crystal Load Capacitance** menu appears with 6, 8, and 10 pF choices. Select the value specified for the installed crystal; 10 pF is the default. The menu is hidden and its value is not programmed when **External clock / TCXO** is selected.

### Si 5351 Power Level

**Power Level** selects nominal drive on the configured **TX Output**. The saved levels **1, 2, 3, and 4** correspond to **2, 4, 6, and 8 mA**, respectively. Measure RF power in the complete filtered and loaded path. WSPR reported dBm is set independently.

### Readiness and recovery

Initialization waits for the device's initialization status before ordinary programming. A later PLL/reference readiness fault or transport error during execution ends that work and attempts output inhibition. Read the reported phase and cleanup result: an I2C failure is different from a valid non-ready status. Failed disable/readback leaves output uncertain and further output inhibited.

Keep transmission disabled, resolve the reported hardware or configuration problem and establish exclusive ownership before recovery. Use the existing stop/quiescence workflow; startup-inhibited processes require a service restart after repair. Verify the resulting status before deliberately starting new work. Recovery does not automatically resume the interrupted transmission. Startup attempts to inhibit all Si5351 outputs; accepted writes or register readback are not a measured RF-off guarantee.

CW fades switch the selected output on and off at its retained full drive. They approximate an envelope by duty cycle; they do not vary analog amplitude. See [CW envelope control](../../../Command_Line_Operations/cw_modes.md#envelope-control) for slice/deadline limits and measurement boundaries.

## GPIO frequency correction feedback

**Frequency calibration** provides **System clock estimate**, **Residual PPM**, and **Fallback PPM**. To see the resulting correction, open **Operation** and find **GPIO frequency correction**. **Correction ready** shows what a transmission prepared now would use. During transmission, **Correction in use** shows the value held for that transmission. **Latest estimate** appears alongside it only when both values are available and differ at the displayed precision of three decimal places in ppm.

The displayed value is the additional GPIO correction. WsprryPi applies chipset compensation separately. A previously qualified host estimate can remain usable for a limited time while the current estimate is converging or unavailable. See [Transmission Timing and Calibration](../../../Advanced_Operations/timing_calibration.md) for the qualification limits and how residual and fallback settings affect the correction.

On Pi 1–4, **System clock estimate** uses Chrony's OS-level estimate of the shared board oscillator. GPS/PPS is optional and is configured in Linux/GPS services and Chrony; WsprryPi does not capture PPS directly on these hosts. Network time sources can also supply Chrony. See {ref}`Pi 1–4 host-frequency calibration <pi1-4-host-frequency-calibration>`.

On Pi 5 with the RP1 GPIO backend, **Direct PPS calibration** can replace the host estimate with an RF-clock measurement against an existing GPS PPS input on GPIO17. It is opt-in and requires a qualified reference and current local Chrony synchronization. Allow at least 30 seconds to settle. Acquisition and reference errors select **Fallback PPM**; accepted jobs retain their original correction. Review an existing residual when changing calibration sources. See {ref}`Transmission Timing and Calibration <direct-pps-calibration-on-pi-5>` for prerequisites, source ownership, uncertainty, and loss behavior. The {ref}`RP1 frequency-calibration results <direct-pps-rp1-results>` show measured host-estimate and direct PPS errors in both Hz and PPM.


## Add a Pico and manage outputs

Open **Setup → Fleet** to save a management profile, then choose that device under **Device**. Profiles never select this Pi’s RF backend or dispatch work. See [Fleet setup](../index.md#pi-and-pico-fleet-setup) for management connections and [Add a Pico](../../../Install/pico.md) for USB and network connection requirements.

(before-selecting-the-host-output)=
### Before selecting the host output

Choose a native Pi backend only for RF produced by this Pi. A Pico produces RF under its own native schedule, configured through its independent management connection.

(known-and-nearby-devices)=
### Known and nearby devices

Names and discovery hints are not identity. Confirm the full device ID and explicit connection before saving a profile. Management-only USB discovery uses interface 4 directly. Consumer Wi-Fi uses encrypted password authentication; Engineering HTTPS retains certificate/name verification.

### Install or update Pico firmware over USB

Use the independent [Pico installation workflow](https://wsprrypico.readthedocs.io/en/devel/install.html) for the exact attached device. Stop the device’s schedules before an update, retain recovery assets, and follow the installer’s exclusive-access checks. A saved management profile alone does not authorize maintenance.

#### Upgrade from RC3 to RC4

Disable both saved schedules, confirm the Pico is idle, and leave it connected by USB in normal operating mode. On the connected Mac or Linux host, run this command in Bash as your ordinary user to install RC4 and preserve saved settings.

```bash
set -o pipefail
curl -fsSL \
  --connect-timeout 10 --max-time 60 --max-filesize 1048576 \
  https://raw.githubusercontent.com/WsprryPi/WsprryPico/devel/scripts/install_usb.sh \
  | bash -s -- upgrade --board pico2_w --version 1.0.0-rc.4 \
      --initialize-history-storage --yes
```

Use `--initialize-history-storage` once, on the first upgrade from the legacy RC3 flash layout. It initializes the new 8 KiB History region. If the Pico already uses the current layout, including after a development firmware upgrade, omit `--initialize-history-storage` and keep `--yes`. The installer checks the installed layout and preserves existing History on subsequent upgrades.

### Pico status and recovery

In the selected Pico settings, use **Read device status** for a current native execution observation. **Stop native schedules** disables both saved schedules and confirms inactive, unowned output when successful. If stop is unconfirmed, use **Read stop status** before another deliberate action. A disconnect does not prove output-off. Use local USB Console recovery when management is unavailable. Settings drafts remain separate from stop and status.

### Pico standalone settings and Wi-Fi

Choose a saved Pico in the shared **Device** selector beside the Setup tabs. Fleet's **Manage settings** is a shortcut to that same selection. Open **Signal Setup** for station progress, **Scheduling** for WSPR recurrence, gray-line, and combined standalone settings, or **Device I/O** for connections. The **Pico settings** section identifies the device being edited. Confirm its full device ID and the saved **Device / boot** observations before saving. Management does not select this Pi’s output connection. A controller without a local transmitter can also manage Pico settings. These controls manage settings saved on the selected Pico for its own standalone application. They are separate from this Pi's settings, prepared jobs, output assignments, and saved connection profiles. A USB connection uses the Pico's paired USB management channel automatically. For network management, Engineering HTTPS uses the configured Network (TLS) credentials; supported consumer Wi-Fi or setup Wi-Fi uses an explicit login. A saved profile alone does not provide that login.

For direct field operation, the Pico’s **Wi-Fi/Host → Field access** setting keeps its protected AP available across restarts. Join that AP with the effective Pico control password, then authenticate in its browser page. With no usable higher-priority time source, the authenticated AP browser automatically supplies its device clock. **Using browser time** applies to a phone, tablet, or laptop. Keep the page active for refresh; holdover is limited to one hour, independently of NTP timeout settings. Estimated UTC uncertainty remains visible and does not impose an additional first-party transmission cutoff. Restart requires fresh time. These direct Pico controls do not transfer RF ownership to WsprryPi. See the [Pico field-access instructions](https://wsprrypico.readthedocs.io/en/devel/connect.html#field-access-without-internet).

Reads preserve current jobs and RF ownership. Each Pico checks whether a requested change is safe and can refuse changes while its own work is pending, owned, active, or unresolved. Resolve the stated condition on that Pico before saving. Leave **Enable Pico WSPR recurrence** cleared until you intend Pico to transmit autonomously and its clock and RF path are ready.

Managing another saved Pico keeps each device's entries on this page. Returning to the same saved profile requires fresh readback before another save. A changed or replaced profile keeps its old draft separate. Accepted requests remain listed under **Earlier settings requests** with their original device, even after the editor changes. Open **Retained drafts** to review entries from an inactive or replaced profile without restoring its connection or saving anything. Password contents are not displayed; enter them again in a current editor if needed. Keep the page open to retain unsaved entries.

In **Signal Setup**, use **Save station progress** under **Standalone station defaults** for independent station-field saves and separate application. **Complete station save** provides the complete three-field alternative. In **Device I/O**, open **RF output, GPS, and pins** for hardware settings; USB name and Wi-Fi have their own controls there. Management prerequisites appear before the editors; resolve the stated prerequisite before reading or saving settings.

#### Load and save settings

1. Confirm the selected Pico and its **Device / boot** observation. In **Scheduling**, open **Standalone schedules and combined settings**, then choose **Load saved Pico settings**. A normal load replaces the form's draft and clears any entered password. Status polling preserves the draft.
2. Edit the required fields. **WSPR power metadata (dBm)** is the reported WSPR power, not an RF output-drive control. **Time server** accepts an IPv4 address or a hostname supported by the Pico firmware.
3. Choose **Save combined settings** and read the result below the controls. Saving applies the changed settings together. An unchanged form reports that no settings changed and performs no save.

This combined form supports network management and firmware without the separate editors. Use station progress in Signal Setup and USB name/Wi-Fi in Device I/O for those scoped tasks. **Save combined settings** can change station, Wi-Fi, expiry, and WSPR recurrence as well as schedule entries.

Ordinary saves preserve settings outside this form, including Pico pin assignments and advanced frequency-policy settings. WsprryPi preserves supported saved settings. If the firmware or saved settings cannot be handled safely, it refuses the operation and keeps the draft. Use compatible firmware or Pico's supported configuration workflow; repeated saves do not bypass the refusal. If feedback says Pico setup owns the station or Wi-Fi values, change them through Pico setup.

Reset individual values explicitly. For example, set **Schedule expiry (UTC epoch seconds)** to `0` to remove expiry, or clear **Enable Pico WSPR recurrence** and choose **Save combined settings** to disable WSPR recurrence. The form has no whole-configuration reset or replacement control, and does not edit pins or advanced frequency-policy settings.

#### Schedules and passwords

In **WSPR schedule periods and phases (seconds)**, enter one period and phase per line, separated by a space, such as `120 0`. Use up to eight nonoverlapping schedules. The period must divide 86400 seconds (one day), and both values must be multiples of 120 seconds; the phase must be smaller than the period. An enabled standalone schedule requires at least one entry.

**Save schedules only** changes the saved schedule entries while preserving other saved settings and all unrelated form drafts, including an entered password. It does not apply a draft enable/disable checkbox or expiry change; use **Save combined settings** for those changes.

For an already configured Pico, leave **New Wi-Fi password** blank to preserve the saved credential. A blank entry does not erase it, and Pico never returns the saved password to the form. Enter a new password only when changing it; complete the credentials explicitly when configuring Pico for the first time. A confirmed **Save combined settings** clears the password entry. A failed or unconfirmed save, or **Save schedules only**, keeps it. Keep this draft page open during recovery; browser reload or navigation does not preserve the draft.

#### Saved changes and restart feedback

A confirmed save means Pico accepted the settings. Station and schedule changes can apply to later transmissions without a restart. Saved network or pin changes may still await a Pico restart, with the previous settings active in the current boot. Read the reported restart requirement; saving does not request a restart. If restart requirements are unconfirmed, check Pico status before operating.

To change the Pico's own network name, use [Change the Pico hostname](#change-the-pico-hostname) below. The combined settings form preserves that name during ordinary saves; the separate **USB name and Wi-Fi** controls edit it over USB.

Wi-Fi status loads automatically after the Pico connection is confirmed. **Refresh Wi-Fi status** updates that observation. **Disable Pico Wi-Fi** disconnects network control and is a temporary switch, separate from saved standalone settings. Re-enable it using the physical USB Console or a restart; changing the saved Wi-Fi fields is not a reconnect control. An accepted disable request can still show a pending change; wait for a fresh observation before treating Wi-Fi as disabled. USB management remains available.

#### Conflicting or unconfirmed saves

A conflict means the saved settings changed since they were loaded. A timeout, lost reply, or interrupted connection can leave a save's outcome unconfirmed: the change may already have been saved. WsprryPi keeps the draft and password entry, disables further saves, and does not automatically repeat the operation.

For a revision conflict, choose **Load saved Pico settings**, compare the saved values with the retained draft, and decide whether to save again. For an unconfirmed request, use **Read current settings** in the recovery section, then **I reviewed these settings**. This review releases the write hold without repeating the earlier request or declaring its unknown outcome successful. Load the editor's saved settings before making a new explicit change. A fresh browser also discovers an earlier unresolved request before dispatching another save. The redacted saved password cannot be compared with a retained entry; review that entry separately before submitting it again.

### Management connection and login

Choose **Management connection** explicitly. Engineering HTTPS retains the provisioned certificate policy. Consumer Wi-Fi and setup Wi-Fi require the configured Pico's full device ID, reachable IPv4/local hostname, and its saved Wi-Fi passphrase. Setup Wi-Fi uses `192.168.4.1`; the Pi must already have network reachability. Selection does not move the Pi between networks.

Login input clears after an attempt. Consumer traffic keys remain only in RAM. With compatible Pi software and current Pico firmware, a login expires after **30 minutes without an authenticated Pico request** or **eight hours total**, even while actively used. The Pi uses the policy reported by authenticated firmware; Pi software that does not recognize that policy refuses the connection and needs updating.

Page visibility and field editing do not count as Pico requests. Reauthenticate after expiry and explicitly load saved state before another save.

No persistent management password is added to ordinary saved configuration, device profiles, or browser storage. Consumer authentication uses a shared passphrase; it does not establish unique device identity. Protect the Pi browser session and use a trusted endpoint.

The advertised firmware capabilities determine consumer-session capacity. The interface reports occupied sessions and pending login state. Capacity, pending-login, and pacing refusals are distinct. Wait for a pending login or expiry, disconnect the owning client, or use the panel's explicit occupied-login inspection/retirement workflow when advertised. Read connection state after a lost reply. Pi tabs share the native management session; retiring a login never retries a settings save. Unsupported retirement requires that login's own logout or expiry.

Management remains subject to idle admission and confirmed output state. A reachable management endpoint, public advertisement, or built-in host capability flag does not establish authenticated management support. There is no automatic carrier, endpoint, or mutation fallback after failure.

### Save progress on the Pico's own page

The Pico's device-served browser has its own save/apply workflow, described in [Configure your station](https://wsprrypico.readthedocs.io/en/devel/configure.html#understand-what-was-saved) in the Pico manual. Use its [connection instructions](https://wsprrypico.readthedocs.io/en/devel/connect.html) for browser access and login. A saved draft is separate from applied settings, active hardware, and readiness. An already enabled Pico schedule continues with its applied settings while you save progress.

WsprryPi's **Save member station** and **Save RF output settings** remain complete, atomic scoped saves. For independent station drafts saved through WsprryPi, use [Save station progress on the selected Pico](#save-station-progress-on-the-selected-pico). The Pico page's partial-save support does not change the other settings editors.

### Change the Pico hostname

Change the device's network name using [Change the hostname in the Pico manual](https://wsprrypico.readthedocs.io/en/devel/maintain.html#change-the-hostname). For a Pico connected by USB, open **USB name and Wi-Fi**, then choose **Read name and Wi-Fi**. Edit **Pico common name**, choose **Save common name**, and review the saved and active name. Use **Restart Pico to apply** only when ready to activate a saved change. The combined settings form preserves this name. Renaming a Fleet profile changes only the profile label.

Disable the Pico's own schedule and resolve pending, owned, or active work before renaming. Turning off Pi transmission alone does not disable that schedule. After the explicit Pico save/restart, verify the same full device ID and the new active name. Then update [Pi connection profiles and schedule destinations](../../../Advanced_Operations/ini_configuration/transmitter_backends.md#after-a-pico-hostname-change). A discovery advertisement does not update the saved endpoint automatically. For a connection that remains unconfirmed, see [Pi-side hostname troubleshooting](../../../Advanced_Operations/configuration_troubleshooting.md#pico-hostname-or-restart-is-unconfirmed).

### Shared Pico member resources

The recurrence summary shows **WSPR dial** in Hz, or **not configured** when unset. Standalone WSPR centers its four tones 1,500 Hz above the saved dial, without random placement.

**Load member resources** reads application, station, saved/active hardware, recurrence, and supported pin choices as one reconciled observation. Confirm the device, boot, carrier, and observation time. Application/recurrence observations are read-only here; prepared jobs and standalone schedules keep their own authority and workflow.

1. Select the intended Pico and load its member resources explicitly. Reads do not alter existing work. The Pico can refuse writes while work owns it.
2. For station changes, use [Save station progress](#save-station-progress-on-the-selected-pico) to save valid fields and apply them separately. To save all three station fields together, expand **Complete station save**, review callsign, locator, and **Reported WSPR power (dBm)**, then choose **Save member station**. This replaces the complete scoped station object. Consumer profile-owned station fields use Pico transactional setup for application.
3. Open **Device I/O → RF output, GPS, and pins**. Select the supported RF engine and its output settings, optional **Active-low button**, and onboard, external, or disabled indicator. Choices use Pico **GP** numbers, not Pi BCM/header numbers. Preserve the intended indicator polarity. Button behavior also requires the member's button adapter to be enabled. Configure optional GPS and supported Si5351 settings in this same disclosure.
4. Below the pin, GPS, and Si5351 fields, choose **Validate hardware plan** and review conflicts and operational support. This preview never saves or activates hardware. If the unchanged plan is supported, choose **Save RF output settings** separately. Amplifier timing, filter selectors, and GPIO drive retain their own read/save controls.
5. Read the result, then load resources again before any further save. Each save invalidates other editor contexts; unrelated drafts remain available for review.

<span id="save-station-progress-from-fleet"></span>

### Save station progress on the selected Pico

In **Signal Setup**, under **Standalone station defaults**, use **Save station progress**. On supporting firmware, **Read saved progress** reads the selected Pico's saved station draft and applied station separately. It works over the selected USB, Engineering HTTPS, Consumer Wi-Fi, or Consumer setup Wi-Fi management connection. A complete station is not required to read or save progress.

Edit **Callsign**, **Locator**, and **Reported WSPR power (dBm)**, then choose **Save valid station fields**. Each field reports whether it was saved, cleared, or invalid. Invalid fields and edits made while a request is in flight stay in your browser draft. **Unset** power clears the saved draft; **0** is a valid reported value. Saving progress does not replace applied configuration, start output, resume STOP, or establish transmit readiness.

Read progress again and compare device-saved values with your retained draft. **Discard station drafts and load progress** explicitly replaces your browser station draft with the selected Pico's saved progress. If the draft belongs to another Pico or an earlier boot, discard it before saving to the selected Pico.

**Apply saved station progress** applies the device-saved station, rather than unsaved text in the form. It requires a complete saved station and a fresh read. Consumer profile-owned station application remains in Pico transactional setup; Signal Setup can retain independent drafts but does not bypass that authority. Read the result and member resources afterward to inspect applied state and restart needs.

After a conflict, lost connection, or unconfirmed reply, read saved progress and review it before one new deliberate save. No mutation is retried automatically. When scoped station saving is unavailable, use **Save member station** under **Complete station save**, if advertised, or the complete settings workflow. Unknown advertised contracts refuse safely.

### Pico automatic WSPR planning

These rules describe the Pico station defaults you read or save through Signal Setup. Pi host **WSPR Transmission Plan** preferences and native occurrences have their own planning workflow; changing one does not select a Pico preference or re-encode a prepared job.

With firmware advertising Type 2/3 support, the complete station selects:

| Callsign and locator | Automatic Pico plan |
| --- | --- |
| Ordinary encodable call, four characters | Type 1 single |
| Ordinary call, six characters | Type 1 single, first four on air; all six retained |
| Supported compound, four characters | Type 2 single; that frame carries no locator |
| Supported compound, six characters | Type 2 followed by Type 3 |
| Explicit `<CALL>`, six characters | Type 3 single; brackets are excluded from the hash |
| Explicit `<CALL>`, four characters, or unsupported syntax | Refused by complete station saves or local-WSPR application |

For supported callsign syntax, hash ambiguity, receiver context, and paired-slot behavior, see [Automatic WSPR plan](https://wsprrypico.readthedocs.io/en/devel/operate.html#automatic-wspr-plan) in the Pico manual. A valid plan or save does not prove receiver identification or RF decoding. The current settings controls require matching current Pi and Pico software; unsupported advertised formats are refused without switching carrier or save strategy.

WsprryPi's complete member station/configuration saves remain atomic. The separate [station-progress workflow](#save-station-progress-on-the-selected-pico) can retain valid fields without applying an incomplete or unencodable WSPR station.

### Saved and active member hardware

Reported WSPR dBm is message metadata, not measured power or RF drive. Supporting firmware offers selectable Direct GPIO and [Si5351 RF output](../../../Install/pico.md#si5351-rf-output), including a complete I²C pair, reference, drive, and loopback settings. The Si5351 controls are independent of WsprryPi's local synthesizer backend. The displayed controls depend on the selected Pico's supported capabilities. Automatic Si5351 correction requires enabled GPS with a validated UTC/PPS association and a separate loopback measurement; it does not establish absolute RF accuracy. Waveform controls are unavailable in this editor. Supporting firmware also offers independent GPIO drive, amplifier timing, and [LPF / band selector controls](../../../Install/pico.md#lpf-and-band-selector). Amplifier pin and polarity can be set in this member editor or on the Pico’s Radio pins page. Changes preserve timing and drive settings and require an explicit Pico restart. Missing resource support leaves the compatible standalone editor available; malformed or unsupported advertised resources are refused without silently substituting another save.

![LPF and band selector controls on the selected Pico](pico-transmitter.png)

**Saved** hardware is the persisted plan; **Active** is the boot's observed plan. Null active state means unknown, even if another pin-choice display has a value. Changed pins require a restart and latch output inhibition for the boot. Saving the old pins again or changing station does not clear that latch. Storage faults and hardware application faults are separate: `output_disable_failed` may mean new settings were stored while shutdown was unconfirmed. Resolve the fault and read back before another deliberate action.

An explicit scoped save does not restart Pico, reconnect a management carrier, enable recurrence, claim ownership, or transmit. A conflict, changed selection/context, timeout, or lost reply blocks further saves until explicit readback and review. Keep drafts, compare fresh saved/active observations, validate hardware again, and deliberately save only after resolving the uncertainty. Do not automatically repeat a write.

### Save Pico GPIO drive before station setup

In **Device I/O → RF output, GPS, and pins**, choose **Read GPIO drive**, select the supported drive, and choose **Save GPIO drive**. A complete callsign, locator, or reported WSPR power is not required; WSPR may remain disabled. Saved drive and the current boot’s active drive are separate observations. Saving does not restart the Pico or transmit.

Under **Saved drive progress**, **Save drive progress** stores a draft independently of station setup. **Apply saved drive** applies that saved draft separately. Read GPIO drive again, review the saved and active observations, then restart the Pico explicitly to activate changed hardware. Reconnect and read back after restart. After a refused or unconfirmed save or apply, retain the draft, read the saved result, and review it before another deliberate action.
