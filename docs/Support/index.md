(support-gpt)=
# Getting Help with the WsprryPi Support GPT

The WsprryPi Support GPT can help you troubleshoot WsprryPi by reviewing your description of the problem. A WsprryPi support bundle can also help a project developer investigate an issue.

Start here: [Open the WsprryPi Support GPT](https://chatgpt.com/g/g-6a43dc71d1988191b16ead50e3bb707b-wsprrypi-support-assistant).

## Report a bug

If you use GitHub, [open a WsprryPi bug report](https://github.com/WsprryPi/WsprryPi/issues/new/choose) with the symptom, what you expected, and how to reproduce it. Include the version or last installation step if known. You can file the report even if you cannot collect diagnostics.

Choose how to send private diagnostics before collecting a bundle on a protocol 2 build.

- **Initial submission by issue number** — Support Inbox decides whether the issue is eligible. Opening an issue does not guarantee delivery.
- **Private or follow-up submission** — Request a six-digit PIN privately from the maintainer. Choose a PIN option even if you already have an issue. No GitHub account is required.

Follow [Create and Share a Support Bundle](../User_Interface/Maintenance/support_bundle.md) for **Maintenance → Support Bundle** on a trusted LAN, [standalone SSH](../User_Interface/Maintenance/support_bundle.md#command-line-alternative), or [offline collection](../User_Interface/Maintenance/support_bundle.md#collect-on-a-disconnected-pi).

## Quick Start

1. Open the WsprryPi Support GPT.
2. Describe the symptom, the expected result, and any error message.
3. If you need developer help, [report the bug](#report-a-bug).

A problem description is enough to start troubleshooting with the GPT.

## What the GPT Can Help With

Use the WsprryPi Support GPT for help with issues such as:

- Configuration problems
- Runtime errors
- Audio or signal-generation behavior
- WSPR decoding or spotting questions
- Upload or reporting problems
- Raspberry Pi environment issues

The GPT is meant to help with troubleshooting. It is not a substitute for checking hardware safety, licensing rules, antenna setup, or local operating requirements.

## What to Tell the GPT

Include a short description of the problem. The most useful details are:

- What you expected to happen
- What actually happened
- What you were doing when the issue occurred
- Whether the issue happens every time or only sometimes
- Any recent changes, such as updates, configuration edits, hardware changes, or network changes

A short, specific description usually helps more than a long transcript with no context.

## Problems involving a Pico output

For WsprryPi connection, Fleet scheduling, or host job recovery, start with [Add a WsprryPico](../Install/pico.md) and [Pico status and recovery](../User_Interface/Setup/Transmitter/index.md#pico-status-and-recovery). Include the Pi version, Pico firmware/source identity, full stable device ID, transport, and the exact error. Say whether output is confirmed inactive or unknown; a disconnected member is not proof of RF shutdown.

For the Pico's own browser, firmware, standalone scheduler, or device reset, use [Pico troubleshooting](https://wsprrypico.readthedocs.io/en/devel/troubleshoot.html) and [Pico support information](https://wsprrypico.readthedocs.io/en/devel/maintain.html#support-information). Keep full-flash backups, credentials, and unsanitized installer transactions private; they are not support attachments.

## Using a Support Bundle

A support bundle gives a developer useful diagnostic context. It can help identify configuration, runtime, audio, WSPR decoding, upload, and Raspberry Pi environment issues.

Leave **Encrypt and send without review** cleared to inspect the readable archive locally before approving encryption. For automatic submission, see [Send without review](../User_Interface/Maintenance/support_bundle.md#send-without-review). Keep both files, PINs, and contact details private. After confirmed delivery, the case ID can identify the submission in a public issue. With your consent, the Pi sends both the encrypted archive and receipt for maintainer review. If delivery is uncertain, [check with the maintainer before retrying](../User_Interface/Maintenance/support_bundle.md#check-delivery). Never attach diagnostics to a public issue or GPT conversation.

## Example Questions

You can ask questions such as:

- "I expected WsprryPi to transmit on 20m, but I do not see any spots. What should I check first?"
- "The application starts, but transmissions do not appear to run. Which status or log message would explain why?"
- "Can you look for configuration problems that might prevent WSPR uploads?"
- "Which details from the error message would help diagnose the problem?"
- "I do not have a support bundle yet. Can you walk me through collecting one?"

## What Not to Upload

Do not paste or upload:

- Passwords or private account credentials
- API keys, tokens, or other secrets
- Unrelated personal files
- Private documents that are not part of the support request

Automatic redaction can miss sensitive information. Keep the readable archive local. Use a description of the symptoms and reviewed error messages in GPT conversations and public issues.

## If the GPT Cannot Solve the Issue

If the WsprryPi Support GPT cannot identify the problem, include the troubleshooting steps and their results when requesting help from the project or community.
