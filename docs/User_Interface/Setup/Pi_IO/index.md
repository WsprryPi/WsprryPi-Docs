# Device I/O Configuration Tab

Choose **This Pi** in the shared **Device** selector for Raspberry Pi pin usage, status indicators, and control lines. Local GPIO settings normally save automatically. With **I²C Expander** selected, apply amplifier and filter settings together in **Band Selection**.

With a saved Pico, **Device I/O** shows its supported USB/Wi-Fi connection, management login, UDP logging, network radio control, and complete **RF output, GPS, and pins** plan. Pico GP numbers are distinct from Pi BCM/header numbers. Read saved values, validate the complete hardware plan, then explicitly save it. The plan stays together so engine, pins, GPS, and I²C conflicts are checked in one transaction. A saved pin change can require a Pico restart; it does not restart automatically. The separate Transmitter tab holds independent drive, Si5351, amplifier-timing, and filter controls. See [Pico hardware resources](../Transmitter/index.md#shared-pico-member-resources).

For a paired Pi, this tab uses that target’s independent settings draft. Confirm its identity, read saved settings, then select **Save this Pi’s settings** explicitly. Reading or selecting it does not change this controller’s pins or output.

The sections below describe the local Pi view.

## Transmit LED & LED Pin

Enabling the Transmit LED lets you monitor the transmission state without the Web UI.

You may use the dropdown to configure it to a pin other than the TAPR default, which is GPIO18.

GPIO4 and GPIO20 are available here unless the GPIO transmitter backend currently selects that same pin as its RF output. A retained conflict remains visible and blocks autosave until the LED is disabled, another LED pin is selected, the RF transmit pin is changed, or the Si5351 backend is selected.

This is an active-high control at 3.3 V intended for use with an LED and a properly sized resistor.

## Enable Shutdown & Shutdown Pin

Here you may enable a pin to be monitored for a shutdown event without requiring access to the web UI.

This is an active-low input, meaning the pin is held high with an internal pull-up resistor, and when grounded (pulled low) the WsprryPi daemon initiates a shutdown.

## Activate Amp

Configure the amplifier pin and polarity under **Pi Controls** for all filter selection methods. With **I²C Expander** selected, use **Enable Amp Control**, **Amp GPIO**, and **Amp Active High**. Choose **Confirm and Apply Settings** in **Band Selection** to save these changes with the expander settings.

:::{danger}
Most amplifiers allocate a pin to be grounded to its own chassis as an activation switch. Do not connect this directly to your Pi; it overloads your GPIO and may cause physical damage. A relay, SSR, or MOSFET is needed in most cases to switch the amp from the GPIO.
:::

A small PC817 Optocoupler Isolation Board, such as [this one available on Amazon](https://www.amazon.com/EC-Buying-Optocoupler-Isolation-Optoelectronic/dp/B0D3CX6NP6), may be a good ready-made solution.

## Band selection

In **Setup → Device I/O**, select **This Pi** and disable transmissions before editing **Band Selection**. Choose a **Filter Selection Method**.

- **Native Band GPIO** uses the [Band GPIO](#band-gpio) table and per-frequency GPIO suffixes.
- **Manual Selection** leaves filter selection to the operator.
- **I²C Expander** sends an eight-bit command for the selected band.

Remove explicit GPIO suffixes from active frequency lists before choosing **Manual Selection** or **I²C Expander**. Native pin assignments remain available when switching back. **Native Band GPIO** and **Manual Selection** save automatically.

### Configure the I²C expander

1. Open **Expander and Circuit Settings**. Choose the **Board Form** and **Chip**. Under **I2C Adapter**, select the onboard bus or the USB adapter’s stable identity. Under **I2C Address**, select the seven-bit hexadecimal address set by the board’s address straps. The choices are `0x20`–`0x27` for PCF8574 and `0x38`–`0x3F` for PCF8574A.
2. Enter **Declared Bus Speed (Hz)** after choosing the adapter. Changing adapters clears this field. Enter the configured speed, up to 100,000 Hz. WsprryPi does not measure or change it.
3. Set **Inversion Mask** and **Idle Pattern** to decimal values from 0 to 255. Each set mask bit inverts the corresponding logical output. If no idle pattern is saved, it follows the mask until edited. A saved idle pattern stays unchanged when the mask changes. Verify the resulting pin levels against the circuit.
4. Under **Between Jobs**, choose **Return to idle** or **Hold last selection**. Leave **Intermediate Pattern** blank to switch directly to the target, or enter a pattern for an extra switching step.
5. Set the timing for the connected circuit. PTT release, intermediate dwell, filter settling, and amplifier lead together may total up to 1,500 ms. Software reserves another 500 ms for transfers and dispatch. Amplifier lead before RF and tail after RF each default to 200 ms. Tail has a separate allowance. Managed test tones use the same filter and amplifier settings.

### Assign bands and apply settings

Open **Band Assignments**, choose an **Assignment Mode**, and select a **Band**. Each mode retains its own assignments.

- **Simple** assigns one **Output** per band. Choose **Unassigned** to clear the assignment.
- **Advanced / Binary** uses the **Logical Outputs** checkboxes from P7 through P0. P0 is bit 0. Check **Unassigned** to clear the assignment. For a valid zero command, clear **Unassigned** and leave all eight outputs unchecked.

Relay channels 1–8 correspond to P0–P7 only on identity-wired boards. All RF-on frequencies in one job must resolve to the same assigned pattern.

Check the idle pattern, inversion, and timing against the connected circuit. Keep the amplifier independently inhibited at power-up and during faults. With local output idle, choose **Confirm and Apply Settings**. Check that the saved and active routes agree and that no fault is reported before enabling transmissions. If settings conflict, the draft remains available for review. **Reload Saved Settings** replaces it with the saved values.

The intended pattern and last written byte describe software commands. A fault can leave the expander latched while the external filter position is unknown. Independently inhibit the amplifier, inspect the circuit, and correct the fault before restarting. A standalone command-line test tone without a state directory has no saved filter profile.

### Connecting the expander

For the Adafruit PCF8574 breakout (product 5545) on a 3.3 V Pi bus, connect VIN to 3.3 V, GND to common ground, and SDA and SCL to their matching bus signals. The breakout pulls SDA and SCL up to VIN. Check the pull-up rail on **every** device sharing the bus. Keep the bus local and select a speed supported by all attached devices. [Adafruit pinout and wiring guide](https://learn.adafruit.com/adafruit-pcf8574/pinouts)

The expander powers up with all port bits high. Its quasi-bidirectional outputs have weak high drive and stronger low drive. Check input thresholds and provide appropriate buffering or coil drivers. One byte updates the port, but mechanical relays move at different times and an external decoder can glitch. Provide an independent amplifier inhibit or hardware enable that remains safe during power-up, crashes, and power loss. [PCF8574 datasheet](https://www.ti.com/lit/ds/symlink/pcf8574.pdf) · [PCF8574A datasheet](https://www.ti.com/lit/ds/symlink/pcf8574a.pdf)

**KRIDA Electronics eight-channel I²C relay module (ASIN B083LFPCK8).** Connect SDA and SCL through a bidirectional 3.3 V ↔ 5 V I²C level shifter. Use the same arrangement for other relay boards with 5 V I²C pull-ups. Connect the Pi’s SDA and SCL to the 3.3 V side and the relay board’s SDA and SCL to the 5 V side. Tie each side’s pull-ups to its own voltage rail. A direct connection can expose the Pi’s GPIO to 5 V. [Relay board listing](https://www.amazon.com/dp/B083LFPCK8)

The Adafruit BSS138 converter uses separate low- and high-voltage references. Connect LV to Pi 3.3 V, HV to the relay board’s 5 V logic supply, and GND to the common logic ground. The Adafruit QT shifter has an onboard regulator. Power it from the 5 V side and connect only SDA, SCL, and GND on the Pi side. Leave the shifter’s regulated 3.3 V output disconnected from the Pi’s 3.3 V rail. [Adafruit BSS138 converter (#757)](https://www.adafruit.com/product/757) · [Adafruit QT shifter (#5637)](https://www.adafruit.com/product/5637)

Check the purchased board’s 8574-family chip, address straps, logic thresholds, coil supply, grounding or isolation, and possible backfeed paths. Verify the pull-up voltage on each side before connecting the Pi. With RF independently disabled, operate each output and record which relay it switches and whether it is active-high or active-low. Use that mapping when assigning bands. [Issue #470 engineering note](https://github.com/WsprryPi/WsprryPi/issues/470#issuecomment-6740811921)

## Band GPIO

This section allows you to set pins to drive relays per band, to use a device such as the [QRP Labs Ultimate Relay-Switched LPF Kit](https://qrp-labs.com/ultimatelpf.html).

The **Enabled** and **Active High** header checkboxes toggle their entire columns. Enable a band to edit its GPIO pin and polarity.

Whether you use a WSPR preset such as `20m` or a specific frequency, the system correlates the resulting frequency to one canonical band. To energize a relay for that band, check the **Enabled** box, select the GPIO pin, and choose whether it is **Active High** (checked) or **Active Low** (unchecked). The worldwide correlation envelopes are broader than any one country's allocation; see [Canonical Bands and WSPR Frequency Presets](../../../Advanced_Operations/canonical_bands.md).

The selected GPIO RF output cannot also be used by an enabled Band GPIO, Transmit LED, Shutdown Button, or Amp Control. Disabled roles may retain a pin without reserving it. The same pin can still be shared by multiple enabled bands when every assignment uses the same **Active High** setting; conflicting polarity is rejected.
