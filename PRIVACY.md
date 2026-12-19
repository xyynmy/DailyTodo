# 隐私说明 / Privacy notice

DailyTodo 1.0.0 · @xyynmy · 2026-12-19

### 数据存在哪里？

无需注册。开发者没有为待办提供云端存储或中转服务器。应用在本机保存标题、日期、可选时间、完成和删除状态、任务标识、修订信息、随机设备标识，以及配对后使用的密钥和对端地址。Windows 首次使用可能导入旧版 items.xml。**普通待办和备份仍为明文。** 配对密钥使用 Windows 当前用户的 DPAPI 或 Android Keystore 管理的 AES 密钥加密。系统账户受控时仍有泄露风险。应用在设备上单独记录已接受的协议版本，不同步这项记录。

### 扫码和同步会传输什么？

不使用同步时可以拒绝相机权限。打开安卓扫码功能时，应用初始化 Google ML Kit 并 在设备上处理图像，DailyTodo 不保存相机画面。依据 [Google 的说明](https://developers.google.com/ml-kit/android-data-disclosure)，SDK 会向 Google 发送诊断和使用指标，可能包括设备型号与系统、应用版本、安装标识、延迟、图像格式与尺寸、功能事件和错误码。Google 使用这些数据维护和改进服务、检测滥用。详见 [ML Kit 条款](https://developers.google.com/ml-kit/terms)与 [Google 隐私政策](https://policies.google.com/privacy)。拒绝相机权限不保证阻止 SDK 初始化指标。

开启配对后，电脑监听 TCP 和 UDP 41728。手机尝试联系已知地址或发送局域网发现广播。网络中的其他人可能观察到设备地址与流量。待办快照通过 AES-GCM 加密传输。**二维码含共享密钥，持有码的人在可连接时可能读取或修改全部事项。** 如有泄露，请在电脑端断开配对后重新生成，逐台重新配对。

### 如何删除？

**删除后只保留任务标识、删除状态、修订号与写入设备标识，供同步使用。** 首次同意后打开数据时会清理本应用管理的旧删除记录和同步备份。旧版、其他设备、导入源及自行备份的副本仍可能保留原文。 当前没有自动过期机制。断开配对不会删除任务或撤回已有副本。请勿用同一数据目录与不同人共享。

彻底清理前先在所有设备断开配对并退出应用。仅在确定不再需要记录后，清除安卓应用存储，并在 Windows 的 %LOCALAPPDATA%\DailyTodo 中移除 lan-v1.json、其 .bak 和 .tmp 副本及旧版 items.xml，否则旧记录可能再次导入。另行处理其他设备与自行创建的备份。该操作不可撤销，不能保证物理介质上的安全擦除。

公开反馈只提交脱敏信息。隐私或安全问题请参阅[安全说明](SECURITY.md)。GitHub 对网站访问和下载另有[隐私声明](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)。

## English

### Where is data stored?

No account is required. The developer operates no cloud storage or relay for your tasks. Local files contain titles, dates, optional times, completion and deletion states, task IDs, revisions, a random device ID and, after pairing, a shared secret and peer address. Windows may import the older items.xml on first use. **Active tasks and their backups remain in plain text.** The pairing key is protected by current-user Windows DPAPI or an AES key managed by Android Keystore. A compromised account may still expose it. The accepted terms version is stored locally and never synced.

### What leaves the device?

You can decline camera access and use the app locally. Android initializes Google ML Kit when you open the scanner for on-device scanning. DailyTodo does not store camera frames. According to [Google’s disclosures](https://developers.google.com/ml-kit/android-data-disclosure), the SDK sends diagnostic and usage metrics to Google. These may include model and OS, app version, installation identifiers, latency, image format and dimensions, feature events and error codes. Google uses metrics to maintain and improve services and detect abuse. See [ML Kit terms](https://developers.google.com/ml-kit/terms) and [Google Privacy Policy](https://policies.google.com/privacy). Denying camera access may not prevent SDK initialization metrics.

When pairing is enabled, Windows listens on TCP and UDP port 41728. Android tries known addresses or broadcasts a discovery message. Network observers may see addresses and traffic patterns. Task snapshots use AES-GCM in transit. **The QR code contains a shared key. Anyone with the code and network access may read or change all tasks.** If exposed, disconnect on Windows, generate a fresh code and pair trusted devices again.

### How do I delete data?

**Deletion retains only the task ID, deletion flag, revision and writer ID for sync.** When the store opens after acceptance, it removes legacy deleted content from managed sync files and their backup. Older versions, other devices, import sources and independent backups can still retain copies. There is no automatic expiry. Unpairing does not erase tasks or recall copies. Avoid sharing one data store across different people.

To remove local records, first unpair and exit on every device. Only if you no longer need the records, clear Android app storage and remove lan-v1.json, its .bak and .tmp copies and legacy items.xml from %LOCALAPPDATA%\DailyTodo on Windows. Otherwise, earlier records may be imported again. Address other devices and personal backups separately. This is irreversible and does not guarantee secure physical erasure.

Redact public feedback. See [Security](SECURITY.md) for privacy and security concerns. Website visits and downloads are subject to [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
