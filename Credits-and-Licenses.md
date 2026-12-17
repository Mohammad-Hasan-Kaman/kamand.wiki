# Credits and Licenses

Kamand's own code is GPL-3.0. Every project, component and idea it builds on keeps its own license and is credited here. Full notices: [THIRD_PARTY_NOTICES.md](https://github.com/Mohammad-Hasan-Kaman/kamand/blob/main/THIRD_PARTY_NOTICES.md) and [NOTICE](https://github.com/Mohammad-Hasan-Kaman/kamand/blob/main/NOTICE).

| Project | License | How Kamand uses it |
|---|---|---|
| [Aether](https://github.com/CluvexStudio/Aether) (CluvexStudio) | AGPL-3.0 | Internal routing core for Kamand's own downloads. Official binary, unmodified, run as an external process; Kamand never links or modifies its code. |
| [PattN](https://github.com/patterniha/PattN) (patterniha) | GPL-3.0 | Architecture reference only: PattN — a fork of [v2rayN](https://github.com/2dust/v2rayN) — integrates the Aether core into a desktop client the same way, and its bundled signed Psiphon server-list approach is followed, reimplemented independently. No PattN code is copied or bundled. |
| [TubeGrab](https://github.com/lilawmir09/TubeGrab) (lilawmir09) | MIT (its `pot/` part GPL-3.0-only) | Reference downloader Kamand is measured against; the popular-platform list was completed from TubeGrab's list (Vimeo, Dailymotion, Bilibili, TED, Archive.org tiles). No TubeGrab code is copied or bundled. |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Unlicense | Search, extraction and downloading. Bundled binary. |
| [Psiphon Tunnel Core](https://github.com/Psiphon-Inc/psiphon-tunnel-core) (Psiphon Inc.) | GPL-3.0 | Last-resort egress chained inside the Aether process when a platform refuses the normal exit. Bundled official binary, unmodified. |
| [aria2](https://github.com/aria2/aria2) | GPL-2.0 | Multi-connection downloads on the direct route. |
| [FFmpeg](https://ffmpeg.org) (GyanD/codexffmpeg essentials build) | GPL | Merging streams and audio conversion. |
| [Aurora Store](https://github.com/whyorean/AuroraStore) device profiles (whyorean) | GPL-3.0 | Device profile data for the Google Play client, compiled in. |
| [gplaydl](https://github.com/mitchfizz05/gplaydl) (mitchfizz05) | — | The Google Play client's wire protocol (checkin, auth, details, purchase, delivery) was implemented from the flow gplaydl documents; reimplemented independently, no code copied. |
| [APKPure](https://apkpure.com) | — | Mirror the Google Play card downloads APK files from; the card says so. |
| [Simple Icons](https://github.com/simple-icons/simple-icons) | CC0-1.0 | The six dedicated-platform glyphs. |
| [Vazirmatn](https://github.com/rastikerdar/vazirmatn) | OFL-1.1 | Bundled interface font, unmodified. |
| [Electron](https://www.electronjs.org/) / Chromium / Node.js | MIT / BSD-3-Clause | Application runtime. |
| Site favicons in the interface | each owner's trademark | Bundled solely to identify that site (nominative use). |

Platform names and logos (YouTube, Instagram, TikTok, X, Pinterest, Spotify, Telegram and the rest) belong to their owners; Kamand is not affiliated with or endorsed by any of them.