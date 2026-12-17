# Build and Release

Requirements: Node.js 20+ and npm, on Windows (the packaged app targets Windows; the pure-logic unit tests run anywhere).

```bat
git clone https://github.com/Mohammad-Hasan-Kaman/youtube-downloader.git
cd youtube-downloader
build.bat
```

`build.bat` fetches the runtime binaries into `vendor\` (Aether with Psiphon, yt-dlp, ffmpeg and aria2). The engines are pinned to fixed upstream release tags and every download is SHA-256-verified; a vendor manifest records the exact engine versions shipped in the installer. It then installs dependencies and builds the installer. Individually:

```bat
npm install
npm run fetch:binaries
npm run dist
npm test
```

Releases are installer-only (`Kamand-Setup-<version>.exe`) with a SHA-256 checksum in the release notes. The license files (`LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`) are installed with the app. Contributing rules that keep feature claims honest are in [CONTRIBUTING.md](https://github.com/Mohammad-Hasan-Kaman/youtube-downloader/blob/main/CONTRIBUTING.md).