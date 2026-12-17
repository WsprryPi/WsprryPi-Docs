# Create and Share a Support Bundle

Use a support bundle when the maintainer needs diagnostics from a particular Pi. Private delivery through Support Inbox requires a protocol 2 build. Some releases support only part of this procedure. If the controls differ, ask the maintainer for the [standalone SSH command](#command-line-alternative).

## Arrange access before sending

- **Existing GitHub issue** — Ask the maintainer for an upload allowance in the [WsprryPi issue](https://github.com/WsprryPi/WsprryPi/issues). An issue number alone cannot authorize delivery.
- **No issue or GitHub account** — Request a private invitation from the maintainer. Describe the problem and provide a private way to follow up. This also applies if you plan to open an issue later.

An invitation PIN expires 24 hours after creation or on first redemption, whichever comes first. The maintainer can revoke it earlier. Redemption can consume the PIN even if the transfer fails. Enter all six digits, including leading zeroes, only at the final send step. Keep the PIN out of commands, shell history, descriptions, screenshots, logs, and public issues.

**Protect your privacy.** Diagnostics can identify you or your station through callsigns, locators, hostnames, network addresses, settings, and logs. Automatic redaction can miss secrets. Never send credentials. Keep the case ID and diagnostic files private, including in discussions about a public issue.

## Create the Bundle

Use your workstation browser to open the Pi's normal HTTP interface on a trusted, directly connected LAN. No local HTTPS setup is required. Someone on the LAN could read or alter the review page, downloaded archive, consent, or PIN over HTTP. Prefer [SSH](#command-line-alternative) on an untrusted network. The Pi handles external HTTPS and needs outbound access to the support policy, support service, and Dropbox, with working certificate verification.

1. Open **Maintenance → Support Bundle** and select **Start support bundle**.
2. Under **Describe the support request**, choose the applicable option.
   - Select **I already have a WsprryPi GitHub issue** and enter the number in **Existing issue number**.
   - Select **I will create a GitHub issue after collection** or **I am not using GitHub** and fill in **Problem description** and **Contact information**. Leave the PIN out of both fields.
3. Leave **Actively probe I²C bus 1** cleared unless the maintainer requests a scan and the attached devices tolerate active probing. Passive information is collected either way.
4. Select **Create readable candidate**. When collection finishes, record the **Case ID** privately and select **Download readable candidate**.

![Existing GitHub issue selected with the issue number blank and active I²C probing off](support-bundle.jpg)

## Review and encrypt

1. Open the current readable `.tar.gz` on your workstation. [Inspect the manifest and diagnostic files](#review-the-bundle-before-sharing) before approving anything. Editing a download leaves the Pi's copy unchanged. If anything is unsuitable, stop and recollect with safe contents.
2. In **Review candidate**, check **I reviewed this candidate and approve these exact bytes for encryption.** Select **Approve reviewed candidate**.
3. Select **Check private upload availability**. If the check fails, delivery is disabled, or an upgrade is required, keep the local export and consult the maintainer. Availability alone grants no issue allowance or invitation.
4. Check **Encrypt the exact candidate I reviewed for the WsprryPi maintainer.** Select **Encrypt reviewed candidate**. The Pi encrypts the reviewed bytes locally with the maintainer's public key.
5. Select **Download encrypted bundle**, then **Download receipt**. Keep the encrypted `.tar.gz.age` and matching `.receipt.json` together. Nothing has been sent yet.

## Send both files

Dropbox receives the encrypted archive and a **readable receipt** with the case and artifact IDs, issue URL if supplied, filenames, sizes, and hashes. A filename can reveal the hostname.

1. Under **Send both files for review**, verify the case and any issue number. Give separate permission by checking **I reviewed the bundle and agree to send both files to Dropbox.**
2. For an invitation, enter the **Six-digit invitation PIN** now. Clearing consent clears the PIN.
3. Select **Send both files** once. The Pi sends the encrypted archive first and the receipt second. Closing the page does not cancel an active submission. Check [the transfer result](#check-delivery) before taking any further action.

Each new case requires a fresh download, review, encryption approval, and submission consent, even for the same issue. Reloading the page or restoring it from browser history clears consent.

## Check delivery

Confirmed delivery means both Dropbox content hashes matched. Maintainer inspection and acceptance are still pending. Keep the case ID and matching files private until the maintainer finishes the review.

**Stop if delivery is uncertain.** If you see **Transfer unconfirmed** or delivery is interrupted, partial, or uncertain, stop. Decline any retry prompt. Do not request fresh links, switch methods, or send files manually. Keep the case ID, encrypted archive, and matching receipt. Contact the maintainer privately to reconcile both stored objects and check the issue allowance or invitation status before any retry or replacement PIN.

If the browser reports **No files sent** or access is unavailable, ask the maintainer to check the allowance or invitation. A consumed PIN alone cannot confirm delivery.

## Command-line alternative

From a workstation, open an interactive SSH session on the affected Pi. The standalone client collects on the Pi whether WsprryPi is running, stopped, broken, or absent. Leave the service as it is. Missing runtime data can limit diagnostics. The Pi needs sudo access, Bash, curl, sha256sum, Python 3, OpenSSL 3, and outbound HTTPS for the package and delivery. If `age` is missing, the client also needs a verified HTTPS download from the distribution for temporary use.

Ask the maintainer in the authorized issue for the current issue command, or request the invitation command privately with the invitation. These reference forms were verified on December 17, 2026. Use the current maintainer-supplied command for your route. It downloads a temporary program and checks its SHA-256 digest before running it with sudo. Stop on any verification failure. Never bypass the check.

### Existing authorized issue

Replace `ISSUE_NUMBER` with the authorized issue number before running the command on the Pi.

```bash
bash -c 'set -eu; f=$(mktemp); trap '"'"'rm -f "$f"'"'"' EXIT; curl -fsS --proto "=https" https://support.wsprrypi.net/support-1a105486c4b9617bc58fb821674f03867a24a030c7bcf3d90370c4f0e169a11f.pyz -o "$f"; echo "1a105486c4b9617bc58fb821674f03867a24a030c7bcf3d90370c4f0e169a11f  $f" | sha256sum -c -; sudo python3 -I "$f" https://support.wsprrypi.net ISSUE_NUMBER'
```

### Private invitation without an issue

Use `--invitation` alone. This form accepts neither an issue nor a PIN argument.

```bash
bash -c 'set -eu; f=$(mktemp); trap '"'"'rm -f "$f"'"'"' EXIT; curl -fsS --proto "=https" https://support.wsprrypi.net/support-1a105486c4b9617bc58fb821674f03867a24a030c7bcf3d90370c4f0e169a11f.pyz -o "$f"; echo "1a105486c4b9617bc58fb821674f03867a24a030c7bcf3d90370c4f0e169a11f  $f" | sha256sum -c -; sudo python3 -I "$f" https://support.wsprrypi.net --invitation'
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
  /usr/local/lib/wsprrypi/collect-support-bundle.sh --output-dir "$support_dir"
```

If Maintenance is available, you can also stop after **Download readable candidate**. For a shell export, keep the readable `.tar.gz`, `.sha256`, and `.result.json` together privately. If neither collector is available or the original snapshot matters, ask the maintainer for help from a connected device. A later standalone run collects a fresh archive.

## Retention on the Raspberry Pi

The browser workflow retains the candidate on the Pi after download and encryption. Save the files you need before cleanup. Standalone SSH files are separate.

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
