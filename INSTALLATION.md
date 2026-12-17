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
