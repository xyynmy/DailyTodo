# 隐私说明

**简体中文** · [English](PRIVACY_EN.md) · [DailyTodo](README.md)

DailyTodo 1.0.0 · @xyynmy · 2026-12-19

## 谁能看到我的待办？

无需注册，断网也能使用。待办保存在你的设备上，开发者没有存储或中转待办的服务器，无法通过后台查看你的清单。

**本地待办和备份以明文保存。** 能读取这些文件的人也能看到内容。请保护好设备和系统账户，不要与他人共用数据目录。

## 什么时候会用到相机和网络？

| 操作 | 会发生什么 |
| --- | --- |
| 只在本机记待办 | 不需要相机，可以离线使用。 |
| 在安卓手机打开扫码 | 相机用于识别配对码。图像在手机上处理，DailyTodo 不保存画面。Google ML Kit 会向 Google 发送诊断和使用数据，拒绝相机权限也可能产生初始化数据。 |
| 与电脑同步 | 两台设备在局域网内加密传输待办。网络中的其他人可能看到设备地址和流量。 |

**请勿分享配对二维码。** 拿到二维码且能连接电脑的人可能查看或修改全部待办。若已泄露，请[立即断开并重新配对](SECURITY.md)。

## 删除后还会留下什么？

删除记录中不保留待办原文，只保留同步所需的标识和状态等信息，目前不会自动过期。同步后，删除操作会传到另一台设备。断开配对不会清除已有副本，其他设备、导入文件和自行保存的备份中仍可能有原文。

## 怎样清除本机数据？

**操作不可撤销。** 确认不再需要这些记录后，先在所有设备上断开配对并退出应用。

- **Android** 在系统设置中找到 DailyTodo 的应用信息，进入存储页面，清除应用数据。
- **Windows** 在文件资源管理器地址栏输入 `%LOCALAPPDATA%\DailyTodo`，删除 `lan-v1.json`、对应的 `.bak` 和 `.tmp` 文件，以及可能存在的 `items.xml`，以免再次导入。

其他设备和个人备份需要分别清理。以上操作不能保证物理介质上的数据无法恢复。

<details>
<summary>本地记录、加密与网络细节</summary>

本机记录标题、日期、可选时间、完成和删除状态、任务标识、修订信息、随机设备标识，配对后还保存密钥和对端地址。接受协议的版本仅在本机记录。Windows 首次使用可能导入 items.xml。首次同意后打开数据时会清理应用管理的旧删除记录和同步备份。删除标记只含任务标识、删除状态、修订号与写入设备标识。

Windows 通过当前用户的 DPAPI 保护配对密钥，Android 使用 Keystore 管理的 AES 密钥。系统账户受控时仍有泄露风险。二维码含共享密钥。开启配对后，电脑监听 TCP 和 UDP 端口 41728，手机连接已知地址或广播发现消息。待办快照通过 AES-GCM 加密传输。

</details>

<details>
<summary>Google 收到哪些诊断数据？</summary>

不使用同步时可以拒绝相机权限。打开安卓扫码功能时，应用初始化 Google ML Kit 并 在设备上处理图像，DailyTodo 不保存相机画面。依据 [Google 的说明](https://developers.google.com/ml-kit/android-data-disclosure)，SDK 会向 Google 发送诊断和使用指标，可能包括设备型号与系统、应用版本、安装标识、延迟、图像格式与尺寸、功能事件和错误码。Google 使用这些数据维护和改进服务、检测滥用。详见 [ML Kit 条款](https://developers.google.com/ml-kit/terms)与 [Google 隐私政策](https://policies.google.com/privacy)。拒绝相机权限不保证阻止 SDK 初始化指标。

</details>

网站访问和下载适用 [GitHub 隐私声明](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)。如有隐私问题，请[私密反馈](SECURITY.md)。
