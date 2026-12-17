# Credits and Licenses

Kamand's own code is GPL-3.0. Every project, component and idea it builds on keeps its own license and is credited here. Full notices: [THIRD_PARTY_NOTICES.md](https://github.com/Mohammad-Hasan-Kaman/youtube-downloader/blob/main/THIRD_PARTY_NOTICES.md) and [NOTICE](https://github.com/Mohammad-Hasan-Kaman/youtube-downloader/blob/main/NOTICE).

| Project | License | How Kamand uses it |
|---|---|---|
| [Aether](https://github.com/CluvexStudio/Aether) (CluvexStudio) | AGPL-3.0 | Internal routing core for Kamand's own downloads. Official binary, unmodified, run as an external process; Kamand never links or modifies its code. |
| [PattN](https://github.com/patterniha/PattN) (patterniha) | GPL-3.0 | Architecture reference only: PattN — a fork of [v2rayN](https://github.com/2dust/v2rayN) — integrates the Aether core into a desktop client the same way, and its bundled signed Psiphon server-list approach is followed, reimplemented independently. No PattN code is copied or bundled. |
| [TubeGrab](https://github.com/lilawmir09/TubeGrab) (lilawmir09) | MIT (its `pot/` part GPL-3.0-only) | Reference downloader Kamand is measured against; the popular-platform list was completed from TubeGrab's list (Vimeo, Dailymotion, Bilibili, TED, Archive.org tiles). No TubeGrab code is copied or bundled. |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Unlicense | Search, extraction and downloading. Bundled binary. |
| [Psiphon Tunnel Core](https://github.com/Psiphon-Inc/psiphon-tunnel-core) (Psiphon Inc.) | GPL-3.0 | Last-resort egress chained inside Aether for a platform that refuses the normal exit. Official binary, unmodified. Its signed server list ships unmodified and is verified before use. |
| [aria2](https://github.com/aria2/aria2) | GPL-2.0 | Multi-connection downloads on the direct route. Bundled binary, unmodified. |
| [FFmpeg](https://ffmpeg.org) (GyanD/codexffmpeg essentials build) | GPL | Merging streams and audio extraction. Bundled binary. |
| [Aurora Store](https://github.com/whyorean/AuroraStore) device profiles (whyorean) | GPL-3.0 | Device-profile data values for the Google Play client; no code bundled. Anonymous Play sessions come from Aurora's public dispenser. |
| [gplaydl](https://github.com/mitchfizz05/gplaydl) (mitchfizz05) | — | The Google Play client's wire format was cross-checked against gplaydl's published behaviour; Kamand's client is an independent implementation. |
| [APKPure](https://apkpure.com) | — | Mirror the Google Play card downloads APK files from; the card says so. Not served by Google. |
| [Simple Icons](https://github.com/simple-icons/simple-icons) | CC0-1.0 | The six dedicated-platform brand marks. |
| [Vazirmatn](https://github.com/rastikerdar/vazirmatn) | OFL-1.1 | Bundled interface font, unmodified. |
| [Electron](https://www.electronjs.org/) / Chromium / Node.js | MIT / BSD-3-Clause | Application runtime. |
| Site favicons in the interface | each owner's trademark | Bundled solely to identify that site (nominative use); not covered by Kamand's license. |

Platform names and logos (YouTube, Instagram, TikTok, X, Pinterest, Spotify, Telegram and the rest) belong to their owners; Kamand is not affiliated with or endorsed by any of them.