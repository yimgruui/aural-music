# Aural Music

[![Latest release](https://img.shields.io/github/v/release/yimgruui/aural-music?display_name=tag)](https://github.com/yimgruui/aural-music/releases)
[![Verify published release](https://github.com/yimgruui/aural-music/actions/workflows/verify-release.yml/badge.svg)](https://github.com/yimgruui/aural-music/actions/workflows/verify-release.yml)

Aural Music is a local-first music player for Android TV. It plays music selected from local storage and user-configured SMB 2/3 or WebDAV servers, with a searchable library, persistent playback queue, lyrics, and remote-control navigation.

![Actual API 34 emulator screenshots of Aural Music's library, player, lyrics, appearance submenu and clearly marked future concepts](images/aural-tv-product-renders.svg)

See the [detailed product guide](PRODUCT_GUIDE.md) and [feature roadmap](ROADMAP.md). The four current screens are actual 1920×1080 API 34 Android TV emulator captures with an empty library. The advanced-feature panel is concept art and is explicitly marked as not implemented.

## Download

Download only from [GitHub Releases](https://github.com/yimgruui/aural-music/releases). Every available build is listed there with its APK and SHA-256 checksum; if the page has no release asset, a public APK is not yet available. Verify the checksum before installing. Android TV/box models and NAS products are not broadly qualified.

## What it does

- Browse local SAF folders and SMB 2/3 or WebDAV music locations.
- Scan a library with search, album/artist/folder views, favorites, and recent items.
- Play locally or stream remote files, retain queues of up to 10,000 items, and recover playback state after process restart.
- Show LRC and enhanced LRC lyrics with manual timing offset.
- Choose the Hi-Fi Classic or Modern Art theme and standard or large TV text.
- Export/import settings, server profiles, playlists, favorites, current queue, and lyric offset. Exports are plaintext and include private connection details; passwords and folder permissions must be re-entered after restore.

The library and queue each support up to 10,000 entries. The 10,000-track first scan (≤30 minutes) and unchanged rescan (≤5 minutes) goals have not yet been measured on a representative retail NAS. Physical Android TV and retail SMB/WebDAV qualification are still in progress.

## Install and upgrade

See [Installation and recovery](INSTALLATION.md). The package ID is `dev.aural.tvmusic`; install a newer signed APK over the existing app to retain app data. Do not uninstall or clear app data during an upgrade. If Android reports a signature conflict, stop and contact support before removing the installed copy.

## Privacy and support

Read [Privacy and data handling](PRIVACY.md) before configuring a server or exporting a backup. For help and feature requests, use [Issues](https://github.com/yimgruui/aural-music/issues). Never include a server address, share path, username, password, exported backup, or unsanitized log. See [the security policy](SECURITY.md) for vulnerability reports.

## Source and licenses

The current basic version is free to use under the [binary use terms](LICENSE.md). Future advanced features and versions may have separate prices and terms. Please share the official download link rather than redistributing the APK.

The complete Aural app source is not published in this repository. This repository hosts user documentation and release assets. Each release includes the license and notice files packaged in that APK, a runtime dependency inventory, the version-matched FFmpeg decoder source archive, and the exact MPL-2.0 Public Suffix List source used by OkHttp, with provenance and checksums. The automated verification badge checks release asset integrity and selected license/source files; it is not a security assessment or a legal-compliance certification.

The current preview UI is Chinese. English UI and automatic following of the device language are deferred to a future version and are not included in this test build. The current preview also does not include an equalizer/DSP, gapless playback/crossfade, visualizer, art screensaver, additional theme packs, ASS/TTML lyrics or online lyric search. Those ideas have no promised delivery dates; see [the roadmap](ROADMAP.md).

The playback engine includes AndroidX Media3 and an LGPL-2.1-or-later [FFmpeg](https://ffmpeg.org/) decoder build. Its matching source is attached to the same [release](https://github.com/yimgruui/aural-music/releases). See the bundled notices and [rebuild/replacement instructions](REBUILDING.md). The release verification workflow checks APK signatures, package/version metadata, and published checksums.


## 中文说明

Aural Music 是一款面向 Android TV 的本地优先音乐播放器，可播放 SAF 授权的本机音乐，以及用户自行配置的 SMB 2/3 和 WebDAV 音乐目录。它支持遥控器操作、曲库搜索与分类浏览、最多 10,000 首的播放队列、进程重启恢复、LRC/增强 LRC 歌词、Hi‑Fi Classic 与 Modern Art 两种主题，以及设置/收藏/歌单/队列等数据的 JSON 备份恢复。

当前测试版界面为中文。英文界面与自动跟随系统语言已留待后续版本，本测试包尚未包含。上方图中的曲库、播放、歌词与主题设置页面来自 API 34 Android TV 模拟器的实际 1920×1080 截图；右侧未来功能面板是概念图，均未实现。

请只从 [GitHub Releases](https://github.com/yimgruui/aural-music/releases) 下载 APK，并核验同一发布页提供的 SHA-256。若尚无正式发布附件，请勿使用其他来源的 APK。升级时将新 APK 直接安装到原有应用上，不要卸载或清除数据；签名冲突时停止操作并联系支持。

曲库与播放队列上限均为 10,000 项。首扫 30 分钟、未变化重扫 5 分钟是目标值，尚未在真实 NAS 上验证。备份 JSON 不加密，会包含服务器地址、路径和用户名；密码、SAF 授权、扫描索引和播放历史不会导出。详见[安装与恢复](INSTALLATION.md)、[隐私说明](PRIVACY.md)和[功能路线图](ROADMAP.md)。

当前版本可免费个人使用，Aural 自有源码保持私有，APK 不授权再分发；第三方开源组件仍按各自许可证执行。高级功能不在此测试版中，未来版本可能另行定价。
