# Security policy

## Reporting a vulnerability

Please do not post an unpatched vulnerability, exploit steps, credentials, server addresses, or sensitive logs in a public issue. Use [GitHub's private vulnerability reporting](https://github.com/yimgruui/aural-music/security/advisories/new) to send a confidential report to the maintainers.

Include the affected Aural version, Android version/device family, impact, and safe reproduction steps. Redact local paths, server hosts, usernames, passwords, exported backup JSON, and personal media information.

## Scope

The app handles local files, SAF grants, server profiles, encrypted saved passwords, playback queues, and user-configured SMB/WebDAV endpoints. The public repository contains release assets and user documentation; the complete app source is maintained privately. A successful build or emulator test is not a security certification.

## Supported release

After releases begin, report against the newest signed version listed on [Releases](https://github.com/yimgruui/aural-music/releases). Security reports are accepted before the first APK is published; older versions may not receive fixes.
