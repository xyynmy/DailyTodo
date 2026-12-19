<p align="center"><img src="assets/icon.png" width="112" alt="DailyTodo"></p>

# DailyTodo

**每天一张清单，电脑和手机都能用。**  
**One daily list on Windows and Android.**

个人免费 · 闭源 · 中文界面 · 无需注册  
Free for personal use · Closed source · Chinese interface · No account required

[中文](#中文) · [English](#english) · [许可 / License](LICENSE) · [隐私 / Privacy](PRIVACY.md) · [风险 / Risks](DISCLAIMER.md) · [更新 / Changes](CHANGELOG.md)

## 中文

给事项选一天，时间可以留空。完成后打勾，它会移到当天末尾。周视图在手机上按日纵向排列，电脑宽窗口显示七列。两端都能离线编辑，回到同一可信网络后再同步。

### 安装

在本项目的 **Releases** 栏目查找 v1.0.0（构建号 4）。请先阅读[个人免费使用许可](LICENSE)、[免责声明](DISCLAIMER.md)和[隐私说明](PRIVACY.md)。

| 平台 | 文件 | 使用方法 |
| --- | --- | --- |
| Windows x64 | DailyTodo-Windows-x64.zip | 解压全部文件，保留 DLL 和 data 目录，运行 Windows 文件夹内的 DailyTodo.exe |
| Android 6.0 及以上 | DailyTodo.apk | 核对来源和签名后安装。只在安装时按需允许该来源，随后关闭权限 |

Windows 程序未做 Authenticode 签名。请用 [SHA256SUMS.txt](SHA256SUMS.txt) 核对下载文件。如遇不明来源、校验不符或安全警告，请暂停安装并核查，不要关闭系统防护。

### 可选的局域网同步

1. 电脑和手机连接同一可信 Wi-Fi，在电脑右上角打开配对码。
2. 手机上点右上角扫码，核对配对对象，再确认合并。请勿把二维码发给他人。
3. 两端保持打开，等手机显示同步时间，用临时事项双向核对。访客网络或校园网可能限制设备互访。

**配对会合并待办及删除标记。** 请只配对自己的设备。配对密钥受系统保护，普通待办仍为明文。安卓扫码组件会发送诊断指标。重要安排请另行备份，不要依赖本应用提供准时告警。

欢迎分享本项目链接。请勿自行转载安装包或冒充官方版本。普通问题可在 Issues 开启后提交，涉及隐私或安全时请先看[报告方式](SECURITY.md)。

## English

Pick a day and optionally a time. Check off a task to move it to the end of that day. Week view shows a daily agenda on phones and seven columns on wide windows. Edit offline and sync when both devices are back on the same trusted network.

### Installation

Look for v1.0.0 (build 4) in this project’s **Releases**. Read the [personal license](LICENSE), [disclaimer](DISCLAIMER.md) and [privacy notice](PRIVACY.md) before installing.

| Platform | File | Instructions |
| --- | --- | --- |
| Windows x64 | DailyTodo-Windows-x64.zip | Extract everything. Keep the DLLs and data folder alongside Windows/DailyTodo.exe |
| Android 6.0+ | DailyTodo.apk | Verify the source and signature. If needed, temporarily allow installation from this source and revoke that permission afterwards |

The Windows executable is not Authenticode-signed. Compare the download with [SHA256SUMS.txt](SHA256SUMS.txt). Stop and investigate unexpected sources, mismatches or security warnings. Keep system protections enabled.

### Optional LAN sync

1. Connect both devices to the same trusted Wi-Fi. Open the pairing code at the top right on Windows.
2. Scan from the top right on Android. Verify the other device before confirming the merge. Keep the code private.
3. Leave both apps open. Check the sync time and try a temporary task in both directions. Guest and campus networks may block peer connections.

**Pairing merges tasks and deletion markers.** Pair only your own devices. The system protects pairing keys. Active tasks remain in plain text. The Android scanner SDK sends diagnostic metrics. Back up critical plans separately and do not rely on this app for timely alerts.

Share the project link. Do not republish installers or impersonate official builds. Use Issues for general feedback when enabled. For sensitive reports see [Security](SECURITY.md).

[第三方声明 / Third-party notices](THIRD_PARTY_NOTICES.md) · Copyright © 2026 [@xyynmy](https://github.com/xyynmy)
