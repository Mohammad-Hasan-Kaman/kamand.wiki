# Getting Started

## System requirements

- **Operating system:** Windows 10/11, 64-bit
- **Processor:** dual-core, 2 GHz or faster
- **Memory:** 4 GB RAM minimum, 8 GB recommended
- **Disk space:** about 1 GB for installation, plus space for your downloads

## Install

1. Download `Kamand-Setup-<version>.exe` from the [Releases](https://github.com/Mohammad-Hasan-Kaman/kamand/releases) page and run it. Releases are installer-only — there is no portable build.
2. Windows 10/11, x64. The installer is per-user by default and includes an uninstaller.
3. Builds are not code-signed yet, so Windows SmartScreen may show an "unknown publisher" warning on first run. That is expected; you can verify the SHA-256 checksum printed in the release notes.
4. Everything needed is bundled (download engine, ffmpeg, aria2 and the routing cores). No separate downloads, no setup steps, no account.

## First download

1. Paste a link on Home, or open the platform's own tile and paste there. The platform is detected automatically.
2. The detail page shows the real qualities the site offers for that item, each with a size. Pick one — or audio-only, or video-only.
3. The download joins the queue. Pause, resume, cancel and retry live on its row; finished files are in the Library and in your downloads folder.

Pasting several links at once enqueues all of them.

## If a site is restricted on your network

Do nothing. Kamand decides per site whether a download goes direct or through its own internal route, and says quietly which route a site is using. See [[Connection and Routing]]. Kamand is a downloader, not a VPN: your browser and other apps are untouched.
