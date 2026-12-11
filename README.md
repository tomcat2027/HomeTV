# HomeTV · 家 · 电视桌面

为 Android TV / Google TV 打造的轻量原生桌面。用遥控器浏览应用，把常用应用和喜欢的壁纸留在电视首页。

A lightweight native launcher for Android TV and Google TV. Browse with the remote and keep your favorite apps and wallpaper on the home screen.

**[官网下载 / Official download](https://tv.enlibb.cn/#download)** · [讨论区 / Discussions](https://github.com/tomcat2027/HomeTV/discussions) · [简体中文](#中文) · [English](#english)

## 界面预览 / Preview

[![HomeTV 的海报动态壁纸与液态玻璃 Dock / Live poster wallpaper and liquid-glass dock](https://tv.enlibb.cn/assets/v1-preview/desktop-route-deced22243-cover.webp)](https://tv.enlibb.cn/assets/v1-preview/desktop-route-14c5aa9622-1440.mp4)

HomeTV 0.9.2 模拟器实录 / Emulator recording · **[▶ 播放 1440p / Play in 1440p](https://tv.enlibb.cn/assets/v1-preview/desktop-route-14c5aa9622-1440.mp4)** · [4K 原片 / 4K video](https://tv.enlibb.cn/assets/v1-preview/desktop-route-01861239a7-2160.mp4)

| 官方精选壁纸 / Curated wallpapers | 翻页时钟屏保 / Flip-clock screensaver |
| --- | --- |
| ![官方精选壁纸「雪域之巅」 / Snowy mountain wallpaper in the curated gallery](https://tv.enlibb.cn/assets/v1-preview/featured-snow-1280.webp) | ![翻页时钟屏保显示时间和日期 / Flip-clock screensaver with time and date](https://tv.enlibb.cn/assets/v1-preview/screensaver-flip-1280.webp) |

[更多官网截图 / More screenshots on the official site](https://tv.enlibb.cn/#gallery)

## 中文

### 桌面功能

- **遥控器导航** · 用方向键浏览液态玻璃 Dock、应用列表和文件夹。可切换五列或六列布局，选择图标风格或导入自定义图标。
- **壁纸与屏保** · 海报动态壁纸、官方精选与艺术壁纸画廊，也支持导入本地图片和视频。电视闲置时可使用翻页时钟或「岁时」屏保。
- **手机扫码快传** · 手机和电视连同一局域网后，可扫码传壁纸、应用图标和 APK。安装仍由电视确认。
- **官方扩展** · 从「应用管理 → 官方扩展」获取 HomeTV 电视助手和[家的日历](https://tv.enlibb.cn/#calendar)。电视助手提供进阶默认桌面设置与原桌面恢复。

### 下载与安装

适用于运行 **Android 8.0 及以上**的 Android TV / Google TV 设备。应用包名为 `cn.hometv.launcher`。

[官网下载区](https://tv.enlibb.cn/#download)提供当前正式包。[GitHub Releases（推荐）](https://github.com/tomcat2027/HomeTV/releases) 和 [Gitee 发行版镜像（国内访问）](https://gitee.com/tomcat2027/home-tv/releases) 的同一版本页会列出两种 APK。

- **通用版**（`HomeTV-<version>.apk`）适用于大多数电视。电视提供系统 `HOME` 选择器时，可将 HomeTV 设为默认桌面。
- **安装受限版**（`HomeTV-<version>-install-restricted.apk`）适用于安装通用版时提示「禁止安装」的部分电视。安装后从电视应用列表打开 HomeTV，可按需开启无障碍自动返回。

两个包的应用包名和版本编号相同。从发行页下载时，请按发布说明核对对应 APK 的文件名、大小和 SHA-256。

1. 用电视浏览器下载 APK，或在电脑下载后用 U 盘传到电视。
2. 在电视上打开 APK，按系统提示允许安装并确认。
3. 从电视应用列表打开 HomeTV，按提示完成首次设置。

已连接 ADB 的用户也可执行 `adb install -r "<APK 路径>"` 安装或覆盖升级。

### 设为默认桌面

在 HomeTV 内打开「设置 → 电视设置 → 设为默认桌面」。使用通用版且电视提供系统选择器时，选中 HomeTV 后按遥控器 Home 键确认。部分电视也支持手动开启「免电脑自动返回（无障碍）」，进阶切换与恢复可使用 HomeTV 电视助手。

### 隐私与反馈

HomeTV 无广告。首次设置时可取消勾选「共享使用统计」。之后可在「关于 HomeTV → 隐私与数据」更改选择并查看应用隐私政策。[官网隐私说明](https://tv.enlibb.cn/privacy)

问题反馈和功能建议请到 [GitHub Issues](https://github.com/tomcat2027/HomeTV/issues)。反馈时请附 HomeTV 版本、电视或盒子型号、系统版本和复现步骤。提问和交流使用经验请到 [GitHub Discussions](https://github.com/tomcat2027/HomeTV/discussions)。Gitee 仓库（`tomcat2027/home-tv`）仅作国内下载镜像。

## English

### Features

- **Remote navigation** · Use the D-pad to browse the liquid-glass dock, app grid and folders. Choose a five- or six-column layout, switch icon styles or set custom app icons.
- **Wallpapers and screensavers** · Browse the live poster wall, curated wallpapers and art gallery, or import your own pictures and videos. Choose the flip clock or the seasonal lunar calendar screensaver for idle time.
- **QR transfers from your phone** · On the same local network, scan the QR code to send wallpapers, app icons and APKs. Confirm installation on the TV.
- **Official extensions** · Get HomeTV TV Assistant and [Home Calendar](https://tv.enlibb.cn/#calendar) from App Management → Official extensions. TV Assistant handles advanced home setup and restoring your TV’s original launcher.

### Download and install

For Android TV and Google TV devices running **Android 8.0 or later**. The app package is `cn.hometv.launcher`.

Get the current signed APK from the [official download page](https://tv.enlibb.cn/#download). [GitHub Releases](https://github.com/tomcat2027/HomeTV/releases) and the [Gitee release mirror](https://gitee.com/tomcat2027/home-tv/releases) list both APKs on the same release page.

- **Standard** (`HomeTV-<version>.apk`) is the first choice for most TVs. If your TV has a system home picker, you can set HomeTV as the default launcher.
- **Install-restricted** (`HomeTV-<version>-install-restricted.apk`) is for TVs that block the standard installation. Open HomeTV from the TV’s app list after installing. You can turn on accessibility auto-return in the app.

Both APKs share the same package name and version code. For a download from a release page, check the file name, size and SHA-256 for the APK you chose.

1. Download the APK in your TV browser, or download it on a computer and copy it to the TV on a USB drive.
2. Open the APK on the TV and follow the system prompts to allow and confirm installation.
3. Open HomeTV from your TV’s app list and follow the setup prompts.

If you already have ADB connected, you can install or upgrade in place with `adb install -r "<path to APK>"`.

### Set as default home

In HomeTV, open Settings → TV settings → Set as default home. If you installed the standard APK and your TV offers a system picker, choose HomeTV and press the remote’s Home button to verify. On supported devices, you can also enable Automatic Home return manually in Accessibility. For advanced switching and recovery, use HomeTV TV Assistant.

### Privacy and feedback

HomeTV is ad-free. You can uncheck Share usage statistics during setup. You can change that choice and read the app’s privacy policy under About HomeTV → Privacy & data. [Website privacy notice](https://tv.enlibb.cn/privacy)

Report bugs and request features on [GitHub Issues](https://github.com/tomcat2027/HomeTV/issues). For bug reports, include the HomeTV version, device model, Android TV version and steps to reproduce. Ask questions and share tips in [GitHub Discussions](https://github.com/tomcat2027/HomeTV/discussions). Gitee is a download mirror only.

## ADB 设置默认桌面 / Set default home with ADB

使用通用版时，将 `<user>` 替换为第一条命令返回的编号。先记录第二条命令显示的原桌面组件，再执行第三条命令并按 Home 键确认。要恢复原桌面，将最后一条命令里的组件换回记录值。

For the standard APK, replace `<user>` with the number returned by the first command. Save the original home component from the second command before using the third, then press Home to verify. To restore the original launcher, substitute the component you saved in the last command.

```sh
adb shell am get-current-user
adb shell cmd package resolve-activity --brief --user <user> -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell cmd package set-home-activity --user <user> cn.hometv.launcher/.MainActivity
```

> 本仓库提供 HomeTV APK 发布与使用说明，不包含源代码。
>
> This repository hosts HomeTV APK releases and usage instructions. It does not contain source code.
