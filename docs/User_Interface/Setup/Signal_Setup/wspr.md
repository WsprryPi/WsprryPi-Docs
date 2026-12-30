# Configure WSPR

Use this page for WSPR station identity, transmission planning, frequency, power reporting, and calibration. Return to the [Signal Setup overview](index.md) to choose another mode. For calibration procedures, see [Transmission Timing and Calibration](../../../Advanced_Operations/timing_calibration.md); for output hardware, see [Configure Transmitter](../Transmitter/index.md).

WSPR (Weak Signal Propagation Reporter) is the original mode for WsprryPi. Select **WSPR** to see the WSPR transmission plan. With **This Pi** selected, configuration saves automatically after each valid change. For a paired Pi, read its saved settings first and use **Save this Pi’s settings** explicitly; the values belong to that selected Pi.

The planning preferences on this page belong to the **Pi host**. Pico member station defaults use [Pico automatic planning](../Transmitter/index.md#pico-automatic-wspr-planning), which selects Type 1 for an ordinary six-character locator, a Type 2/3 pair for a supported compound with six characters, and a single Type 3 for explicit brackets with six characters. No Pi preference selector changes that automatic member plan.

## Station Identity

Set your callsign and locator in **Station Identity**. [Solar scheduling](../Scheduling/index.md) uses this saved grid for sunrise and sunset in every Pi signal mode. For normal Type 1 WSPR messages, use a valid callsign of six characters or fewer. Enter a four- or six-character Maidenhead locator in **Grid Locator**. The Pi retains the station locator and encodes its first four characters in a Type 1 frame.

For a callsign with an extension, a callsign longer than six characters, or a transmission that must report all six locator characters, use the examples below to identify the applicable message type or pair.

### WSPR Transmission Type Selection Examples

| Callsign | Locator | Meaning | Allowed/Required Transmission |
| --- | --- | --- | --- |
| `AA0NT` | `EM18` | Standard callsign with 4-character locator | Type 1 single-frame |
| `AA0NT` | `EM18IG` | Standard callsign with 6-character locator | Type 1 single-frame with `EM18` on air |
| `<AA0NT>` | `EM18` | Explicit Type 3 callsign with 4-character locator | Not useful; Type 3 is intended for extended locator or hashed callsign use |
| `<AA0NT>` | `EM18IG` | Explicit Type 3 callsign with 6-character locator | Type 1/3 paired transmission |
| `W0/AA0NT` | `EM18` | Compound/prefixed callsign with 4-character locator | Type 2 single-frame |
| `W0/AA0NT` | `EM18IG` | Compound/prefixed callsign with 6-character locator | Type 2/3 paired transmission |
| `<W0/AA0NT>` | `EM18IG` | Explicit Type 3 form of compound/prefixed callsign | Type 2/3 paired transmission |
| `AA0NT/P` | `EM18` | Compound/suffixed callsign with 4-character locator | Type 2 single-frame |
| `AA0NT/P` | `EM18IG` | Compound/suffixed callsign with 6-character locator | Type 2/3 paired transmission |
| `<AA0NT/P>` | `EM18IG` | Explicit Type 3 form of compound/suffixed callsign | Type 2/3 paired transmission |

#### Rule Summary

- A normal callsign with a 4-character locator uses **Type 1**.

    ```text
    AA0NT EM18
    ```

- A normal callsign with a 6-character station locator uses **Type 1** with the four-character square.

    ```text
    AA0NT EM18
    ```

- A compound, portable, or prefixed callsign with a 4-character locator uses  **Type 2**.

    ```text
    W0/AA0NT EM18
    AA0NT/P EM18
    ```

- A compound, portable, or prefixed callsign with a 6-character locator requires a **Type 2/3 pair**.

    ```text
    W0/AA0NT EM18
    <W0/AA0NT> EM18IG
    ```

    ```text
    AA0NT/P EM18
    <AA0NT/P> EM18IG
    ```

- Angle brackets request an explicit **Type 3** callsign frame.

    ```text
    <AA0NT>
    ```

This should not make pairing invalid. Instead, when paired transmission is required, the planner should choose the appropriate companion frame:

- Standard inner callsign: **Type 1/3 pair**
- Compound inner callsign: **Type 2/3 pair**

## WSPR Transmission Plan

The Basic frequency list is editable whether [Solar scheduling](../Scheduling/index.md) is on or off. On **This Pi**, edit **Frequencies** and wait for autosave. On a paired Pi, edit **WSPR → Frequency** and choose **Save this Pi’s settings**.

**Clearing the Basic list saves `0`.** The web interface treats spaces alone the same way. With Solar scheduling off, the Pi skips every WSPR slot until you enter a frequency. With Solar scheduling on, only periods with their own frequencies can transmit. Clearing the list leaves **Transmit** unchanged.

![Blank Frequencies field accepted with Solar scheduling off, with a hint that it saves as 0](basic-frequencies.png)

Leaving **WSPR Frequencies** blank inside a Solar period has a different effect. That period inherits the saved Basic list, including its skips and band preferences. A period with its own list keeps its own band preferences.

![Editable Frequencies field showing 0 and the Solar scheduling hint for periods without a frequency list](solar-frequencies.png)

**Frequency Profile**, **Random Offset**, and **Planning Mode** apply to every [Solar period](../Scheduling/index.md#wspr), including periods with their own frequency lists.

### Frequencies

The local **Frequencies** field, the paired Pi’s **WSPR → Frequency** field, and **WSPR Frequencies** in Solar periods accept the same entries. Separate entries with spaces or commas. Keep each number, unit, and optional filter pin together.

| Entry | Meaning |
| --- | --- |
| `20m` | Use the selected 20-meter band preset. Bare `20` means 20 Hz and is below the transmitter range. |
| `60m` | Use the configured 60-meter convention. |
| `0` | Skip this position in the list. |
| `20m@5H` or `40m@6L` | Select BCM GPIO5 active high or BCM GPIO6 active low for that entry. |

To specify the 60-meter convention directly, enter `60m:legacy` or `60m:wrc15`.

Enter a USB dial frequency in whole hertz or include a unit. The entries `14095600`, `14095.6kHz`, and `14.0956MHz` are equivalent. Values with Hz, kHz, MHz, or GHz must resolve to whole hertz.

For example, `20m@5H, 40m@6L, 0` selects a filter for each band and skips the third position. Append `@` and one BCM GPIO number from 0 through 27. Without a polarity letter, `20m@5` means active low, the same as `20m@5L`. Use `20m@5H` for active high. Use a free pin that matches the filter wiring. On RP1 GPCLK, direct PPS calibration reserves GPIO17. The Pi can reject a changed list if GPIO selection is unavailable or a tone falls outside the transmitter range. A successful save cannot verify the connected filter or its polarity.

WSPR entries are USB dial frequencies. The nominal RF center is 1,500 Hz above the dial, plus optional random placement. Tone 0 is 2.197265625 Hz below that center. For the formulas and a complete 20m example, see [Dial, RF center, and tones](../../../Advanced_Operations/canonical_bands.md#dial-rf-center-and-tones).

### Advanced band preferences

In **Setup → Signal Setup**, select the triangle beside **Advanced** under **WSPR Transmission Plan**. These preferences apply to bare band names such as `60m`. Entries such as `60m:legacy` and `5364700` keep their own dial frequencies.

Choose how to set each band’s USB dial frequency under **Use**.

- **Default** follows **Frequency Profile** for `60m`. The initial profile, **Existing/Common**, uses 5,287,200 Hz and **WRC-15** uses 5,364,700 Hz. Other bands use their built-in frequency when available.
- **Preset** appears only when the band has more than one named preset. Currently, only `60m` offers this choice. Select `60m:legacy` or `60m:wrc15` to keep that frequency even if the profile changes.
- **Custom** lets you enter a positive whole number in Hz within the band. Enter the USB dial frequency without the 1,500 Hz offset.

Check **Effective dial** and **RF center / Test Tone** before leaving the row. The preview excludes random placement. On **This Pi**, valid changes save automatically. An empty or invalid **Custom** entry blocks autosave. Correct the entry or choose **Default** to remove the override and dismiss the error.

A previously saved preset can still appear with **(saved)** beside its name when the menu offers only **Default** and **Custom**. Choose **Clear** to remove just that band’s override.

The `8m` and `5m` rows have no built-in WSPR preset. Select **Custom** and enter a positive integral USB dial frequency inside the corresponding correlation envelope before using either bare name. Configured values then participate in scheduling and the effective WSPR/Test Tone catalog.

WsprryPi does not infer a country. See [Canonical Bands and WSPR Frequency Presets](../../../Advanced_Operations/canonical_bands.md) for the complete band and preset tables, country/locality guidance, configuration precedence, and examples.

### Random Offset

Enable **Random Offset** to select a uniform placement within ±80 Hz once per prepared WSPR message plan. A two-frame plan keeps the same placement and nominal RF center for both frames. Each subsequent independent plan receives a fresh draw, which may equal the previous value. Turning the switch off selects zero placement. Test Tone does not use random placement.

For a `14,095,600 Hz` USB dial and a `+37 Hz` placement, both frames use a nominal RF center of `14,097,137 Hz`. Placement is separate from calibration and measured RF output.

### Reported Power

Reported power is not the same as the actual transmission power.  The low-pass filter (LPF) may attenuate the transmitter output, and an amplifier may add gain. Possible values are:

`0, 3, 7, 10, 13, 17, 20, 23, 27, 30, 33, 37, 40, 43, 47, 50, 53, 57, 60`

dBm is added to the encoder WSPR message to be a reference for the decoded message.  The operator should choose the value that is closest to their actual transmission power.

This setting does not change actual transmission power.

### Frequency calibration (PPM) & NTP Calibration

Some operators may choose to manually calibrate their rig.  This is more important with GPIO-based transmissions where the Raspberry Pi frequencies may be affected by power, heat, and mechanical differences.

Others may opt for the simpler and "accurate enough" NTP calibration.  This uses an internet time source to calibrate the output frequency.  For most bands, this is more than reasonable.  Some operators on higher bands such as 6m and 2m may find even a small deviation puts them out of the transmission boundaries and may need to use a calculated PPM adjustment.

When NTP is enabled, the Frequency Calibration field is dithered.  When using the Si5351 clock module, NTP is disabled and manual calibration should be used - although the combination of a TCXO and the Si5351 is often so close, it may be ignored.

In all cases, NTP continues to keep the Pi in sync to time messages appropriately.

### Planning Mode

Planning Mode controls how WsprryPi chooses Type 1, 2, and 3 messages from the station details.

- **Automatic** - The planner attempts to choose the best transmission plan based on the data entered.
- **Prefer paired when available** - If the planner can generate both Type 2 and Type 3 messages, it does so in alternating windows.
- **Require paired** - Requires the planner to pair Type 2 and Type 3 messages for every transmission plan, supplying the callsign and extended locator in separate frames.
