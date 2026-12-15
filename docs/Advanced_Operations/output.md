# Output and Band Limits

:::{warning}
Both GPIO and Si5351 produce unfiltered RF. Use a low-pass filter for the operating band, a suitable load, and enough attenuation to protect the receiving instrument. Never connect a resistive dummy load directly to a GPIO pin. Follow the [RF and Electrical Reference](rf_electrical.md) for DC blocking, isolation, and equipment protection.
:::

For direct GPIO output, choose the column for Pi 1–3, Pi 4, or Pi 5 (RP1). For an external clock generator, use the Si5351 column regardless of the host. Check band and mode qualification before comparing [measured GPIO power](#measured-bare-gpio-power) and [measured Si5351 power](#measured-bare-si5351-power). For a managed Pico, see [WsprryPico output and band limits](https://wsprrypico.readthedocs.io/en/devel/reference/output.html).

## Transmitter qualification

### Band qualification

Find the band and read across to the selected output. On narrow screens, scroll the table sideways to see all four outputs.

The 500 MHz column includes the Zero, Zero W, and Zero 2 W. The Pi 4 column includes the Pi 400, CM4, and CM4S. See [GPIO clock profiles](../About_Wsprry_Pi/index.md#gpio-clock-profiles) for individual models.

Each cell covers WSPR, TONE (Test Tone), QRSS, FSKCW, and DFCW unless a numbered note separates the modes.

| Band | Pi 1–3 GPIO<br>500 MHz PLLD | Pi 4 GPIO<br>BCM2711 | Pi 5 GPIO<br>RP1 | Si5351 |
| --- | --- | --- | --- | --- |
| 2200 m | <span class="qualification-status qualification-status--partial">Partial</span><sup>1</sup> | <span class="qualification-status qualification-status--qualified">Qualified</span><sup>2</sup> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 630 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 160 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 80 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 60 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 40 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 30 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 20 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 17 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 15 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 12 m | <span class="qualification-status qualification-status--unqualified">Unqualified</span><sup>3</sup> | <span class="qualification-status qualification-status--unqualified">Unqualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 10 m | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 8 m | <span class="qualification-status qualification-status--unqualified">Unqualified</span><sup>3</sup> | <span class="qualification-status qualification-status--unqualified">Unqualified</span> | <span class="qualification-status qualification-status--untested">Untested</span> | <span class="qualification-status qualification-status--untested">Untested</span> |
| 6 m | <span class="qualification-status qualification-status--unqualified">Unqualified</span><sup>3</sup> | <span class="qualification-status qualification-status--partial">Partial</span><sup>4</sup> | <span class="qualification-status qualification-status--unqualified">Unqualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 5 m | <span class="qualification-status qualification-status--unqualified">Unqualified</span><sup>3</sup> | <span class="qualification-status qualification-status--unqualified">Unqualified</span> | <span class="qualification-status qualification-status--untested">Untested</span> | <span class="qualification-status qualification-status--untested">Untested</span> |
| 4 m | <span class="qualification-status qualification-status--unqualified">Unqualified</span><sup>3</sup> | <span class="qualification-status qualification-status--unqualified">Unqualified</span> | <span class="qualification-status qualification-status--unqualified">Unqualified</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 2 m | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--unqualified">Unqualified</span> | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--qualified">Qualified</span> |
| 1.25 m | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--unavailable">Unavailable</span> |
| 70 cm | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--unavailable">Unavailable</span> | <span class="qualification-status qualification-status--unavailable">Unavailable</span> |

1. On 2200 m with 500 MHz PLLD, WSPR is unqualified because it did not meet the decode requirement. TONE, QRSS, FSKCW, and DFCW qualify.
2. On 2200 m, the Pi 4 uses its 54 MHz oscillator instead of the usual 750 MHz PLLD.
3. On 12, 8, 6, 5, and 4 m with 500 MHz PLLD, **Unqualified** applies to WSPR. TONE, QRSS, FSKCW, and DFCW are **Untested**. All five modes are blocked by default.
4. On 6 m with the Pi 4, WSPR is unqualified. TONE, QRSS, FSKCW, and DFCW qualify.

- <span class="qualification-status qualification-status--qualified">Qualified</span>: WsprryPi accepts the band and mode for this output under the normal frequency policy.
- <span class="qualification-status qualification-status--partial">Partial</span>: Only some modes qualify. Check the numbered note.
- <span class="qualification-status qualification-status--untested">Untested</span>: There is no completed qualification record for this combination.
- <span class="qualification-status qualification-status--unqualified">Unqualified</span>: The combination does not meet the applicable qualification requirements.
- <span class="qualification-status qualification-status--unavailable">Unavailable</span>: The selected backend cannot produce the requested direct output within its limits. This includes frequencies beyond the hardware range even when the band policy alone would permit an override. WsprryPi does not support harmonic operation.

### Frequency checks and experimental operation

WSPR uses a USB dial frequency. The nominal RF center is 1,500 Hz above the dial before optional random placement. All four transmitted tones must fit. For FSKCW, check both mark and space frequencies. For DFCW, check both dot and dash frequencies. Each RF frequency must pass the frequency policy, and the backend must be able to generate the complete transmission plan.

The [band catalog and WSPR presets](canonical_bands.md) serve different purposes. WsprryPi recognizes 8 m and 5 m but supplies no built-in WSPR dial preset for either. The 22 m entries in the GPIO power sweeps are measurements at 13.560 MHz. That frequency falls outside the current catalog. Neither a catalog entry nor a successful test grants operating authorization.

Untested and Unqualified combinations are blocked by default. For an authorized, controlled test, `--allow-unqualified-frequency` permits those combinations on recognized bands. Outside the catalog, both `--allow-unqualified-frequency` and `--allow-non-amateur-frequency` are required. Neither switch enables Unavailable output. See [Experimental Frequency Policy](../Command_Line_Operations/transmitter_backends.md#experimental-frequency-policy) for saved settings and command-line precedence.

For bench tests, use a conducted, filtered, and suitably attenuated path into a receiver or software-defined radio (SDR). Begin and end with a known-qualified control, verify the requested carrier and mode behavior, and confirm that RF output is disabled afterward. A steady carrier or a power reading cannot establish WSPR decode performance. See [GPIO Band Capabilities and Signal Quality](../FAQ/why_12m_looks_noisy.md).

## Direct GPIO output

### Clock limits and drive

The nominal limits below describe the outer bounds of the clock calculations. The clock divider, selected mode, and band checks can exclude frequencies inside those bounds.

| GPIO clock profile | Approximate lower limit | Upper limit |
| --- | ---: | ---: |
| Pi 1–3, 500 MHz PLLD | 122.07 kHz | 100 MHz |
| Pi 4, 750 MHz PLLD with 54 MHz oscillator available | 13.18 kHz | 150 MHz |
| Pi 5, 200 MHz PLL_SYS | 3.05 kHz | 100 MHz |

Under [Setup → Transmitter](../User_Interface/Setup/Transmitter/index.md#gpio-power-level), **Legacy GPIO power level** codes 0–7 select 2–16 mA in 2 mA steps on the 500 MHz profile and 1–8 mA in 1 mA steps on the Pi 4 profile. **RP1 GPIO drive strength** offers 2, 4, 8, or 12 mA on supported Pi 5 routes.

A saved drive setting specifies nominal electrical drive. It does not show whether RF is active or how much power reaches the antenna. The dBm value in a WSPR message reports station power independently of the drive setting. Measure power in the complete filtered and loaded path.

### Measured bare-GPIO power

The graphs show **meter-indicated power at the sensor input**. Harmonics from the bare square-wave output can contribute to the readings. These measurements describe the tested board and load. Measure the filtered RF path for antenna-port power.

For comparison, see [Pico 2 W GP2 power measurements in WsprryPico](https://wsprrypico.readthedocs.io/en/devel/reference/output.html#measured-bare-gpio-power).

#### Raspberry Pi Model A+ (BCM2835) GPIO20

The graphs show a bare **Raspberry Pi Model A+ (BCM2835) GPIO20** sweep recorded on **25 November 2026 (UTC)** by Lee Bussy [AA0NT]. A coax adapter connected GPIO20 directly to an **HP 8482A power sensor** on an **HP 437B power meter**. The sweep covered ten carriers at eight nominal drive settings from **2 to 16 mA** in **2 mA** steps. The meter applied the sensor calibration factor for each carrier, and two readings were averaged per point.

| Band | Test Tone RF carrier (Hz) |
| --- | ---: |
| 630 m | 475,700 |
| 160 m | 1,838,100 |
| 80 m | 3,570,100 |
| 60 m | 5,366,200 |
| 40 m | 7,040,100 |
| 30 m | 10,140,200 |
| 20 m | 14,097,100 |
| 17 m | 18,106,100 |
| 15 m | 21,096,100 |
| 10 m | 28,126,100 |

![Meter-indicated bare Raspberry Pi Model A+ GPIO20 power versus frequency, with one curve for each of the eight nominal drive settings from 2 to 16 mA.](../_static/images/output/pi1-gpio20-power-frequency.png)

*Power versus frequency setting.* The equally spaced band labels correspond to the Test Tone carriers in the table. At 16 mA, the mean indication was **29.1 mW** on 630 m, **26.6 mW** on 20 m, and **24.9 mW** on 10 m.

![Meter-indicated bare Raspberry Pi Model A+ GPIO20 power versus nominal drive setting, with one curve per tested band from 630 m through 10 m.](../_static/images/output/pi1-gpio20-power-drive.png)

*Power versus GPIO drive setting.* The indicated power rose at every tested carrier as nominal drive increased. Each additional 2 mA step produced a smaller power increase than the previous step.

#### Raspberry Pi Zero 2 W (RP3A0) GPIO4

The graphs show a bare **Raspberry Pi Zero 2 W (RP3A0) GPIO4** sweep recorded on **25 November 2026 (UTC)** by Lee Bussy [AA0NT]. A coax adapter connected GPIO4 directly to an **HP 8482A power sensor** on an **HP 437B power meter**. The test used WsprryPi `4.0.0-rc.1+70259739`. Two passes covered 12 carriers at eight nominal drive settings from **2 to 16 mA** in **2 mA** steps for a total of 192 points. The meter applied the sensor calibration factor for each carrier, and two readings were averaged per point.

| Band | Test RF carrier (Hz) |
| --- | ---: |
| 2200 m | 137,500 |
| 630 m | 475,700 |
| 160 m | 1,838,100 |
| 80 m | 3,570,100 |
| 60 m | 5,366,200 |
| 40 m | 7,040,100 |
| 30 m | 10,140,200 |
| 22 m | 13,560,000 |
| 20 m | 14,097,100 |
| 17 m | 18,106,100 |
| 15 m | 21,096,100 |
| 10 m | 28,126,100 |

The 2200 m measurements used Test Tone under the 500 MHz PLLD profile’s mode-specific qualification. The 22 m points used WsprryPi's numeric Test Tone with an explicit GPIO27 selector entry. GPIO27 read as an input during and after those points, and RF output stayed on GPIO4.

![Meter-indicated bare Raspberry Pi Zero 2 W GPIO4 power versus frequency for eight nominal drive settings, with solid lines for the first pass and dashed lines for the second.](../_static/images/output/zero2w-gpio4-power-frequency.png)

*Power versus frequency setting.* The equally spaced band labels correspond to the carriers in the table. At 16 mA, the mean across both passes was **28.6 mW** on 630 m, **26.4 mW** on 20 m, and **25.0 mW** on 10 m.

![Meter-indicated bare Raspberry Pi Zero 2 W GPIO4 power versus nominal drive for the 12 tested bands, with solid lines for the first pass and dashed lines for the second.](../_static/images/output/zero2w-gpio4-power-drive.png)

*Power versus GPIO drive setting.* The indicated power rose with each increase in nominal drive at all 12 carriers in both passes. The largest absolute difference between matching point means was **0.10 mW**.

#### Raspberry Pi 4 Model B (BCM2711) GPIO4

The graphs show a bare **Raspberry Pi 4 Model B (BCM2711) GPIO4** sweep recorded on **25 November 2026 (UTC)** by Lee Bussy [AA0NT]. A coax adapter connected GPIO4 directly to an **HP 8482A power sensor** on an **HP 437B power meter**. The test used WsprryPi `4.0.0-rc.1+70259739`. Two passes covered 12 carriers at eight nominal drive settings from **1 to 8 mA** in **1 mA** steps for a total of 192 points. The meter applied the sensor calibration factor for each carrier, and two readings were averaged per point.

| Band | Test RF carrier (Hz) |
| --- | ---: |
| 2200 m | 137,500 |
| 630 m | 475,700 |
| 160 m | 1,838,100 |
| 80 m | 3,570,100 |
| 60 m | 5,366,200 |
| 40 m | 7,040,100 |
| 30 m | 10,140,200 |
| 22 m | 13,560,000 |
| 20 m | 14,097,100 |
| 17 m | 18,106,100 |
| 15 m | 21,096,100 |
| 10 m | 28,126,100 |

The 22 m points used WsprryPi's numeric Test Tone with a temporary, unconnected GPIO27 selector assignment. RF output remained on GPIO4.

![Meter-indicated bare Raspberry Pi 4 BCM2711 GPIO4 power versus frequency for eight nominal drive settings, with solid lines for the first pass and dashed lines for the second.](../_static/images/output/pi4-bcm2711-gpio4-power-frequency.png)

*Power versus frequency setting.* The equally spaced band labels correspond to the carriers in the table. At 8 mA, the mean across both passes was **16.1 mW** on 630 m, **14.9 mW** on 20 m, and **14.1 mW** on 10 m.

![Meter-indicated bare Raspberry Pi 4 BCM2711 GPIO4 power versus nominal drive for the 12 tested bands, with solid lines for the first pass and dashed lines for the second.](../_static/images/output/pi4-bcm2711-gpio4-power-drive.png)

*Power versus GPIO drive setting.* The indicated power rose with each increase in nominal drive at all 12 carriers in both passes. The largest absolute difference between matching point means was **0.10 mW**.

#### Raspberry Pi 5 (RP1) GPIO4

The graphs show a bare **Raspberry Pi 5 (RP1) GPIO4** sweep recorded on **25 November 2026 (UTC)** by Lee Bussy [AA0NT]. A coax adapter connected GPIO4 directly to an **HP 8482A power sensor** on an **HP 437B power meter**. The test used the **RP1-GPCLK-DKMS v1.1.0 candidate** (commit `7ba4d6e`) with WsprryPi 4.0.0-rc.1. Two passes covered 13 carriers at four nominal drive settings of **2, 4, 8, and 12 mA** for a total of 104 points. The meter applied the sensor calibration factor for each carrier, and two readings were averaged per point.

| Band | Test RF carrier (Hz) |
| --- | ---: |
| 2200 m | 137,500 |
| 630 m | 475,700 |
| 160 m | 1,838,100 |
| 80 m | 3,570,100 |
| 60 m | 5,366,200 |
| 40 m | 7,040,100 |
| 30 m | 10,140,200 |
| 22 m | 13,560,000 |
| 20 m | 14,097,100 |
| 17 m | 18,106,100 |
| 15 m | 21,096,100 |
| 12 m | 24,926,100 |
| 10 m | 28,126,100 |

The 22 m points used the candidate driver's finite-tone interface at 13.560 MHz. All other points used WsprryPi's bounded Test Tone.

![Meter-indicated bare Raspberry Pi 5 RP1 GPIO4 power versus frequency for four nominal drive settings, with solid lines for the first pass and dashed lines for the second.](../_static/images/output/pi5-rp1-gpio4-power-frequency.png)

*Power versus frequency setting.* The equally spaced band labels correspond to the carriers in the table. At 12 mA, the mean across both passes was **26.8 mW** on 630 m, **24.5 mW** on 20 m, and **22.4 mW** on 10 m.

![Meter-indicated bare Raspberry Pi 5 RP1 GPIO4 power versus nominal drive for the 13 tested bands, with solid lines for the first pass and dashed lines for the second.](../_static/images/output/pi5-rp1-gpio4-power-drive.png)

*Power versus GPIO drive setting.* The indicated power rose with each increase in nominal drive at all 13 carriers in both passes. The largest absolute difference between matching point means was **0.10 mW**.

## Si5351 output

### Synthesis limits and drive

The Si5351 planner has numeric limits of 7,812.5 Hz and 200 MHz. The selected module, reference, frequency plan, and band qualification further constrain operation. The [Si5351 transmitter settings](../User_Interface/Setup/Transmitter/index.md#si5351) select the **TX Output**. **Power Level** values 1, 2, 3, and 4 select nominal drive of 2, 4, 6, and 8 mA, respectively. The saved level does not indicate active RF power or set the reported WSPR dBm.

### Measured bare-Si5351 power

The sensor measures total input power, which can include harmonics. The sweep includes no fixture-loss correction, baseline subtraction, or uncertainty estimate. Neither these measurements nor the GPIO measurements establish guaranteed output power, filtered antenna power, or emissions compliance.

The graphs show a bare **QRP Labs Rev. 6 Si5351A module with a 25 MHz TCXO** controlled by a **Pico 2 W**. Lee Bussy [AA0NT] recorded the sweep on **24 November 2026 (UTC)**. A coax adapter connected **CLK0** to an **HP 8482A power sensor** on an **HP 437B power meter**. The sweep covered 14 carriers at **2, 4, 6, and 8 mA**, for 56 points. The meter applied the sensor calibration factor for each carrier, and two readings were averaged per point. See the [original Si5351 sweep in WsprryPico](https://wsprrypico.readthedocs.io/en/devel/reference/output.html#measured-bare-si5351-power).

The graphs show meter-indicated power at the sensor input, including any harmonics.

| Band | Test RF carrier (Hz) |
| --- | ---: |
| 2200 m | 137,500 |
| 630 m | 475,700 |
| 160 m | 1,838,100 |
| 80 m | 3,570,100 |
| 60 m | 5,366,200 |
| 40 m | 7,040,100 |
| 30 m | 10,140,200 |
| 20 m | 14,097,100 |
| 17 m | 18,106,100 |
| 15 m | 21,096,100 |
| 12 m | 24,926,100 |
| 10 m | 28,126,100 |
| 6 m | 50,294,500 |
| 2 m | 144,490,500 |

![Meter-indicated bare Si5351 CLK0 power versus frequency, with one curve for each of the four nominal drive settings.](../_static/images/output/pico2w-bare-si5351-power-frequency.png)

*Power versus frequency setting.* The equally spaced band labels correspond to the carriers in the table. At 8 mA, the mean indication was **20.1 mW** on 630 m, **19.4 mW** on 20 m, and **16.6 mW** on 2 m.

![Meter-indicated bare Si5351 CLK0 power versus nominal drive setting, with one curve per tested band from 2200 m through 2 m.](../_static/images/output/pico2w-bare-si5351-power-drive.png)

*Power versus Si5351 drive setting.* The indicated power rose with each increase in drive at all 14 carriers. The 2 m carrier had the lowest indication at every drive setting.
