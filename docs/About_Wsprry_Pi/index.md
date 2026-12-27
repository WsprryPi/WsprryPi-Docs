# About WsprryPi

WsprryPi creates a low-power WSPR beacon using a Raspberry Pi. It can generate a square-wave RF clock through a General-Purpose Input/Output (GPIO) pin or control an external Si5351 clock generator. Raspberry Pi 5 GPIO output uses the independently installed RP1 GPCLK driver.

Connect the generated output through a [Low-Pass Filter to remove harmonics](https://www.nutsvolts.com/magazine/article/making\_waves\_), then to an appropriate antenna.

:::{warning}
Do not use WsprryPi without an appropriate low-pass filter. Unfiltered output can create harmonic interference on other bands.
:::

Before choosing hardware, read [What you need](../requirements.md). Check the [band qualification table](../Advanced_Operations/output.md#band-qualification) for the selected output, clock profile, and mode.

## Raspberry Pi model compatibility

Compatibility depends on both the Raspberry Pi model and transmitter type.

| Model | GPIO | Si5351 |
| --- | --- | --- |
| Raspberry Pi 1 Model B | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 1 Model A | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 1 Model B+ | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 1 Model A+ | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 2 Model B | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 3 Model B | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 3 Model B+ | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 3 Model A+ | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 4 Model B | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 5 | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi Zero | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi Zero W | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi Zero 2 W | <span class="compatibility-status compatibility-status--tested">Tested</span> | <span class="compatibility-status compatibility-status--tested">Tested</span> |
| Raspberry Pi 400 | <span class="compatibility-status compatibility-status--untested">Untested</span> | <span class="compatibility-status compatibility-status--untested">Untested</span> |
| Raspberry Pi 500 | <span class="compatibility-status compatibility-status--untested">Untested</span> | <span class="compatibility-status compatibility-status--untested">Untested</span> |
| Raspberry Pi 500+ | <span class="compatibility-status compatibility-status--untested">Untested</span> | <span class="compatibility-status compatibility-status--untested">Untested</span> |

- <span class="compatibility-status compatibility-status--tested">Tested</span>: WsprryPi operation has been recorded on this model and transmitter type.
- <span class="compatibility-status compatibility-status--untested">Untested</span>: The hardware is expected to support this transmitter type, but model-specific operation has not been recorded.
- <span class="compatibility-status compatibility-status--unsupported">Not supported</span>: WsprryPi cannot use this transmitter type on the model.

## Compute Module compatibility

Compute Modules retain the GPIO and I2C capabilities of their corresponding Raspberry Pi generation, but they do not include GPIO headers. Their carrier board must route the connections required by the selected transmitter. Although these configurations are untested, they are expected to work; check the carrier board and selected backend requirements before use.

## Raspberry Pi Pico incompatibility

Raspberry Pi Pico boards are microcontrollers and cannot run the Linux WsprryPi application or its GPIO and Si5351 backends. A Pico 2 W running WsprryPico firmware schedules and executes its own transmissions. WsprryPi can manage its settings and native schedules through USB or a supported network management connection. Fleet can manage several devices. See [Add a WsprryPico](../Install/pico.md) for preparation and Pi setup. Standalone Pico use, hardware limits, and firmware details are in the companion [WsprryPico manual](https://wsprrypico.readthedocs.io/en/devel/).

## GPIO clock profiles

The GPIO hardware falls into three groups: the original Pi 1 family, Pi 2–4, and Pi 5. The SoC or package determines the oscillator frequency and GPIO clock source; Pi 2–4 do not all use the same PLLD frequency.

In the table, **SoC** means system-on-chip and **CM** means Compute Module. Clock frequencies are nominal.

| Pi models | SoC or package | GPIO clock source | Oscillator |
| --- | --- | --- | --- |
| Pi 1 A/A+/B/B+; Zero/Zero W; CM1 | <a href="https://www.raspberrypi.com/documentation/computers/processors.html#bcm2835">BCM2835</a> | 500 MHz PLLD | 19.2 MHz |
| Pi 2 B (original revisions) | <a href="https://www.raspberrypi.com/documentation/computers/processors.html#bcm2836">BCM2836</a> | 500 MHz PLLD | 19.2 MHz |
| Pi 2 B (revision 1.2); Pi 3 B; CM3 | <a href="https://www.raspberrypi.com/documentation/computers/processors.html#bcm2837">BCM2837</a> | 500 MHz PLLD | 19.2 MHz |
| Pi 3 A+/B+; CM3+ | <a href="https://www.raspberrypi.com/documentation/computers/processors.html#bcm2837b0">BCM2837B0</a> | 500 MHz PLLD | 19.2 MHz |
| Zero 2 W | <a href="https://www.raspberrypi.com/documentation/computers/processors.html#rp3a0">RP3A0</a> (BCM2710A1 die) | 500 MHz PLLD | 19.2 MHz |
| Pi 4 B; Pi 400; CM4/CM4S | <a href="https://www.raspberrypi.com/documentation/computers/processors.html#bcm2711">BCM2711</a> | 750 MHz PLLD | 54 MHz |
| Pi 5 | <a href="https://www.raspberrypi.com/documentation/computers/processors.html#bcm2712">BCM2712</a> / RP1 GPIO | 200 MHz PLL_SYS | 50 MHz |

## Attribution

This idea likely originated with Oliver Mattos and Oskar Weigl at the PiFM project. While the website is no longer online, the Wayback Machine has [the last known good version]( http://web.archive.org/web/20131016184311/http://www.icrobotics.co.uk/wiki/index.php/Turning_the_Raspberry_Pi_Into_an_FM_Transmitter).

The icrobotics.co.uk website still hosts the original PiFM code. However, I suspect the domain has fallen into disrepair and may be unsafe, and I will not provide direct links here. Use the URL above to view the site; if the code disappears, I have [saved it here](https://github.com/WsprryPi/WsprryPi/raw/refs/heads/main/historical/pifm.tar.gz).

After a conversation with Bruce Raymond of TAPR, I forked @threeme3's repo and added rudimentary installation capabilities and orchestration. Version 1.x of this project was a fork of threeme3/WsprryPi (no longer on GitHub), licensed under the GNU General Public License v3 (GPLv3). The original project is no longer maintained.

In late 2024, George [K9TRV] of TAPR contacted me with questions about using WsprryPi on the Pi 5. The conversation led me to discard the original code in favor of a more modern, extensible, and maintainable base.

As of Version 2.0+, all of the original code has been replaced with my own; it is no longer a derivative work, and I have released it under the MIT license.

My goal, and where you will validate my success, is to let you execute one command on your Pi to install and run the WsprryPi software. If you are lucky and have been living right, a radio wave will hit the cosmos and be received [somewhere else](https://wsprnet.org).
