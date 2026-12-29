(canonical-bands-and-wspr-presets)=
# Canonical Bands and WSPR Frequency Presets

WsprryPi uses two related frequency concepts:

- A **canonical band** correlates a numeric frequency with one stable band name. WsprryPi uses that result for Band GPIO/filter selection and transmitter qualification decisions in WSPR, QRSS, FSKCW, and DFCW modes.
- A **WSPR preset** converts a WSPR-only name such as `20m` or `60m:wrc15` into a USB dial frequency.

These are capability and convenience features. They are not a regulatory database and do not establish whether an operator may transmit on a frequency. Check the current licence, national allocation, band plan, emission rules, power limit, and unattended-operation rules that apply at the station.

## Canonical band catalog

The catalog covers ordinary amateur allocations from 2200 m through 70 cm that exist in at least one jurisdiction. Its envelopes intentionally accommodate worldwide allocations and can therefore contain gaps or frequencies that are not available in a particular country.

| Canonical name | Correlation envelope | Built-in WSPR preset |
| --- | ---: | ---: |
| `2200m` | 130–190 kHz | 136,000 Hz |
| `630m` | 472–479 kHz | 474,200 Hz |
| `160m` | 1.8–2.0 MHz | 1,836,600 Hz |
| `80m` | 3.5–4.0 MHz | 3,568,600 Hz |
| `60m` | 5.25–5.45 MHz | Profile-dependent; see below |
| `40m` | 7.0–7.3 MHz | 7,038,600 Hz |
| `30m` | 10.1–10.15 MHz | 10,138,700 Hz |
| `20m` | 14.0–14.35 MHz | 14,095,600 Hz |
| `17m` | 18.068–18.168 MHz | 18,104,600 Hz |
| `15m` | 21.0–21.45 MHz | 21,094,600 Hz |
| `12m` | 24.89–24.99 MHz | 24,924,600 Hz |
| `10m` | 28.0–29.7 MHz | 28,124,600 Hz |
| `8m` | 40–45 MHz | None |
| `6m` | 50–54 MHz | 50,293,000 Hz |
| `5m` | 54,000,001–68,000,000 Hz | None |
| `4m` | 69.9–70.5 MHz | 70,091,000 Hz |
| `2m` | 144–148 MHz | 144,489,000 Hz |
| `1.25m` | 219–225 MHz | 222,100,000 Hz |
| `70cm` | 420–450 MHz | 432,300,000 Hz |

All envelope endpoints are inclusive. Exactly 54 MHz correlates to `6m`; `5m` begins at the next integral hertz, so one frequency cannot have two identities. The compatibility aliases `lf` and `mf` are accepted for `2200m` and `630m`, but WsprryPi reports the canonical names. `22m` is not an amateur-band identity and is rejected rather than remapped.

The catalog does not imply that the entire envelope was tested. Qualification records apply the project's representative-frequency evidence to the correlated band, backend, hardware profile, and mode. An unqualified combination may be blocked even when the frequency correlates successfully.

## Dial, RF center, and tones

The WSPR USB dial is `D`; the RF center is `C = D + 1500 + r`, where `r` is optional random placement. Tone `k` is `Fk = C + (k - 1.5) × 1.46484375 Hz`, for `k = 0, 1, 2, 3`. The fixed 1,500 Hz placement is the project convention. With the standard `20m` preset and no random placement:

| Reference | Frequency (Hz) |
| --- | ---: |
| USB dial | 14,095,600 |
| RF center | 14,097,100 |
| Tone 0 | 14,097,097.802734375 |
| Tone 1 | 14,097,099.267578125 |
| Tone 2 | 14,097,100.732421875 |
| Tone 3 | 14,097,102.197265625 |

Random placement is selected uniformly within ±80 Hz once per prepared WSPR plan. Both frames of a pair retain it; each independent plan receives a fresh draw, which may repeat the previous value. Disabled randomization selects zero. With dial `14,095,600 Hz` and placement `+37 Hz`, both frames have nominal RF center `14,097,137 Hz`. Calibration and measured RF remain separate.

Test Tone uses one steady carrier rather than four WSPR tones. The web **WSPR band → 20m** selection and CLI `--test-tone 20m` each target `14,097,100 Hz`. Numeric `--test-tone 14095600` targets exactly `14,095,600 Hz`; numeric and unit-suffixed Test Tone inputs specify the carrier directly. Test Tone never adds random placement. These are requested synthesis targets; measure RF independently.

## Choose a WSPR frequency input

Enter one or more values in **Setup → Signal → WSPR → Frequencies**, separated by spaces or commas:

- Use a bare preset such as `20m` for the selected frequency profile's default.
- Use a qualified preset such as `60m:wrc15` when the exact convention must not change with the profile.
- Use an integral numeric USB dial frequency such as `14095600` when a built-in preset does not represent the required local convention.
- Use `0` to skip that position in a multi-frequency plan.

WSPR presets and numbers entered here are USB dial frequencies. WsprryPi adds the WSPR audio offset when it plans the RF tones. A **Custom RF frequency** in Test Tone is different: it is the emitted carrier frequency and receives no WSPR offset.

Frequency selection follows this order:

1. Explicit numeric frequency
2. Explicit qualified preset
3. Saved per-band preference
4. Selected frequency profile
5. Built-in Existing/Common default

Changing the profile therefore does not rewrite numeric entries, qualified presets, or a saved per-band preference.

## 60 m presets and profiles

With **Default** selected for `60m`, **Frequency Profile** determines which of the two 60 m conventions a bare `60m` entry uses.

- **Existing/Common** uses `60m:legacy` at 5,287,200 Hz.
- **WRC-15** uses `60m:wrc15` at 5,364,700 Hz.

In **Setup → Signal Setup**, expand [**Advanced**](../User_Interface/Setup/Signal_Setup/wspr.md#advanced-band-preferences) under **WSPR Transmission Plan**. In the `60m` row, choose **Preset** and select `60m:legacy` or `60m:wrc15` to keep that convention when the profile changes. Choose **Default** to follow the profile again. Explicit qualified names and numeric entries keep their dial frequencies.

## Band preferences in detail

The **Preset** option appears only for bands with multiple named presets. Currently, only `60m` qualifies. All bands offer **Default** and **Custom**. A custom value must be a positive whole number of hertz within the corresponding band’s correlation envelope.

The `Band Preferences` configuration key stores a JSON object. For a one-time INI import, put the object on a single line. After migration, edit the band rows under **Advanced**.

```ini
Band Preferences = {"60m":"60m:legacy"}
```

Each entry has these rules:

- The key is a canonical band name such as `60m`.
- The value is either a quoted, built-in preset identifier that resolves inside the same canonical band or a positive integral USB dial frequency written as a JSON number.
- For a named 60 m preference, use `60m:legacy` or `60m:wrc15`. A custom 60 m dial frequency is a JSON number.
- `{}` removes all per-band overrides, so bare presets follow the selected frequency profile.
- A preference changes only a bare occurrence of its key in `Frequency`. Qualified presets and numeric frequencies remain explicit.

For example:

```ini
[WSPR]
Frequency = 60m, 60m:wrc15, 5364700
Frequency Profile = wrc15
Band Preferences = {"60m":"60m:legacy"}
```

The three entries resolve, in order, to 5,287,200 Hz, 5,364,700 Hz, and 5,364,700 Hz. The saved preference overrides the profile for the first bare `60m`; it does not rewrite the qualified or numeric entries.

These examples are invalid:

```ini
Band Preferences = {"60m":"20m"}
Band Preferences = {"60m":"5364700"}
Band Preferences = {"20m":5364700}
```

The first resolves to a different canonical band, the second is a numeric value encoded as a string instead of a preset, and the third correlates the assigned frequency to `60m` rather than its `20m` key. An invalid preference prevents that configuration from being applied instead of silently falling back.

`Band Preferences` does not redefine canonical band envelopes and cannot create new named presets. A numeric preference reassigns a bare band name, while an integral number entered directly in `Frequency` affects only that occurrence. Both forms are correlated to a canonical band for filter selection and qualification.

For example, this makes every bare `60m` entry use a locality-specific dial frequency while leaving qualified and explicit numeric entries unchanged:

```ini
Band Preferences = {"60m":5379500}
```

To enter this example under **Advanced**, choose **Custom** for `60m`, enter `5379500`, and check **Effective dial** and **RF center / Test Tone**. Choose **Clear** to remove only the `60m` override.

### 8 m and 5 m

`8m` and `5m` are canonical correlation bands but have no built-in WSPR dial preset. A bare `8m` or `5m` is therefore unavailable until assigned a numeric band preference:

```ini
Band Preferences = {"8m":40680000,"5m":60000000}
```

After configuration, bare `8m` and `5m` entries resolve through scheduling and appear in the effective WSPR/Test Tone catalog. The numeric dial must correlate back to the matching envelope. This is capability configuration, not an operating authorization.

## Country and locality guidance

WsprryPi does not infer a country from an IP address, callsign, or locator, and it does not currently provide country-named profiles. Select the closest built-in convention, then use a named preset or numeric per-band preference for the locality-specific exceptions that should follow a bare band name.

### Continuous WRC-15 allocation

**Use:** **WRC-15** profile, or explicit `60m:wrc15`.

Use this only where the country implements the continuous 5,351.5–5,366.5 kHz allocation and permits the intended WSPR operation. The preset's WSPR tones fall within that continuous allocation.

### Established 5,287,200 Hz convention

**Use:** **Existing/Common**, or explicit `60m:legacy`.

Use this where the applicable WSPR plan specifically identifies the 5,287,200 Hz USB dial convention. It preserves WsprryPi's established behavior; the name `legacy` is not a country authorization.

### United States

**Use:** No built-in country preset.

US 60 m access is channelized, and ARRL guidance says automatic operation is not permitted. Do not treat `60m:legacy` or `60m:wrc15` as a US preset.

### United Kingdom

**Use:** No built-in country preset.

The UK uses multiple bandlets and its current usage plan identifies a separate WSPR segment. Neither built-in preset represents that plan.

### Other channelized, bandlet-based, or nationally different plans

**Use:** An integral numeric USB dial frequency, if the intended operation is permitted.

A numeric entry preserves the exact local convention without inventing a country preset.

This guidance is a selection aid, not a list of countries authorized on 60 m. National implementations and operating conditions change. Consult the [ARRL 60 m channel information](https://www.arrl.org/60m-channel-allocation), the [current RSGB band plan](https://rsgb.org/main/operating/band-plans/), or the appropriate national society and regulator before configuring a station.

### Examples

To keep **Existing/Common** as the profile and use the WRC-15 dial for bare `60m` entries, follow these steps.

1. Set **Frequency Profile** to **Existing/Common**.
2. Expand **Advanced**, set `60m` to **Preset**, and select `60m:wrc15 — 5,364,700 Hz`.
3. Check that **Effective dial** shows 5,364,700 Hz. Use `60m` in **Frequencies** wherever this preference should apply.

Pin different conventions in one plan without changing preferences:

```text
20m, 60m:legacy, 60m:wrc15
```

Use an exact local USB dial frequency that has no built-in preset:

```text
5379500
```

The numeric example demonstrates input syntax only. Verify the actual local frequency and operating conditions before transmitting.

## One-time INI import representation

For an existing INI being migrated once, these controls appear in the `[WSPR]` section. Later edits use Setup; editing this file does not update SQLite:

```ini
[WSPR]
Frequency = 60m
Frequency Profile = existing_common
Band Preferences = {"60m":"60m:wrc15"}
```

`Band Preferences` is a JSON object on one line. Keys are canonical bands and values are either quoted built-in preset identifiers for the same band or positive integral numeric USB dial frequencies. An empty object (`{}`) means every bare preset follows the selected profile or built-in default. See [Band preferences in detail](#band-preferences-in-detail) for validation rules, precedence, and examples.

## Migration notes

- Existing configurations without `Frequency Profile` continue to use `existing_common`.
- Missing or empty `Band Preferences` uses the default bare-band selection.
- Existing preset-string preferences remain valid and keep their JSON type.
- Numeric preferences are additive; they retain their type during one-time SQLite migration.
- A saved preset remains in effect even if the band now has only one choice. Use **Clear** in that band’s row under **Advanced** to remove the saved override.
- `22m` remains rejected. `8m`, `5m`, `1.25m`, and `70cm` are canonical band names, but only `8m` and `5m` require custom dial preferences before they can be used as bare WSPR presets.
