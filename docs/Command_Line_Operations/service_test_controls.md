# Service, GPIO, and Test Controls

## Service and GPIO Controls

- `--no-web`  
  Disable browser listener operation. With the installer’s `--no-web` option, Apache/PHP and the browser service are omitted; the backend and maintenance worker remain available. This does not disable device management transports.

- `--history-observation`\
  Enable the local observation socket on a supported Linux transmitter backend. The option is off by default. Supply the flag once, without a value. It applies to this process and has no saved setting.

- `-w`, `--web-port <port>`  
  HTTP REST API port (default: 31415).

- `-k`, `--socket-port <port>`  
  WebSocket port (default: 31416).

- `-l`, `--led_pin <gpio>`  
  Set TX LED GPIO.

- `--led-pin <gpio>`  
  Alias for LED pin.

- `--use-led`, `--no-led`  
  Enable or disable LED.

- `-s`, `--shutdown_button <gpio>`  
  Set shutdown button GPIO.

- `--shutdown-button <gpio>`  
  Alias.

- `--use-shutdown`, `--no-shutdown`  
  Enable or disable shutdown monitoring.

---

## Configure Wsprry Insights observations

For a packaged station, follow [Forward station history](../Install/index.md#forward-station-history) and use [Setup → Wsprry Insights](../User_Interface/Setup/index.md#wsprry-insights) to manage forwarding. The following procedure enables local observations with an administrator-owned service override. Check that the installed transmitter lists `--history-observation` in its help and verify the account prerequisites.

- The local non-login account `wsprry-history-reader` has its own primary group and belongs to `wsprry-history-observe`. The packaged reader runs without journal access.
- The local non-login account `wsprry-history-forwarder` has a different UID and primary group. Keep it out of `wsprry-history-observe` and `systemd-journal`.
- The standard `wsprrypi.service` runs as root with group `www-data` and umask `0077`. Keep the reader separate from existing service and operator accounts. Only its exact UID may read the observation socket.

1. Run `systemctl cat wsprrypi.service` and identify the effective `ExecStart`. Keep the active executable and all existing arguments. Review saved **Enable on Boot** and **Enable scheduling** before planning the backend restart. Finish any active transmission and make sure the station is safe to restart.
2. Check the existing drop-ins for `--history-observation`. If the effective command already includes it, keep the existing configuration and check the socket as described in step 4. For an administrator-managed setup, create a separate drop-in. The installer manages `60-history-observation.conf`.

   ```bash
   history_dropin_dir=/etc/systemd/system/wsprrypi.service.d
   sudo mkdir -p "$history_dropin_dir"
   sudoedit "$history_dropin_dir/70-local-observation.conf"
   ```

3. Clear the previous `ExecStart` in the drop-in, then set it to the existing command with `--history-observation` appended. This example uses the standard installed backend.

   ```ini
   [Service]
   ExecStart=
   ExecStart=/usr/local/bin/wsprrypi -J --state-directory /var/lib/wsprrypi/application-state --history-observation
   ```

4. Apply the change during the planned restart. Check the service status, then check that `/run/wsprrypi-observation/producer.sock` exists. The configured Wsprry Insights reader must also confirm it can connect to the expected backend.

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart wsprrypi.service
   systemctl status wsprrypi.service
   ```

If the socket is absent or the reader cannot connect, use [Wsprry Insights observation troubleshooting](../Advanced_Operations/configuration_troubleshooting.md#wsprry-insights-observations-are-missing). Before collecting observations on a new station, [initialize local History](#initialize-local-history).

To disable observations, remove the flag from the override. If this was the only customization, remove the drop-in created for it. Reload systemd and apply the change during a planned backend restart.

---

## Test Tone

- `-t`, `--test-tone <frequency>`  
  Generate a continuous RF tone. Enter a positive whole-number frequency in hertz, or add an `Hz`, `kHz`, `MHz`, or `GHz` suffix to a decimal value that resolves to whole-number hertz. Scientific notation and fractional-hertz results are rejected. A band alias or qualified WSPR preset selects its USB dial plus 1,500 Hz. For example, `--test-tone 20m` targets 14,097,100 Hz with the standard preset. Test Tone omits random placement.

A numeric Test Tone uses the exact requested RF frequency. For example, `--test-tone 14095600` targets 14,095,600 Hz. On the legacy GPIO backend, an unsafe clock-divider boundary causes the request to fail. A successful start reports the synthesis target. Use an independent measurement to verify the actual RF frequency.

An admitted numeric tone outside the amateur-band catalog leaves the band selector inactive unless the frequency includes an explicit GPIO suffix. To drive a selector, append `@<gpio>H` for active-high or `@<gpio>L` for active-low. A suffix such as `@17` defaults to active-low. The selector uses a BCM GPIO number from 0 through 27 on builds with ancillary GPIO support. Choose a pin free of conflicts with RF output, the TX LED, the shutdown button, and amplifier control. The existing [frequency overrides](transmitter_backends.md#experimental-frequency-policy) and backend checks still apply.

For clock-error measurements, see [Interpreting Test Tone Measurements](../Advanced_Operations/timing_calibration.md#interpreting-test-tone-measurements).

---

## Notes

- Direct CLI options are transient. Saved service settings use SQLite; listener edits require backend restart. See [Saved Settings and Local Maintenance](saved_settings.md).
- Some advanced features are CLI-only.
- Root privileges (`sudo`) are required for RF output.

## Initialize local History

On a Linux transmitting Pi, start the backend with the bare `--history-observation` option. On a new station with no History store, initialize it once while the backend is running.

```sh
sudo wsprrypi history-enrollment \
  initialize
```

A Pi that records only its own transmissions can use this command without a Pico or a UDP log collector. An enrolled Pico shares the local History storage allocation with the Pi. The read-only History socket and the collector forwarding setting have separate roles. [Forward station history](../Install/index.md#forward-station-history)
