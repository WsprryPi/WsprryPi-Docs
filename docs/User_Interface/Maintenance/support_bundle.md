# Create and Share a Support Bundle

Use a support bundle when the maintainer needs diagnostics from a particular Pi. Private delivery through Support Inbox requires a protocol 2 build. Some releases support only part of this procedure. If the controls differ, use the [standalone SSH command](#command-line-alternative).

## Arrange access before sending

- **Initial submission by issue number** — [Open a WsprryPi issue](https://github.com/WsprryPi/WsprryPi/issues/new/choose) or use an existing one. A bug report needs no bundle. Support Inbox controls eligibility for one initial submission. An open issue alone does not guarantee access, and reopening it does not restore a used submission.
- **Private submission** — Contact the maintainer privately for a six-digit PIN. No GitHub account is required. You can still open an issue afterward.
- **Follow-up for an existing issue** — Request a new PIN privately. Start a new bundle and choose the follow-up PIN option even if you have an issue number. The maintainer links the new case to the issue in Support Inbox. If the last transfer was uncertain, [check delivery](#check-delivery) first.

An invitation PIN expires 24 hours after creation or on first redemption, whichever comes first. The maintainer can revoke it earlier. Redemption can consume the PIN even if the transfer fails. Enter all six digits, including leading zeroes, only in **Six-Digit Invitation PIN**. Keep the PIN out of commands, shell history, descriptions, screenshots, logs, and public issues.

**Protect your privacy.** Diagnostics can identify you or your station through callsigns, locators, hostnames, network addresses, settings, and logs. Automatic redaction can miss secrets. Never send credentials. Keep files, private contact details, and transfer links out of public issues. After confirmed delivery, use only the case ID as the public reference to the bundle.

## Create the Bundle

Use your workstation browser to open the Pi's normal HTTP interface on a trusted, directly connected LAN. No local HTTPS setup is required. Someone on the LAN could read or alter the review page, downloaded archive, consent, or PIN over HTTP. Prefer [SSH](#command-line-alternative) on an untrusted network. The Pi handles external HTTPS and needs outbound access to the support policy, support service, and Dropbox, with working certificate verification.

1. Open **Maintenance → Support Bundle** and select **Start support bundle**.
2. Under **How Will You Submit This Bundle?**, choose the method before collection.
   - **Use a GitHub issue number for an initial submission** — Enter the number in **Existing Issue Number**.
   - **Use a private PIN and create a GitHub issue afterward** — Choose this for an optional public report after private delivery.
   - **Use a private PIN for a follow-up or without GitHub** — Choose this for additional diagnostics or private support. For either PIN option, fill in **Problem Description** and **Contact Information**. Describe what changed for a follow-up. Leave the PIN out of both fields.

3. Leave **Actively Probe I²C Bus 1** cleared unless the maintainer requests a scan and the attached devices tolerate active probing. Passive information is collected either way.
4. Choose whether to review the diagnostics before sending. All three downloads are optional.

![Support request with active I²C probing and Encrypt and send without review both off by default](support-bundle.jpg)

## Send without review

Use this option only if you are comfortable sharing the diagnostics without inspecting them first. Dropbox receives the encrypted archive and a readable receipt that may reveal your hostname and issue number.

1. Verify the issue number or private support details. Check **Encrypt and send without review**. For either PIN method, enter the **Six-Digit Invitation PIN** that appears.
2. Select **Create and send** once. Keep the page open while the Pi collects the diagnostics, checks upload availability, and encrypts the bundle. The browser sends the PIN to the Pi only at submission. No files download automatically.
3. Watch for **Sending…** and record the **Case ID** privately. Once submission starts, closing the page does not cancel it. Use **Optional Downloads** to save the encrypted bundle or receipt if needed, then [check delivery](#check-delivery).

The choice applies to this bundle only. If automatic submission stops before sending, follow the displayed instructions to continue manually. Checking availability again does not send the bundle. If the transfer is unconfirmed, check with the maintainer before retrying.

## Review and encrypt

To inspect the diagnostics or keep the bundle local, leave **Encrypt and send without review** cleared. Select **Create readable candidate** and record the **Case ID** privately when collection finishes.

1. To [inspect the manifest and diagnostic files](#review-the-bundle-before-sharing), select **Download readable candidate** and open the `.tar.gz` archive on your workstation. Editing a download leaves the Pi’s copy unchanged. If anything is unsuitable, delete the candidate and collect a new one.
2. Check **I approve this candidate for encryption.** Select **Approve candidate**. The Pi checks **Private Upload Availability** automatically. This check sends no files and does not reserve an issue submission or redeem a PIN.
3. If the check fails, verify the Pi’s internet connection and select **Try again**. If uploads are temporarily disabled, select **Check again** later. If an upgrade is required, use **Download latest version**. Save any files you need before upgrading.
4. When upload is available, check **Encrypt the approved candidate for the WsprryPi maintainer.** Select **Encrypt approved candidate**. The Pi encrypts the approved archive locally and prepares a matching receipt.
5. To keep copies, select **Download encrypted bundle**, **Download receipt**, or both in either order. Keep the encrypted `.tar.gz.age` and matching `.receipt.json` together if you save both. Check your browser’s downloads to confirm that it saved the requested files.

If the availability check expires before encryption or sending, select **Check again**. When availability returns, confirm the action again. For an invitation, reenter the PIN before sending.

## Send both files

Dropbox receives the encrypted archive and a **readable receipt** with the case and artifact IDs, issue URL if supplied, filenames, sizes, and hashes. A filename can reveal the hostname.

1. Verify the **Case ID** under **Approve Candidate** and any issue number under **Send Both Files for Review**. Give separate permission by checking **I agree to send the encrypted bundle and readable receipt to Dropbox.**
2. For an invitation, enter the **Six-Digit Invitation PIN** now. Clearing consent clears the PIN.
3. Select **Send both files** once. The button shows a spinner and **Sending…** while the Pi checks permission and transfers the files. The Pi sends the encrypted archive first and the receipt second. Closing the page does not cancel an active submission. Check [the transfer result](#check-delivery) before taking any further action.

To change methods before sending, save any files you need, select **Delete from Pi**, and start a new bundle. A PIN cannot be used with an issue-bound receipt. Each new bundle requires fresh consent, even for the same issue. Choose one-click submission again or approve the steps individually. Reloading the page or restoring it from browser history clears consent.

## Check delivery

**Confirmed delivery** means both Dropbox content hashes matched. It does not confirm that the maintainer has seen or accepted the files. Keep the case ID and any files you choose to save.

- For an existing issue submitted by number, review the prepared text and select **Copy public comment**. If the browser blocks copying, use **Copy** on the selected text. Select **Open existing GitHub issue**, sign in, and post the comment yourself.
- To open an issue after private delivery, select **Create prefilled GitHub issue**, sign in, and review the public case note. Add a safe summary before posting. The original description and contact details stay in the encrypted archive.
- For a private case or follow-up, give the new case ID to the maintainer privately. No new issue is needed.

WsprryPi does not post to GitHub automatically.

**Stop if delivery is uncertain.** If you see **Transfer unconfirmed** or delivery is interrupted, partial, or uncertain, stop. Decline any retry prompt. Do not request fresh links, switch methods, or send files manually. Keep the case ID and any local copies. Contact the maintainer privately to reconcile both stored objects and check the issue allowance or invitation status before any retry or replacement PIN.

An issue allowance or PIN can be consumed before delivery is confirmed.

- **Issue upload unavailable** — Contact the maintainer. Request a private PIN if another submission is needed.
- **Invitation unavailable** — Contact the maintainer privately. This result alone does not explain why the PIN was refused.
- **Service unavailable or disabled** — Save a local copy if needed and ask the maintainer about availability. If sending had started, treat missing confirmation as uncertain delivery.
- **Protocol incompatible** — Stop and use a supported build or consult the maintainer. Never bypass verification.
- **Local export only** — If you stop before approving delivery, the files remain local. Downloading them does not submit a case.

## Command-line alternative

From a workstation, open an interactive SSH session on the affected Pi. The standalone client collects on the Pi whether WsprryPi is running, stopped, broken, or absent. Leave the service as it is. Missing runtime data can limit diagnostics. The Pi needs sudo access, Bash, curl, sha256sum, Python 3, OpenSSL 3, and outbound HTTPS for the package and delivery. If `age` is missing, the client also needs a verified HTTPS download from the distribution for temporary use.

Both commands download the same temporary program and verify its SHA-256 digest before running it with sudo. Stop on any verification failure. Never bypass the check. If you need help with SSH, ask the maintainer.

(existing-authorized-issue)=
### Initial submission by issue number

Replace `ISSUE_NUMBER` with your WsprryPi issue number before running the command on the Pi.

```bash
bash -c 'set -eu; f=$(mktemp); trap '"'"'rm -f "$f"'"'"' EXIT; curl -fsS --proto "=https" https://support.wsprrypi.net/support-ea58d6eaf004c111b9f368dbdc32a85c5634e0a80e5644b4bd5a9948a93700a7.pyz -o "$f"; echo "ea58d6eaf004c111b9f368dbdc32a85c5634e0a80e5644b4bd5a9948a93700a7  $f" | sha256sum -c -; sudo python3 -I "$f" https://support.wsprrypi.net ISSUE_NUMBER'
```

(private-invitation-without-an-issue)=
### Private submission or follow-up

Use `--invitation` alone, including for a follow-up on an existing issue or before opening a new issue. This form accepts neither an issue nor a PIN argument.

```bash
bash -c 'set -eu; f=$(mktemp); trap '"'"'rm -f "$f"'"'"' EXIT; curl -fsS --proto "=https" https://support.wsprrypi.net/support-ea58d6eaf004c111b9f368dbdc32a85c5634e0a80e5644b4bd5a9948a93700a7.pyz -o "$f"; echo "ea58d6eaf004c111b9f368dbdc32a85c5634e0a80e5644b4bd5a9948a93700a7  $f" | sha256sum -c -; sudo python3 -I "$f" https://support.wsprrypi.net --invitation'
```

### Review and send over SSH

1. For an invitation, enter **Problem description** and **Private follow-up contact** when prompted. Keep the case ID, private directory under `/var/tmp`, and archive path shown in the terminal. Read any collection warnings.
2. Leave **Encrypt this reviewed archive locally?** open. In a second SSH session on the same Pi, enter the full archive path when prompted. List the contents and [review the files](#review-the-bundle-before-sharing), replacing `bundle/README.txt` with each text member you need to inspect.

   ```bash
   read -r -p "Full archive path: " archive
   sudo tar -tzf "$archive"
   sudo tar -xOzf "$archive" bundle/README.txt | less
   ```

3. In the first session, press Enter to decline and keep the readable archive locally, or enter `y` to encrypt the reviewed bytes. Keep both files at the printed paths.
4. At **Send the encrypted file and readable receipt to Dropbox for maintainer review?**, press Enter for local export only or enter `y` to send. For an invitation, type all six digits at the hidden PIN prompt. A blank PIN cancels.
5. [Check delivery](#check-delivery). Each run creates a new case and requires fresh review and consent.

### Collect on a disconnected Pi

If the Pi lacks outbound HTTPS, use local collection. If the standalone collector is installed, run the following on the Pi to collect the information your user account can read. Some system logs require additional permissions. The collector reports gaps in coverage.

```bash
support_dir=$(mktemp -d /var/tmp/wsprrypi-local.XXXXXXXX) &&
  /usr/lib/wsprrypi/collect-support-bundle.sh --output-dir "$support_dir"
```

If Maintenance is available, you can also stop after **Download readable candidate**. For a shell export, keep the readable `.tar.gz`, `.sha256`, and `.result.json` together privately. If neither collector is available or the original snapshot matters, ask the maintainer for help from a connected device. A later standalone run collects a fresh archive.

## Retention on the Raspberry Pi

The Pi retains the browser workflow’s files whether or not you download them. Save the files you need before cleanup. Standalone SSH files are separate.

- Select **Delete from Pi** when you no longer need the retained candidate.
- A retained successful bundle expires automatically after 24 hours.
- Failed and cancelled collection jobs are removed without waiting for the retention period.
- Restarting the daemon removes stale jobs that cannot be resumed.

An interrupted or failed browser download leaves the retained candidate available so you can try again.

## Review the Bundle Before Sharing

You can inspect the archive with your computer's archive application. To review it from a macOS or Linux terminal without extracting it first, set `BUNDLE` to the file your browser downloaded:

```bash
BUNDLE="/path/to/WsprryPi-support-HOST-UTC_TIMESTAMP.tar.gz"
tar -tzf "$BUNDLE" | less
```

To extract it into a new private temporary directory:

```bash
BUNDLE="/path/to/WsprryPi-support-HOST-UTC_TIMESTAMP.tar.gz"
REVIEW_DIR="$(mktemp -d "${TMPDIR:-/tmp}/wsprrypi-support-review.XXXXXX")"
chmod 700 "$REVIEW_DIR"
tar -xzf "$BUNDLE" -C "$REVIEW_DIR" --no-same-owner --no-same-permissions
printf 'Review directory: %s\n' "$REVIEW_DIR"
```

Each repeat creates a separate review directory and does not overwrite an earlier extraction. Delete that temporary directory with your file manager when you finish reviewing it.

Start with these files and directories:

- `bundle/README.txt` for the archive summary.
- `bundle/NEXT-STEPS.txt` for the generated handoff reminder.
- `bundle/configs` for configuration and service files.
- `bundle/logs` for application, Apache, installer, system, and kernel logs.
- `bundle/processes` for the current system process views and WsprryPi resource summary.
- `bundle/project` for checkout and installed-runtime information.
- `bundle/hardware`, `bundle/web`, `bundle/network`, and `bundle/commands` for their corresponding diagnostic reports.

Check for sensitive information in process arguments, URLs, settings, and logs. If anything is unsafe to share, withhold approval.

## What the Bundle Collects

The collector creates a top-level `bundle` directory containing `README.txt`, `NEXT-STEPS.txt`, and the diagnostic groups below. A command that is unavailable or fails normally leaves a report showing that result rather than stopping the entire collection.

| Group | Information that may be included |
| --- | --- |
| System identity and resources | Hostname, current user and groups, kernel and operating-system release, CPU and memory details, Raspberry Pi model, boot command line, architecture, uptime, mounted filesystems, disk space, and memory use. |
| Raspberry Pi health | Firmware and bootloader version, throttling state, temperature, core voltage and clock, and ARM/GPU memory allocation when `vcgencmd` is available. |
| WsprryPi project | Detected checkout path, project file inventory, Git remote/status/commit information, build files, service documentation, and supported nonprivate configuration references. |
| Installed runtime | Installed release and debug executable versions, help output, file metadata, architecture, ELF header, SHA-256, shared-library dependencies, validated supported-settings export when available, and systemd unit details. |
| Services and logs | Backend, browser, maintenance-worker, and Apache status, enablement, systemd properties, recent unit and identifier journals, recent system journal, kernel log, installer log, syslog/messages, and legacy WsprryPi logs when present. Normal collection limits the number of recent log lines. |
| Processes and current resources | A point-in-time system process list, process tree, systemd control groups when available, and WsprryPi process details resolved from the service's systemd `MainPID`. The summary reports current RSS, virtual size, PSS when readable, threads, tasks, and open-file-descriptor count. Unavailable, stopped, permission, and process-race states are labeled instead of reported as zero. |
| GPIO and hardware | GPIO/I²C device nodes, loaded hardware-related kernel modules, group membership, GPIO chip/line information, selected GPIO lookups, pinout data, kernel GPIO debug information when readable, and Raspberry Pi boot configuration files. Pi 5 RP1 diagnostics add scoped DKMS registration; kernel-specific filename, version, and `vermagic` for both RP1 modules; loaded-module state; running-kernel header availability; WsprryPi installation-record presence; endpoint and route-manager socket state; the persisted route; a route-journal inventory; and the runtime provider's read-only `inspect` result when available. Missing or inaccessible evidence is labeled. The installation record itself is not copied, and the bundle does not attest provider packages or overlay hashes. |
| I²C | Passive interface status from Raspberry Pi configuration, available I²C adapters from `i2cdetect -l`, and whether the active scan was skipped, succeeded, failed, or unavailable. The bus 1 address table appears only when the user explicitly enables active probing. |
| Web interface and Apache | Apache status, configuration test, sites, modules, listening TCP sockets, enabled/available Apache configuration, document-root and proxy declarations, web-root inventory, configured WsprryPi web/socket ports, and a local web-root probe. |
| Network and time | Interface addresses, routes, local and UTC time, time-zone/synchronization status, and Chrony or NTP peer information when available. |
| Packages | Installed Debian package list and policy information for selected WsprryPi build/runtime dependencies. |

Configuration-like text files and collected command lines are scanned for common credentials before the archive is created. URL-embedded credentials, common credential fields, and common command-line options such as `--password VALUE` and `--token VALUE` are replaced with `[REDACTED]`. Review is still necessary because process arguments, logs, and configuration formats can contain identifiers or sensitive values that the automatic patterns do not recognize.

The Maintenance workflow reaches the privileged backend through the separate browser service, so it can normally read the intended service and system diagnostics. The command-line collector also supports unprivileged use; when it cannot read privileged logs or system files, its result records that diagnostics may be incomplete.

The process information is a snapshot taken while the bundle is created. It can show current process sizes and counts, but it cannot reconstruct earlier growth, recover a process's state after an out-of-memory termination, or provide historical monitoring. Comparing a normal-state bundle with one collected while a symptom is present may provide useful context.

The collector obtains supported local and advanced settings through the administrator-only backend diagnostic export. It records settings as unavailable if the backend cannot provide a complete stable export; it does not guess defaults. Standalone collection can still gather service, IPC, and log observations when the backend or browser service is unavailable. `--no-configs` omits the full supported settings while retaining status metadata.

Raw SQLite databases and WAL files, credential stores, decrypted backups, original migration INIs, and inactive recovery evidence are excluded. The encrypted installation backup is a different artifact with private recovery material; do not substitute it for a support bundle.
