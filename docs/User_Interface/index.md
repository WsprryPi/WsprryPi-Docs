# User Interface

The web interface is the primary day-to-day control surface for WsprryPi. It provides configuration, status, logs, and recent spots in one responsive layout.

```{toctree}
:maxdepth: 1
:hidden:

Setup Overview <Setup/index>
Configure Transmitter <Setup/Transmitter/index>
Configure WSPR and CW <Setup/Signal_Setup/index>
Device-owned Scheduling <Setup/Scheduling/index>
Configure Device I/O <Setup/Pi_IO/index>
```

For a new station, follow [Your first WSPR transmission](../first_transmission.md). On an installed station:

- Open [Setup](Setup/index.md) to select the device and edit its settings.
- Use [Operation](Operations/index.md) to start, monitor, or stop transmissions.
- Check [Spots](Spots/index.md) for reception reports and [Logs](Logs/index.md) for diagnostic records.
- Open [Maintenance](Maintenance/index.md) for recovery, test tones, updates, and support bundles.

![Operation with transmission paused, the reboot policy disabled, and the next WSPR dial frequency displayed](overview.jpg)

## Browser requirements

Use a current Chrome, Edge, Firefox, or Safari browser with JavaScript enabled. The interface is validated in Chromium; compatibility with every browser or embedded web view has not been verified. Internet Explorer and EdgeHTML are not supported.

An open page continues using its loaded interface until you refresh it. Before choosing **Refresh** in the **UI refresh required** dialog or reloading the page, check the save status and resolve any unsaved changes. Wait for valid changes to show **Saved**, and correct errors or copy drafts you want to keep. Choose **Cancel** if you are not ready to refresh. A reload may discard transient drafts; it does not reset saved settings.

## Navbar

The navbar provides page links, controller connection status, and theme controls at the top of the page.

### Transmission Indicator

![Operation connection badges for disconnected, connecting, live link connected, and transmission in progress](Transmission_Indicator.jpg)

The controller-status badge shows the application connection and transmission state:

- **Red:** Indicates the web page is disconnected from the application. The page has just opened, and the WebSocket connection has not yet been negotiated. If it remains red, the daemon may not be running.
- **Orange:** Indicates the web page is negotiating the connection to the application.
- **Yellow/Gold:** Indicates the web page is connected to the application, but no transmission is in progress.
- **Green:** Indicates a transmission is in progress.

### Main Application Links

![WSPR Navbar Links](Navbar.jpg)

- **Operation:** The landing page and main view for active operations.
- **Setup:** Configure the transmission parameters and hardware interface.
- **Logs:** View the WsprryPi logs via a live interface to the Pi's `journald` daemon.
- **Spots:** Open reception-report resources for WSPR or QRSS.
- **Maintenance:** Configuration recovery, test-tone controls, update checks, and support-bundle creation.

#### Spots Menu

![The Spots menu with WSPR spots and QRSS Plus choices](Spots_Menu.jpg)

The **Spots** menu provides two reception-report destinations:

- **WSPR spots:** Opens the WsprryPi Spots page in the current browser tab. This page shows recent WSPR reception reports for your callsign.
- **QRSS Plus:** Opens the external [QRSS Plus](https://swharden.com/qrss/plus/) website in a new browser tab.

#### WsprryPi Links Dropdown

![WSPR Links](Links.jpg)

Four links are available here:

- **Documentation:** This documentation, hosted at Read the Docs.
- **GitHub:** The main GitHub organization, containing all of the repositories supporting this project.
- **TAPR:** TAPR is a non-profit 501(c)(3) organization of amateur radio (“ham”) operators who are interested in advancing the state of the radio art.  TAPR offers pre-built Pi HATs for WsprryPi in their store, among other items.
- **WSPRNet Database:** The WSPRnet database interface, where you may perform lookups on WSPR reports.

### Web Page Mode

Use the theme switch in the navbar to change the appearance. The same paused station appears below in light mode on the left and dark mode on the right.

![Diagonal split of the Operation page showing the same station in light and dark modes](dark-theme.jpg)

## Card Header

Each page contains a card with a shared header area. The header is the shaded region at the top of the main content card.

### Card Info

Contextual information about the current page appears on the left side of the card header.

#### Server Control

On the top right side before the clock are server control icons:

![Server Control Buttons](Server_Control.png)

The icon on the left reboots the Raspberry Pi. When selected, the transmission LED, if configured, flashes twice and the system reboots.

The icon on the right powers off the Raspberry Pi. When selected, the transmission LED, if configured, flashes three times and the system shuts down immediately. In many setups, you need to remove and reapply power before the Pi can start again.

#### Clock

The clock at the right of the card header shows local time and UTC.

## Application Pages / Card Bodies

The card body contains the page-specific controls and data. You may need to scroll to see all options. The layout is responsive and is intended to remain usable on both phones and desktop browsers.

In ordinary Setup on **This Pi**, valid edits save automatically. Check the card header for the save result and any fields that need attention. For a paired Pi, select **Save this Pi’s settings** to save edits. The [Solar](Setup/Scheduling/index.md) tab saves valid changes automatically on both local and paired Pis. Wait for **Saved** before leaving the tab. This leaves **Transmit** unchanged.

Information related to each page follows.

## Local control and remote ownership

Each transmitter runs its own schedule. **Enable** controls the selected Pi’s native recurrence. Fleet management, pairing, and browsing do not select a transmitter backend or dispatch occurrences. Existing ownership, time readiness, and confirmed output cleanup still govern local admission.

For a selected Pico, **Native schedule safety** provides **Read device status**, **Stop native schedules**, and **Read stop status**. A confirmed stop disables both saved WSPR and keyed-message schedules and confirms inactive, unowned output. Read saved settings before explicitly enabling a schedule again. Console STOP remains a separate local safety control.

If stop is refused or its reply is lost, output is unknown. Read stop status; do not replay the mutation. If management is unavailable, use the Pico’s local USB Console recovery procedure. Draft settings remain separate from stop.

See [Fleet setup](Setup/index.md#pi-and-pico-fleet-setup) for management connections and [Solar for a Pi or Scheduling for a Pico](Setup/Scheduling/index.md) to review the selected device’s schedule.
