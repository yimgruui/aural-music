# Install, upgrade, and recover Aural Music

## Requirements

- The current basic version is free to use under the [binary use terms](LICENSE.md); future advanced features may be priced separately.
- Android TV or an Android TV/Google TV device running Android 8.0/API 26 or later.
- Aural Music is designed for TV remotes. A successful install does not mean every TV model has been qualified.
- Releases are signed with the project's established key. An update works only while the publisher preserves that signing identity and uses a higher version code; Android checks the signature when you install.

## Install

1. Open [Releases](https://github.com/yimgruui/aural-music/releases) and download the APK plus its `.sha256` file.
2. Verify the APK hash on a trusted computer:

   ```sh
   APK='Aural-Music-0.3.4.apk'  # replace with the filename from the selected release
   sha256sum -c "${APK}.sha256"
   ```

   The checksum detects transfer errors; it does not independently prove who built the APK. Android verifies the APK signature during installation.
3. Install only APKs from the Aural Music Releases page. Transfer the APK to the TV using a trusted local method and open it with a file manager. Android may ask you to allow installation from that source; grant that permission only to the file manager you chose, and disable it again when installation is complete.
4. Launch Aural Music. Add local SAF folders or configure an SMB 2/3 or HTTPS WebDAV server.

## Upgrade without losing data

Install the newer signed APK over the existing app. Keep the same application ID (`dev.aural.tvmusic`) and confirm Android accepts its signature. Do not uninstall the old version, clear storage, or switch to a development/debug build; those actions can remove app data or create a signing conflict.

If Android says the update is incompatible or has a different signature, cancel installation. Preserve the installed app and its data, then contact [support](https://github.com/yimgruui/aural-music/issues).

## Back up and restore

Use **Settings → Backup and restore** before device replacement or risky changes. The JSON export is not encrypted. It includes settings, server endpoint/share/path and username, descriptive library roots, playlists, favorites, current queue/index/position, and lyric offset. It excludes passwords, SAF grants, indexed library contents, and play history.

Import previews and replaces the exported scope. After import, re-enter server passwords, reauthorize local folders, rescan the library, and confirm the queue before resuming playback. Store the exported JSON as private connection data.

## Troubleshooting

- **No audio files appear:** confirm the root path and credentials, grant the local folder again if needed, then rescan.
- **The app cannot read a saved local folder:** reselect the SAF folder; Android folder permissions do not transfer between devices.
- **A server password is rejected:** edit the server profile and enter the password again. Passwords are not included in exports.
- **Upgrade signature conflict:** cancel and ask for help before uninstalling the existing version.
- **Playback stops after a network interruption:** reopen the item or reconnect to the server; seek/recovery behavior depends on server support.

When reporting a problem, state the Aural version, TV model, Android version, and reproduction steps. Redact server addresses, account names, share paths, credentials, exported backups, and logs that contain local paths.

This product uses [FFmpeg](https://ffmpeg.org/) under LGPL-2.1-or-later. The matching source archive and license texts are attached to the same [release](https://github.com/yimgruui/aural-music/releases); see [decoder rebuild/replacement](REBUILDING.md).


## 中文安装、升级与恢复说明

### 安装要求

- Android TV 或 Android TV/Google TV 设备，Android 8.0/API 26 或更高。API 26 是安装下限，不代表所有电视均经过验证。
- 当前基础版按[二进制使用条款](LICENSE.md)可免费个人使用；未来高级功能可能单独定价。
- 新版本必须保持应用 ID `dev.aural.tvmusic` 和原签名身份，并使用更高 versionCode，Android 才会接受原位升级。

### 安装和升级

1. 从[官方 Releases](https://github.com/yimgruui/aural-music/releases)下载 APK 与同名 `.sha256` 文件。
2. 在可信电脑上运行 `sha256sum -c Aural-Music-版本号.apk.sha256` 校验传输完整性。校验和不单独证明 APK 的来源；Android 还会检查 APK 签名。
3. 只安装官方 Releases 页面中的 APK。通过可信的本地方式传到电视并用文件管理器打开。若系统要求允许未知来源安装，只对所选文件管理器授权，安装完成后关闭此权限。
4. 安装后打开 Aural Music，并添加本机音乐目录或配置 SMB 2/3、HTTPS WebDAV 服务器。
5. 升级时将新版 APK 直接安装到现有应用上。不要卸载旧版、清除应用数据或改装调试版。

如果 Android 提示签名不兼容，请取消安装，保留旧应用和数据，并通过[支持 Issue](https://github.com/yimgruui/aural-music/issues)联系开发者。

### 备份与恢复

换机或进行高风险变更前，在**设置 → 备份与恢复**导出 JSON。文件未加密，包含服务器地址、共享路径和用户名；不包含密码、SAF 授权、已扫描曲库和播放历史。请将它作为私有连接资料妥善保管，不要上传到 Issue。

导入会在预览后整体替换备份覆盖范围内的数据。恢复后请重新输入服务器密码、重新授权本机目录、重扫曲库，并确认队列后再继续播放。

### 常见问题

- **没有显示音乐：**检查目录、服务器路径和账号，重新授权本机文件夹后重扫。
- **保存的本机目录打不开：**重新选择 SAF 文件夹。Android 的目录授权不会自动迁移到另一台设备。
- **服务器密码被拒绝：**编辑服务器资料并重新输入密码；密码不包含在备份中。
- **升级签名冲突：**取消安装，先联系支持，不要先卸载原应用。
- **网络中断后播放停止：**重新连接服务器或重新打开曲目；定位和恢复能力取决于服务器实现。

报告问题时请提供 Aural 版本、电视型号、Android 版本和复现步骤，并删除服务器地址、账号、共享路径、凭据、备份文件及含本机路径的日志。

本产品使用 LGPL-2.1-or-later 许可的 FFmpeg。对应版本源码、许可证文本与重建说明随同一[发布版本](https://github.com/yimgruui/aural-music/releases)提供，详情见[解码器重建/替换说明](REBUILDING.md)。
