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
