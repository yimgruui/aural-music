# Aural Music product guide

Aural Music is an Android TV music player for music stored on local folders, SMB 2/3 shares, and WebDAV servers. The interface is designed for a D-pad remote and a 10-foot viewing distance. It does not require an Aural account or an Aural-hosted music service.

![Actual API 34 emulator screenshots of the library, player, lyrics, appearance submenu, and clearly marked future-feature concepts](images/aural-tv-product-renders.svg)

The four current screens in this image are actual captures from the API 34 Android TV emulator at 1920×1080. The emulator has no seeded music, so the library, player and lyrics panels show their real empty states. The lower panel is concept art for features that are not implemented. These images are not physical-TV or NAS acceptance evidence. See the [feature roadmap](ROADMAP.md) for status and constraints.

## Current v1 preview

### Music sources and library

- Choose local files or folders through Android's Storage Access Framework (SAF).
- Save SMB 2/3 and WebDAV server profiles, browse folders, choose library roots, and scan tracks into a Room-backed local index.
- Browse tracks, artists, albums, and folders; search, sort, use favorites, and return to recently played items.
- Read available title, artist, album, genre, duration, and artwork metadata. When tags are missing or unreadable, Aural keeps a usable filename-based entry.
- The library and playback queue each have a 10,000-item limit. The interface loads library results in pages so a large index does not require rendering every row at once.

First-scan and unchanged-rescan goals are 30 minutes and 5 minutes respectively for 10,000 tracks, with a responsive interface and cancellation. These targets have fixture coverage but have **not** been measured on a representative retail NAS. A 10,000-track AVD fixture measures algorithmic behavior, not NAS throughput.

### Playback and recovery

- Play local content or stream supported files from configured SMB 2/3 and WebDAV roots.
- Use the queue, previous/next, seek, repeat, shuffle, pause and resume controls from the TV interface and Android media session.
- Restore the ordered queue, selected track, position and playback modes after the app process restarts. Playback resumes paused when restored from a portable backup.
- See readable playback errors for common permission, authentication, missing-file, network, seek/range and decoding failures.

Retail TV audio routes, DAC output formats, and device-specific decoder behavior are not qualified by emulator tests. The supported hardware list remains open; Android API 26 is the current install floor, not a tested-device promise.

### Lyrics and themes

- Display timestamped LRC and enhanced/per-word LRC sidecars, with automatic sibling matching where the selected storage provider permits it.
- Associate a lyric file manually and adjust lyric timing with a saved offset.
- Select Hi-Fi Classic or Modern Art. The themes use different library, player and lyrics layouts, while nested settings follow the selected palette.
- Choose standard or large TV text. The larger preset is designed for couch viewing; physical overscan and true 4K layouts still require device checks.

ASS, TTML, online lyric search and shared/cloud lyrics are outside the current v1 preview. The current app UI is Chinese; English UI and automatic system-language following are deferred to a future version and are not part of this test build.

### Portable backup and privacy

The user-triggered JSON backup can include settings, server profile fields, descriptive library roots, playlists, favorites, the current queue/index/position and lyric offset. Import previews a whole replacement of that scope. The library index is rebuilt by scanning after local folders are authorized and remote servers are available; playback history is not exported.

The JSON is **not encrypted**. It includes private connection details such as server addresses, paths and usernames. Passwords and SAF grants are excluded and must be re-entered or re-authorized after restore. Protect exported files accordingly; do not attach them to public issues.

Saved server passwords are encrypted in app-private storage using an Android Keystore key. Aural has no account or analytics backend in this preview. The app connects only to local sources and the SMB/WebDAV servers configured by the user; WebDAV password authentication requires HTTPS. See [Privacy and data handling](PRIVACY.md) for the engineering summary.

## Installation and release status

The package name remains `dev.aural.tvmusic`, preserving the path for compatible signed in-place upgrades. Install a newer official APK over the existing app; do not uninstall or clear app storage if you need to retain settings and library state. If Android reports a signing conflict, stop and contact support rather than removing the installed app. The full install/recovery steps are in [Installation and recovery](INSTALLATION.md).

No public APK is available until one appears on [GitHub Releases](https://github.com/yimgruui/aural-music/releases). A locally signed 0.3.6/code 9 preview has passed the local checks and API 34 TV AVD suite, but it has not been published or accepted on a physical TV or retail NAS. Use only the APK, checksum, release notes and matching source files attached to the same official release.

## 中文说明

Aural Music 是面向 Android TV、为遥控器操作和客厅观看距离设计的音乐播放器。它优先访问用户选择的本机音乐目录，也可连接 SMB 2/3 和 WebDAV。应用不需要 Aural 账号或 Aural 托管的音乐服务。

上方曲库、正在播放、歌词和主题子菜单均为 API 34 Android TV 模拟器的真实截图（1920×1080）。模拟器没有导入演示音乐，因此曲库为空；这些截图用于如实展示现有界面，不代表电视/NAS 的实机验收。底部未来功能卡片是概念图，当前没有实现。

### 当前测试版功能

- 通过 Android SAF 选择本机文件或文件夹；保存 SMB 2/3、HTTPS WebDAV 服务器资料，浏览远端目录、选择音乐根目录并扫描到本地 Room 曲库。
- 浏览歌曲、艺人、专辑和文件夹；搜索、排序、收藏、查看最近播放与历史记录。曲库分页加载；曲库和播放队列上限均为 10,000 项。
- 本机播放或从 SMB/WebDAV 流式播放；支持队列、上一首/下一首、定位、循环、随机、暂停/继续、Android 媒体会话和进程重启后的播放状态恢复。
- 显示 LRC 与增强/逐字 LRC 歌词；在存储提供方允许时自动匹配同目录歌词，也可手动关联并调整同步偏移。
- Hi‑Fi Classic 和 Modern Art 两个主题在曲库、播放、歌词主页面采用不同布局；设置子菜单保持一致的结构并沿用当前主题配色；提供标准和大字选项。
- JSON 备份可迁移设置、服务器资料、目录描述、播放列表、收藏、当前队列/位置及歌词偏移。导入前会预览并整体替换备份覆盖范围；密码和本机 SAF 授权需重新输入/授权，曲库需重扫，播放历史不导出。

### 验收边界

首扫 10,000 首音乐不超过 30 分钟、未变化重扫不超过 5 分钟是目标值，尚未在真实零售 NAS 上测量。模拟器验证不能证明电视解码器、HDMI/功放/DAC 输出格式或特定 NAS 兼容性。Android API 26 是安装下限，不是已通过认证的设备列表。

导出的 JSON **不加密**，包含服务器地址、共享路径和用户名；密码、SAF 授权、曲库索引与播放历史不会导出。不要把备份文件、服务器资料或未脱敏日志上传到公开 Issue。

当前界面仅提供中文。英文 UI 与自动跟随系统语言留待后续版本，本测试版不包含。均衡器/DSP、无缝播放/淡入淡出、可视化器、艺术屏保、额外主题包、ASS/TTML 和在线歌词搜索均未实现，也没有确定交付日期。

### 安装与发布

应用 ID 保持为 `dev.aural.tvmusic`。需要保留配置时，请将同一签名身份的新版 APK 覆盖安装，不要卸载或清除应用数据；若 Android 提示签名冲突，请取消安装并联系支持。APK 和对应 SHA-256 只会从[官方 Releases 页面](https://github.com/yimgruui/aural-music/releases)提供。只有在版本匹配的测试版公开后，页面才会出现可下载附件。

当前基础版授权与隐私边界见[使用条款](LICENSE.md)和[隐私说明](PRIVACY.md)；功能状态见[路线图](ROADMAP.md)。
