# Privacy notice

[简体中文](PRIVACY.md) · **English** · [DailyTodo](README_EN.md)

DailyTodo 1.0.0 · @xyynmy · 2026-12-19

## Who can see my tasks?

No account is required. You can work offline. Tasks stay on your devices. The developer runs no task storage or relay server and has no dashboard for viewing your lists.

**Local tasks and backups are stored in plain text.** Anyone with file access may read them. Protect your devices and accounts and avoid sharing a data folder.

## When are the camera and network used?

| Action | What happens |
| --- | --- |
| Manage tasks locally | Works offline without camera access. |
| Open the Android scanner | The phone reads the pairing code on-device. DailyTodo does not save camera frames. Google ML Kit sends usage and diagnostic data to Google. Initialization metrics may be sent even if you deny camera access. |
| Sync with Windows | Tasks travel encrypted over your local network. Others on the network may see addresses and traffic patterns. |

**Keep your pairing code private.** Anyone with the code and network access to the computer may read or change all tasks. If exposed, [disconnect and pair again](SECURITY_EN.md).

## What remains after deletion?

Deletion markers omit task text and keep only sync metadata. They do not expire automatically. Deletions propagate during sync. Unpairing does not erase existing copies. Other devices, import files and personal backups may still contain the text.

## How do I clear local data?

**This cannot be undone.** If you no longer need the records, unpair and quit the app on all devices first.

- **Android** Open DailyTodo’s app information in system settings, select storage and clear app data.
- **Windows** Enter `%LOCALAPPDATA%\DailyTodo` in File Explorer. Remove `lan-v1.json`, its `.bak` and `.tmp` copies and any `items.xml` to prevent reimport.

Clean up other devices and personal backups separately. These steps do not guarantee secure physical erasure.

<details>
<summary>Local records, encryption and networking</summary>

Local records include titles, dates, optional times, completion and deletion status, task IDs, revisions, a random device ID and, after pairing, the key and peer address. The accepted terms version stays local. Windows may import items.xml on first use. Opening the store after consent clears legacy deleted content from managed sync files and their backup. Deletion markers contain only task ID, deletion flag, revision and writer ID.

Windows protects pairing keys with user-scoped DPAPI. Android uses an AES key managed by Keystore. Compromised accounts remain a risk. The QR code contains a shared key. When pairing is enabled, Windows listens on TCP and UDP port 41728. Android tries known addresses or broadcasts discovery messages. Task snapshots use AES-GCM in transit.

</details>

<details>
<summary>What diagnostic data does Google receive?</summary>

You can decline camera access and use the app locally. Android initializes Google ML Kit when you open the scanner for on-device scanning. DailyTodo does not store camera frames. According to [Google’s disclosures](https://developers.google.com/ml-kit/android-data-disclosure), the SDK sends diagnostic and usage metrics to Google. These may include model and OS, app version, installation identifiers, latency, image format and dimensions, feature events and error codes. Google uses metrics to maintain and improve services and detect abuse. See [ML Kit terms](https://developers.google.com/ml-kit/terms) and [Google Privacy Policy](https://policies.google.com/privacy). Denying camera access may not prevent SDK initialization metrics.

</details>

[GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) covers site visits and downloads. [Report privacy concerns privately](SECURITY_EN.md).
