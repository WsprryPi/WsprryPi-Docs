# What you need

Choose an output and gather the hardware for that path. Leave the transmitter disconnected during installation.

## Choose an output

| Output | What to prepare | Details |
| --- | --- | --- |
| Raspberry Pi GPIO | A compatible Pi and a filtered, DC-blocked, protected GPIO RF path | [Model compatibility](About_Wsprry_Pi/index.md#raspberry-pi-model-compatibility) and [RF wiring](Advanced_Operations/rf_electrical.md) |
| External Si5351 | A compatible clock-generator board, the correct reference settings, I2C wiring, and a suitable RF path | [Transmitter configuration](User_Interface/Setup/Transmitter/index.md#si5351) |
| WsprryPico | An installed Pi controller, a Pico 2 W running compatible firmware, and USB or a prepared network connection | [Add a WsprryPico](Install/pico.md) |

A model marked **Tested** does not qualify every band or mode. Check the [band qualification table and its numbered notes](Advanced_Operations/output.md#band-qualification) for the selected output. Pi qualification does not qualify Pico output.

### Raspberry Pi GPIO

GPIO4 is on header pin 7. GPIO20 is on header pin 38. Check the supported route for your model before wiring.

GPIO output on a Raspberry Pi 5 or Compute Module 5 requires the RP1 GPCLK driver. On supported new stations, the WsprryPi installer installs it automatically. Restart the Pi and select the pin that matches your wiring. Si5351 output does not require RP1 GPCLK. The driver is optional and will not conflict with Si5351 operation when installed and idle. A fresh installation leaves output disabled and neither pin selected. See [RP1 GPCLK](Advanced_Operations/rp1_gpclk.md).

### Si5351 clock generator

Match the reference frequency to the crystal on your board. Two common options are listed below.

- [Adafruit Si5351 Clock Generator Breakout](https://learn.adafruit.com/adafruit-si5351-clock-generator-breakout/overview) - This board uses a 25 MHz crystal.
- [QRP Labs Si5351A Synthesizer](https://www.qrp-labs.com/synth.html) - This kit is supplied with a 27 MHz crystal and supports optional TCXO configurations.

For header I2C, use GPIO2 (SDA) and GPIO3 (SCL). For USB adapters, follow the [Linux](Install/linux_si5351.md) or [macOS](Install/macos_si5351.md) setup guide.

## Prepare the Pi

- A Raspberry Pi, an SD card, and a regulated power supply with good ripple suppression. Supply ripple can produce unwanted signals 100 Hz or 120 Hz from the carrier.
- Raspberry Pi OS Bookworm or Trixie, Lite or Desktop, 32-bit or 64-bit, with internet access and command-line access through SSH or a local console.
- For web operation only, a computer or phone with a [supported browser](User_Interface/index.md#browser-requirements) and access to the Pi's directly connected network.
- Synchronized UTC on the Pi. Both the core-only and web installations require Chrony. APT installs it automatically. {ref}`Verify clock synchronization <configure-and-verify-chrony>` before transmitting.

The full installation includes the web interface. A [core-only installation](Install/index.md#core-only) supports [direct CLI operation](Command_Line_Operations/quick_start.md) on the Pi or management from a separate controller. Review [System Changes](Install/index.md#system-changes) before installing on a Pi that already runs other services.

## Prepare the station and RF path

Have the station callsign, Maidenhead locator, intended band, and reported WSPR power ready. Reported power is message content; it does not set or measure actual RF output. Choose settings appropriate to the station and its operating authorization.

```{warning}
Do not connect an antenna directly to an unfiltered GPIO RF pin. Prepare suitable
filtering, DC blocking, isolation, and electrical protection before transmission.
Do not connect amplifier keying inputs or a resistive dummy load directly to GPIO.
Read the RF and Electrical Reference before wiring.
```

Use the [RF and Electrical Reference](Advanced_Operations/rf_electrical.md) to prepare a suitable test path. For on-air use, prepare an appropriate antenna and filtering for the selected band. Changing bands may require a different filter; software configuration does not verify the filter or measure emissions.

## Install and continue

[Install or update](Install/index.md) includes commands for a fresh installation, APT enrollment, and existing nodes.

After installation, follow [Your first WSPR transmission](first_transmission.md).
