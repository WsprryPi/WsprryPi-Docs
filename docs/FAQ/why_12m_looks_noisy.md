---
orphan: true
---
(why_12m_looks_noisy)=
# GPIO Band Capabilities and Signal Quality

Direct GPIO RF is not equally usable on every band. Testing with the 500 MHz and 750 MHz PLLD clock profiles showed that qualification is specific to the band and clock profile, rather than determined by a simple upper-frequency limit.

:::{important}
WSPR qualification requires usable modulation and repeatable WSPR decoding. A steady carrier alone does not prove that a GPIO signal is usable for WSPR.
:::

## Current Qualification Status

Check the [band qualification table and numbered notes](../Advanced_Operations/output.md#band-qualification) for the selected output, clock profile, and mode. WsprryPi checks the requested RF frequencies for both named bands and numeric entries. This applies to scheduled operation, command-line operation, and Test Tone.

Both legacy GPIO profiles block WSPR on 12 m and 6 m by default. On 6 m, the Pi 4 qualifies for TONE, QRSS, FSKCW, and DFCW. The Pi 5 uses RP1 and qualifies for all five modes on 12 m. The Si5351 has its own qualification results.

Testing on bands above and below 12 m showed that the limitation is not a monotonic frequency ceiling. Divider selection and fractional scheduling interact differently at different requested frequencies.

These are backend qualification results, not guaranteed RF specifications for every Raspberry Pi or station. Oscillator accuracy, drift, phase noise, harmonics, spurs, output power, and the attached RF chain remain hardware-specific.

## Legacy GPIO WSPR measurements

The GPIO backend synthesizes frequencies by switching between integer divider states so their time average produces the requested WSPR tones. At some frequencies, the measured output showed an unfavorable distribution of energy.

- On 12 m, neither clock profile met the requirement for three consecutive decoded frames.
- On 6 m, the output was spread across a comb instead of being concentrated in one narrow channel. In the conducted measurement, the most useful 20 Hz region contained only about 1.7% of the resolved close-in transmitted power.
- On 2 m, no usable requested-frequency signal was found.

Visible comb teeth do not automatically mean the same failure on every band. At 10 m, more than 99.5% of the resolved close-in power remained within one 20 Hz channel in the tested WSPR captures, and the frames decoded. WSPR qualification therefore depends on usable modulation and decoding. Side products alone do not determine the result.

## Filtering and Calibration

An appropriate band filter is required for any GPIO transmission. Filtering suppresses harmonics and out-of-band switching products, but it cannot turn a dispersed or absent requested-frequency carrier into a qualified WSPR signal. See [Low-Pass Filter Requirements](lowpass-filter-justification.md).

Frequency calibration moves the output toward the intended frequency; it does not cure band-specific synthesis artifacts. Calibration values are specific to the Raspberry Pi and reference used to measure it. Do not copy another station's PPM value as a project default.

Qualification does not authorize unlicensed or unfiltered on-air operation. Use a shielded load and suitable attenuation for bench testing, and comply with the rules that apply to your station.
