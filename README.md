# HomeTV · 家 · 电视桌面

> [!IMPORTANT]
> **本仓库仅用于 HomeTV 的 APK 版本发布、使用说明、Issues 反馈与 Discussions 讨论，不包含任何源代码。**
> **This repository is ONLY for HomeTV APK releases, usage instructions, Issues feedback and Discussions — it does NOT contain any source code.**
>
> - 这里不提供：源代码或任何非公开信息。
> - No source code or non-public information is hosted here.

[简体中文](#中文) | [English](#english)

---

## 中文

### 产品简介

HomeTV（「家 · 电视桌面」）是一款原生 **Android TV / Google TV** 电视桌面启动器。它把客厅电视最常用的几件事——打开应用、看时间、换一张喜欢的画面——收进一个安静、干净的界面，让电视「打开就能用」。

设计目标是**简单、安静、聚焦**：更少的层级，没有广告和打扰，视线自然落在应用与画面上。

### 核心特性

| 特性 | 说明 |
| --- | --- |
| Spatial Glass 液态玻璃 | Dock、卡片与浮层采用液态玻璃材质与柔和光影，在大屏上清晰、耐看。 |
| 本地动态视频壁纸 | 支持 4K / 1080p 本地视频动态壁纸，另有海报式动态壁纸、静态壁纸与屏保；视频只在本机播放，不会上传。 |
| 手机局域网上传 | 电视与手机连接同一局域网后，通过桌面内置的局域网页面即可上传壁纸、自定义应用图标与 APK。 |
| 遥控器 D-pad 导航 | 以焦点为先的设计，方向键移动路径清晰，确认与返回直接，适合只用遥控器的客厅场景。 |
| 纯净无广告 | 界面无广告位；当前版本不收集、不上传使用数据。 |

### 系统要求

- 系统：Android TV / Google TV **8.0 及以上**（API 26+）。
- 应用包名：`cn.hometv.launcher`；启动入口：`cn.hometv.launcher/.MainActivity`。
- 输入：推荐使用电视遥控器，触控与鼠标可作为辅助。
- 不同品牌 OEM 系统对默认桌面与安装权限的限制不同，部分机型可能无法将 HomeTV 设为默认桌面。

### 下载

- **GitHub Releases（推荐）**：<https://github.com/tomcat2027/HomeTV/releases>
- **Gitee 发行版镜像（国内访问）**：<https://gitee.com/tomcat2027/home-tv/releases>
- **官网下载区**：<https://tv.enlibb.cn/#download>

每个正式版在同一个 Release 中同时提供两个安装包，请按电视情况选择一个：

- **通用版**（`HomeTV-<version>.apk`）：**绝大多数电视下载这个包**，可在系统设置中设为默认桌面。
- **安装受限版**（`HomeTV-<version>-install-restricted.apk`）：电视安装时提示「禁止安装」时改用这个包。它移除了默认桌面的 `HOME` 入口，安装后请从电视应用列表打开 HomeTV；无障碍自动返回可在应用内设置中开启。

两个包的应用包名与 versionCode 相同，发布说明会分别列出每个包的文件名、文件大小与 SHA-256。每个版本的发布说明都附在对应的 GitHub Release 中，Gitee 发行版镜像同步同一对正式版 APK；**最新版本始终是推荐下载**。APK 文件名以对应 Release 页面显示的为准（官网下载使用 `HomeTV-<version>.<versionCode>.apk`，例如 `HomeTV-0.9.6.222.apk`；GitHub Release 与 Gitee 发行版的资产名与上传的文件名一致）。下载后请核对发布说明中给出的**文件名、文件大小与 SHA-256**。

> ⚠️ 请勿从第三方站点、论坛或网盘下载重新打包的 APK；被二次打包的应用可能被篡改，存在隐私与安全风险。

### 安装

**方式一：U 盘安装**

1. 在电脑上下载 APK，复制到 U 盘根目录（FAT32 / exFAT 均可）。
2. 将 U 盘插入电视的 USB 接口。
3. 在电视上打开文件管理类应用，找到该 APK 文件。
4. 按提示允许该应用「安装未知应用」，然后确认安装。
5. 安装完成后，在电视应用列表中打开 HomeTV。

**方式二：ADB 安装**

1. 在电视上开启开发者选项：设置 → 关于 → 连续点击「版本号」，再打开 USB 调试或网络调试。
2. 连接电视：USB 直连后运行 `adb devices` 确认设备在线；网络连接运行 `adb connect <TV_IP>`（地址在电视网络设置中查看，ADB 默认端口无需填写）。
3. 安装或覆盖升级：`adb install -r HomeTV-<version>.<versionCode>.apk`
4. 安装完成后，在电视应用列表中打开 HomeTV。

### 设为默认桌面

**标准方式（推荐）**

1. 打开电视设置 → 应用 → 默认应用 → 主屏幕（不同品牌路径可能略有差异）。
2. 在列表中选择 **HomeTV**。
3. 按遥控器 Home 键，确认已进入 HomeTV 桌面。

如果系统没有提供默认桌面选项，可以尝试 HomeTV 内置的桌面设置入口，或在系统设置中查找「主屏幕」相关开关。

**进阶方式：ADB 命令**

先按上文连接 ADB，再依次执行以下步骤（`<user>` 替换为第 1 步得到的编号，通常是 `0`）：

1. 获取当前用户编号：`adb shell am get-current-user`
2. 记录原厂桌面组件，便于日后恢复：`adb shell cmd package resolve-activity --brief --user <user> -a android.intent.action.MAIN -c android.intent.category.HOME`
3. 将 HomeTV 设为默认桌面：`adb shell cmd package set-home-activity --user <user> cn.hometv.launcher/.MainActivity`
4. 验证当前主屏幕组件：`adb shell cmd package resolve-activity --brief --user <user> -a android.intent.action.MAIN -c android.intent.category.HOME`

> ⚠️ **注意**：部分 OEM 固件会在重启、系统更新或恢复默认设置后重置主屏幕组件，可能回到原厂桌面。该方式属于进阶用法，请自行承担风险；切换期间请保持 ADB 连接，确认成功后再断开。如需恢复原厂桌面，用第 2 步记录的组件执行同样的 `set-home-activity` 命令：`adb shell cmd package set-home-activity --user <user> <原厂组件>`。

### 反馈

- **问题反馈**：在 [Issues](https://github.com/tomcat2027/HomeTV/issues) 使用 **Bug 报告** 模板提交。
- **使用讨论**：欢迎到 [Discussions](https://github.com/tomcat2027/HomeTV/discussions) 交流使用经验。
- **功能建议**：非常欢迎，请使用 **功能建议** 模板提交。

> Gitee 仓库（`tomcat2027/home-tv`）仅作国内下载镜像，不接收 Issues 或 Pull Requests；所有问题反馈与讨论请统一提交到 GitHub。

提交前请先搜索是否已有相同问题，并附上：HomeTV 版本号（设置 → 关于）、电视或盒子型号、Android TV 系统版本、复现步骤与期望/实际结果；条件允许可附一段简短录屏，请勿包含个人信息。

### 隐私与安全

- HomeTV 无广告，当前版本不收集、不上传使用数据，也不包含第三方跟踪组件。
- 请只从 **GitHub Releases**、**Gitee 发行版镜像** 或 **官方网站** 下载 APK，并核对文件名、大小与 SHA-256。
- 隐私说明：<https://tv.enlibb.cn/privacy>

### 链接

| 资源 | 地址 |
| --- | --- |
| Releases（APK 下载） | <https://github.com/tomcat2027/HomeTV/releases> |
| Gitee 发行版镜像（国内下载） | <https://gitee.com/tomcat2027/home-tv/releases> |
| Issues（问题反馈） | <https://github.com/tomcat2027/HomeTV/issues> |
| Discussions（讨论） | <https://github.com/tomcat2027/HomeTV/discussions> |
| 官方网站 | <https://tv.enlibb.cn/> |

[↑ 回到顶部](#中文) · [English](#english)

---

## English

### Introduction

HomeTV (“家 · 电视桌面”) is a native **Android TV / Google TV** launcher. It brings the few things you actually do on a living-room TV — opening apps, checking the time, changing the picture — into one quiet, uncluttered interface, so the TV is simply ready when you turn it on.

The design goal is **simple, calm and focused**: fewer layers, no ads and no interruptions, with attention resting naturally on your apps and the picture behind them.

### Key features

| Feature | Description |
| --- | --- |
| Spatial Glass liquid-glass design | Liquid-glass materials and soft light transitions on the dock, cards and overlays keep the big screen clean and legible. |
| Local dynamic video wallpapers | 4K / 1080p video wallpapers played from local storage, plus a poster-style dynamic wallpaper, static wallpapers and a screensaver; videos stay on the device and are never uploaded. |
| Phone upload over your local network | With the TV and phone on the same network, the launcher's built-in LAN page lets you upload wallpapers, custom app icons and APKs from your phone. |
| TV remote D-pad navigation | A focus-first design with predictable D-pad movement and direct confirm/back actions, built for remote-only use. |
| Clean and ad-free | No ad slots; the current build does not collect or upload usage data. |

### Requirements

- OS: Android TV / Google TV **8.0 or newer** (API 26+).
- Package name: `cn.hometv.launcher`; launcher activity: `cn.hometv.launcher/.MainActivity`.
- Input: a TV remote is recommended; touch and mouse work as a fallback.
- OEM firmware differs in how it restricts the default launcher and install permissions; some models may not allow HomeTV to be set as the home app.

### Download

- **GitHub Releases (recommended)**: <https://github.com/tomcat2027/HomeTV/releases>
- **Gitee release mirror (mainland China)**: <https://gitee.com/tomcat2027/home-tv/releases>
- **Official website download section**: <https://tv.enlibb.cn/#download>

Every official release ships two APKs in the same Release — pick the one that matches your TV:

- **Standard** (`HomeTV-<version>.apk`): **the right choice for almost every TV**; it can be set as the default launcher in system settings.
- **Install-restricted** (`HomeTV-<version>-install-restricted.apk`): use this when the TV refuses the install. It removes the default-launcher `HOME` entry, so open HomeTV from the TV app list after installing; the accessibility auto-return can be enabled in the app settings.

Both packages share the same application id and versionCode, and the release notes list each package's file name, file size and SHA-256. Release notes for every version are attached to its GitHub Release, and the Gitee release mirror carries the same pair of official APKs; **the newest release is always the recommended download**. Use the file name shown on that Release page (the official website uses `HomeTV-<version>.<versionCode>.apk`, for example `HomeTV-0.9.6.222.apk`; GitHub Release and Gitee release assets keep the uploaded file name). After downloading, check the **file name, file size and SHA-256** published in the release notes.

> ⚠️ Do not download repackaged APKs from third-party sites, forums or file-sharing services; repackaged apps may be modified and can pose privacy and security risks.

### Install

**Option 1: USB drive**

1. Download the APK on your computer and copy it to the root of a USB drive (FAT32 or exFAT).
2. Plug the USB drive into the TV.
3. Open a file manager on the TV and locate the APK file.
4. Allow “install unknown apps” for that file manager when prompted, then confirm the installation.
5. Open HomeTV from the TV app list.

**Option 2: ADB**

1. Enable developer options on the TV: Settings → About → click the build number several times, then turn on USB debugging or network debugging.
2. Connect to the TV: with a USB cable, run `adb devices` and check that the device is listed; over the network, run `adb connect <TV_IP>` (find the address in the TV network settings; the default ADB port does not need to be typed).
3. Install or upgrade in place: `adb install -r HomeTV-<version>.<versionCode>.apk`
4. Open HomeTV from the TV app list.

### Set as default launcher

**Standard way (recommended)**

1. Open TV Settings → Apps → Default apps → Home screen (the exact path varies by brand).
2. Select **HomeTV** from the list.
3. Press the Home button on the remote and confirm that HomeTV is shown.

If the system has no default-launcher picker, try the launcher settings inside HomeTV or look for a “home screen” option in system settings.

**Advanced: ADB commands**

Enable debugging and connect ADB as described above, then run the steps in order (`<user>` is the id from step 1, usually `0`):

1. Get the current user id: `adb shell am get-current-user`
2. Record the current OEM home component so you can restore it later: `adb shell cmd package resolve-activity --brief --user <user> -a android.intent.action.MAIN -c android.intent.category.HOME`
3. Set HomeTV as the home app: `adb shell cmd package set-home-activity --user <user> cn.hometv.launcher/.MainActivity`
4. Verify the current home component: `adb shell cmd package resolve-activity --brief --user <user> -a android.intent.action.MAIN -c android.intent.category.HOME`

> ⚠️ **Caution**: some OEM firmware resets the home component after a reboot, system update or factory reset, which can send you back to the OEM launcher. This is an advanced method — use it at your own risk. Keep the ADB connection until the switch is confirmed. To restore the OEM launcher, run the same `set-home-activity` command with the component you saved in step 2: `adb shell cmd package set-home-activity --user <user> <oem_component>`.

### Feedback

- **Bug reports**: open an issue on [Issues](https://github.com/tomcat2027/HomeTV/issues) using the **Bug report** template.
- **Discussion**: share tips and ideas in [Discussions](https://github.com/tomcat2027/HomeTV/discussions).
- **Feature requests**: very welcome — use the **Feature request** template.

> The Gitee repository (`tomcat2027/home-tv`) is a mainland-China download mirror only and does not accept issues or pull requests; please submit all feedback and discussions on GitHub.

Please search existing issues first. To help us investigate faster, include: the HomeTV version (Settings → About), the TV or box model, the Android TV system version, reproduction steps, and expected versus actual behavior. A short screen recording helps when available; never include personal data.

### Privacy and safety

- HomeTV is ad-free. The current build does not collect or upload usage data and ships no third-party tracking components.
- Download APKs only from **GitHub Releases**, the **Gitee release mirror** or the **official website**, and verify the file name, size and SHA-256.
- Privacy page: <https://tv.enlibb.cn/privacy>

### Links

| Resource | URL |
| --- | --- |
| Releases (APK downloads) | <https://github.com/tomcat2027/HomeTV/releases> |
| Gitee release mirror (mainland China) | <https://gitee.com/tomcat2027/home-tv/releases> |
| Issues (bug reports) | <https://github.com/tomcat2027/HomeTV/issues> |
| Discussions | <https://github.com/tomcat2027/HomeTV/discussions> |
| Official website | <https://tv.enlibb.cn/> |

[↑ Back to top](#english) · [简体中文](#中文)

---

<sub>https://github.com/tomcat2027/HomeTV</sub>
