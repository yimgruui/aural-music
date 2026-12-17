# Aural Music

[![Latest release](https://img.shields.io/github/v/release/yimgruui/aural-music?display_name=tag)](https://github.com/yimgruui/aural-music/releases)
[![Verify published release](https://github.com/yimgruui/aural-music/actions/workflows/verify-release.yml/badge.svg)](https://github.com/yimgruui/aural-music/actions/workflows/verify-release.yml)

Aural Music is a local-first music player for Android TV. It plays music selected from local storage and user-configured SMB 2/3 or WebDAV servers, with a searchable library, persistent playback queue, lyrics, and remote-control navigation.

## Download

No APK has been published yet. When the first build is released, it will be an early-access prerelease with its APK and SHA-256 checksum on [GitHub Releases](https://github.com/yimgruui/aural-music/releases). Verify the checksum before installing. Android TV/box models and NAS products are not broadly qualified.

## What it does

- Browse local SAF folders and SMB 2/3 or WebDAV music locations.
- Scan a library with search, album/artist/folder views, favorites, and recent items.
- Play locally or stream remote files, retain queues of up to 10,000 items, and recover playback state after process restart.
- Show LRC and enhanced LRC lyrics with manual timing offset.
- Choose the Hi-Fi Classic or Modern Art theme and standard or large TV text.
- Export/import settings, server profiles, playlists, favorites, current queue, and lyric offset. Exports are plaintext and include private connection details; passwords and folder permissions must be re-entered after restore.

## Install and upgrade

See [Installation and recovery](INSTALLATION.md). The package ID is `dev.aural.tvmusic`; install a newer signed APK over the existing app to retain app data. Do not uninstall or clear app data during an upgrade. If Android reports a signature conflict, stop and contact support before removing the installed copy.

## Privacy and support

Read [Privacy and data handling](PRIVACY.md) before configuring a server or exporting a backup. For help and feature requests, use [Issues](https://github.com/yimgruui/aural-music/issues). Never include a server address, share path, username, password, exported backup, or unsanitized log. See [the security policy](SECURITY.md) for vulnerability reports.

## Source and licenses

The current basic version is free to use under the [binary use terms](LICENSE.md). Future advanced features and versions may have separate prices and terms. Please share the official download link rather than redistributing the APK.

The complete Aural app source is not published in this repository. This repository hosts user documentation and release assets. Each release includes the license and notice files packaged in that APK, a runtime dependency inventory, and the version-matched FFmpeg decoder source archive with its build metadata. The automated verification badge checks release asset integrity and selected license/source files; it is not a security assessment or a legal-compliance certification.

The playback engine includes AndroidX Media3 and an LGPL-2.1-or-later [FFmpeg](https://ffmpeg.org/) decoder build. Its matching source is attached to the same [release](https://github.com/yimgruui/aural-music/releases). See the bundled notices and [rebuild/replacement instructions](REBUILDING.md). The release verification workflow checks APK signatures, package/version metadata, and published checksums.
