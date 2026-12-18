# Privacy and data handling

Aural Music is intended to play files from locations selected by the user. It does not require an Aural account. Server connections are made to the SMB or WebDAV endpoint configured by the user; local media and server files are read to browse, index, and play the selected library.

## Data stored on the device

- Server host/base URL, port, share/root path, username, and connection preferences are stored in app-private storage.
- Server passwords are stored separately using Android Keystore-backed encryption.
- The Room library database may contain file locations, available media tags, favorites, scan state, and playback-history entries.
- Playback preferences, playlists, queue state, and lyric offsets are stored locally.
- SAF permissions are granted and managed by Android's document picker.

## Network behavior

Aural connects to the configured SMB 2/3 or WebDAV server when browsing, scanning, reading metadata, loading lyrics, or streaming playback. WebDAV credentials require HTTPS. SMB transport protection depends on server negotiation. The app does not need an Aural-operated cloud music service for its core functions.

## Backup and deletion

The explicit JSON backup is plaintext. It includes server endpoints, paths, and usernames along with selected settings and music references. It excludes passwords, SAF grants, the scanned index, and playback history. Protect exported files as private connection data. Restore requires password re-entry, folder reauthorization, and a new library scan.

Android automatic app backup is disabled. Clearing app storage or uninstalling removes app-private settings and the indexed library. Aural does not intentionally delete server files or original media that the user has not placed under app-managed storage; confirm the selected storage location and provider behavior before removing the app.

For privacy questions or data-handling concerns, open a [support issue](https://github.com/yimgruui/aural-music/issues) without posting private server details or exported backups.


## 中文隐私与数据处理说明

Aural Music 用于播放用户选择位置中的音乐文件，无需 Aural 账号。服务器连接只发往用户配置的 SMB 或 WebDAV 地址；浏览、索引、歌词匹配和播放时会读取用户选择的本机/服务器音乐文件。

### 设备本地保存的数据

- 服务器主机名/基础 URL、端口、共享与目录路径、用户名和连接偏好保存在应用私有存储中。
- 服务器密码单独使用 Android Keystore 加密保存。
- Room 曲库可能包含文件位置、可读取的音乐标签、收藏、扫描状态和播放历史。
- 播放偏好、歌单、队列状态和歌词偏移保存在本机。
- SAF 文件授权由 Android 文档选择器授予和管理。

### 网络连接

浏览、扫描、读取标签、匹配歌词或流式播放时，应用会连接到所配置的 SMB 2/3 或 WebDAV 服务器。WebDAV 密码认证要求 HTTPS。SMB 传输保护取决于服务器协商。核心功能不依赖 Aural 云端音乐服务。

### 备份和删除

用户主动导出的 JSON 为明文，包含服务器地址、路径和用户名，以及所选设置和音乐引用；不包含密码、SAF 授权、曲库扫描索引和播放历史。恢复需重新输入密码、授权目录并重扫曲库。请按私有连接信息保护备份文件。

Android 自动应用备份已关闭。清除应用数据或卸载会删除应用私有设置和曲库索引。Aural 不会主动删除服务器端文件或用户未放在应用管理存储中的原始音乐；卸载前应确认存储位置和提供方行为。

当前版本不包含英文界面；英文 UI 与自动跟随系统语言计划留给后续版本。隐私问题请通过[支持 Issue](https://github.com/yimgruui/aural-music/issues)反馈，但不要附上私有服务器信息或备份文件。
