# Device-owned scheduling

Choose the device beside the Setup tabs, then open **Solar**. The same controls manage **This Pi** and a verified paired Pi. Confirm the selected Pi’s identity before editing. That Pi runs the schedule, even when a controller is used to edit it.

The Pi keeps its schedule when **Transmit** is off. Turn **Transmit** on when you want the Pi to use the schedule. Closing the browser does not affect it.

Upgrading a version 3 transmitter preserves its timing and frequency settings and starts it with **Transmit** off.

## Save a schedule

Changes in **Solar** stay in a draft until you choose **Save schedule**. This lets you set the periods, angles, and frequencies together before the Pi uses them. The Pi continues to use its saved schedule while you edit.

Before editing, check the selected Pi’s mode and grid in **Setup → Signal Setup**.

- **This Pi** — Check **Station Identity → Grid Locator** and the signal mode. Wait for any changes to save.
- **Paired Pi** — Choose **Read saved settings**. Check **Operation → Mode** and **WSPR → Grid Square**. If you edit them, choose **Save this Pi’s settings**.

1. Open **Setup → Solar**. In **Solar Scheduling**, leave **Enable Solar scheduling** off to use Signal Setup throughout the day. WSPR repeats the frequency list in order. QRSS, FSKCW, and DFCW use the timing and frequency settings in Signal Setup. If you leave the switch off, skip to step 4.
2. Turn on **Enable Solar scheduling** to set different frequencies or allow transmissions only during specific periods. Check the mode at the top, for example **Signal Setup mode: WSPR**. If the mode is wrong, resolve any unsaved scheduling edits before changing the mode in Signal Setup. Reopen **Solar** after saving the new mode.
3. Expand each period you want to use, enable it, and enter any frequency overrides. Check all four headings and review the entries, including those in disabled periods.
4. If you changed the schedule, choose **Save schedule** and wait for **Schedule saved**. The editor automatically reloads the settings from the selected Pi. Saving leaves **Transmit** and the boot setting unchanged.

To abandon a draft, choose **Cancel**. This immediately requests the Pi’s saved settings without sending a save or asking for confirmation. A successful read replaces the scheduling draft, including invalid entries. If the read fails, the entries stay on the page. If the connection changed, reconnect and reopen **Solar** to verify the Pi before editing again.

Before disabling Solar scheduling, check the WSPR list in Signal Setup. If it contains only `0`, every WSPR slot will be skipped. Turn off **Enable Solar scheduling** and choose **Save schedule**. The Pi keeps the Solar period settings for later use.

![Solar Scheduling with Enable Solar scheduling off and instructions for editing Basic frequencies in Signal Setup](basic.png)

## Solar periods and frequency inheritance

The Pi calculates sunrise and sunset from the center of its saved Maidenhead grid. The **Station Setup** hint refers to the [station identity](../Signal_Setup/wspr.md#station-identity) in Signal Setup. Use a four- or six-character locator such as `EM18` or `EM18IG`. A saved grid change applies to subsequent solar calculations without another schedule save. If the grid is missing, invalid, or still set to `ZZ99`, solar scheduling waits. The Pi never substitutes a previous schedule location, the controller’s grid, or the browser’s location.

Each heading shows the period’s current setting, for example **Day: Enabled** or **Evening Gray Line: Disabled**. The heading updates as you edit. Choose **Save schedule** to store the changes. Enabling a period leaves **Transmit** unchanged.

- **Day** and **Night** each have an **Allow transmissions** switch.
- **Morning Gray Line** and **Evening Gray Line** each have a **Use this period** switch. Set **Sun’s Lower Angle (°)** and **Sun’s Upper Angle (°)** between −90 and +90, with up to three decimal places. The lower angle must be smaller. The period includes the lower limit and ends at the upper limit.

The Pi checks the sun’s elevation at each scheduled start. An enabled gray-line window takes precedence over **Day** and **Night**, even when both are disabled. Outside those windows, the Pi uses **Day** or **Night**. If all four periods are disabled, the Pi waits.

### WSPR

All four periods use **Frequency Profile**, [Random Offset](../Signal_Setup/wspr.md#random-offset), and [Planning Mode](../Signal_Setup/wspr.md#planning-mode) from **Signal Setup**, even with a separate frequency list for each period. On **This Pi**, wait for changes to save automatically. On a paired Pi, open **WSPR**, edit **Frequency Profile**, **Use Random Offset**, or **Planner Preference**, and choose **Save this Pi’s settings**.

Clearing the Basic frequency list in [Signal Setup](../Signal_Setup/wspr.md#wspr-transmission-plan) saves `0` whether Solar scheduling is on or off. This skips every Basic slot and every Solar slot that inherits the Basic list. Leave a period’s **WSPR Frequencies** blank to use that list, including skips and band preferences. Enter a list in the period to override it. Both fields use the same [frequency and filter pin syntax](../Signal_Setup/wspr.md#frequencies).

To transmit only on 20 meters during the evening gray line, keep **Transmit** off while setting up the schedule.

1. Turn on **Enable Solar scheduling**, disable **Day**, **Night**, and **Morning Gray Line**, and enable **Evening Gray Line**. Enter `20m` in that period’s **WSPR Frequencies**.
2. Choose **Save schedule** and wait for **Schedule saved**.
3. In **Signal Setup**, clear the Basic frequency list and let the change save on **This Pi**, or choose **Save this Pi’s settings** on a paired Pi. Any period you later enable without its own list will skip its slots.
4. Verify the saved settings before turning **Transmit** on.

![Solar schedule with only Evening Gray Line enabled, lower and upper angles of −6° and 6°, and 20m in WSPR Frequencies](solar-evening.png)

A new period list copies the station’s band preferences. An existing list keeps its own preferences when the station defaults change. To follow the current station defaults again, clear the period list and choose **Save schedule**.

Check any period that uses `60m` before changing **Frequency Profile**. With the default band preference, **Existing/Common** selects a USB dial of 5,287,200 Hz and **WRC-15** selects 5,364,700 Hz. To keep a period on a specific dial regardless of the station profile, enter `60m:legacy`, `60m:wrc15`, or the dial frequency in hertz.

If only the web interface was updated, an older Pi scheduler can still use the profile stored with a period list. Saving an edited WSPR schedule copies the current station profile to every period with its own list. Update the scheduler on the transmitting Pi so later profile changes apply without another schedule save.

For example, use `20m` for **Day**, `40m` for **Night**, and `30m` for both **Morning Gray Line** and **Evening Gray Line**. Include the `m` in every band name. The entries `20`, `40`, and `30` mean hertz and fall below the transmitter range. To select a filter for one entry, use a value such as `20m@5H` if BCM GPIO5 is available and wired for active-high selection.

### QRSS, FSKCW, and DFCW

Leave **CW Base Frequency (Hz)** blank to use the saved CW base. An override sets the QRSS carrier, FSKCW space frequency, or DFCW dot frequency for that period. Enter positive hertz with up to nine decimal places and omit trailing fractional zeros. All three CW modes share one base override per period. The saved [CW message and timing](../Signal_Setup/cw.md) still apply. FSKCW and DFCW also use the saved shift.

Switching between WSPR and CW hides the other mode’s frequency fields and preserves their values.

## Observe and recover

Open [Operation](../../Operations/index.md) and check the selected Pi’s transmission status. For a paired Pi, choose **Read status**. A saved schedule may still be waiting for the next start, a valid location, or a synchronized station clock. A successful save does not confirm that a transmission occurred.

### Correct a rejected schedule

Keep the page open. Correct the highlighted entries, including any in disabled periods. The editor keeps invalid entries available for repair without requiring the period to transmit. If the periods are hidden, turn on **Enable Solar scheduling** to find the errors. If the Pi rejects a save, check the station log for details. The log uses `morning` for **Morning Gray Line** and `evening` for **Evening Gray Line**. A WSPR slot number counts entries from 1, including skips. If editing is paused, reconnect and reopen **Solar** in the same page. Review the retained entries before saving again.

### Check an interrupted save

If **Schedule saved** appears but the editor cannot reload station settings, the Pi confirmed the write. Reconnect and reopen **Solar** in the same page to load the saved schedule. Do not repeat the save.

If the result is unconfirmed, keep the page open. **Cancel** is unavailable while the save is unresolved.

1. Choose **Check save status**. This looks up the original request without sending another save. A result for an earlier request cannot confirm the current draft.
2. If prompted, choose **Compare settings** and compare the Pi’s saved values with your entries. Choose **I reviewed these settings** after checking them. Acknowledging the comparison does not save the draft.
3. If editing resumes, check which entries still need to be saved. If **Saved values changed** appears, follow the conflict steps below.

### Resolve a settings conflict

A save in another editor can change the station settings while a schedule draft is open. **Draft mode** identifies the mode used to create the retained draft. It may differ from the Pi’s current mode. Copy any entries you need before choosing **Cancel**. Once the current settings load, check the mode, reapply the intended edits, and save.

### Keep drafts when switching devices

Switching devices retains each Pi’s valid or invalid draft in the open page. Changing identity, boot, pairing, or capability pauses editing until a fresh verified read. Unavailable Pis with scheduling drafts or earlier requests remain selectable for read-only review. Selecting such an entry does not reconnect or send settings. These browser drafts do not survive a reload. The Solar tab and the other Pi settings editors retain separate drafts.

The Solar tab retains at most 64 target editing entries in the open page. If device changes fill that cache, a new target stays unavailable and existing entries remain intact. Return to retained devices to resolve or copy needed drafts before reloading. No save is sent by reaching the limit.

If the device is busy, keep the page open and wait for the current request to finish. Loss of contact does not prove output stopped. Use the separate output-stop workflow and verify its current observation when immediate shutdown is needed.

## Pico scheduling

For a supported Pico, Scheduling exposes its existing WSPR recurrence, WSPR periods/phases and gray-line controls with their own reads, saves, and activation feedback. WSPR recurrence and keyed-message recurrence are independent; there is no combined master switch. The verified adapter cannot read or edit the independent keyed-message schedule state, so that state remains unavailable here; use the Pico’s own controls.

The Pi’s period frequency lists are unavailable on Pico. The controller does not emulate them with sunrise writes. Unsupported controls stay unavailable, and reading or selecting a Pico does not change its schedule or output ownership. See [device selection and resource recovery](../index.md#choose-and-edit-a-device) before switching devices or reviewing an unknown Pico write.
