# Downloading

## Qualities and sizes

The qualities shown are the formats the site actually offers for that item, every one with a size: the real filesize, the extractor's approximation, or a bitrate-based estimate marked with `~`. The "best" option names its actual resolution. The detail page can also copy the selected format's direct stream link (signed, and it expires).

## Audio, video, subtitles, thumbnails

- Audio-only and video-only downloads where the site offers them.
- Subtitles are chosen per download, in the languages the video itself provides, saved next to the video as a separate `.srt`; manual tracks and auto-generated captions are listed in separate groups with real language names.
- The thumbnail can be saved next to the video as an image file, or skipped. Whether thumbnails are saved by default is a Settings option, and it is off by default.
- Every video downloads into its own folder, so companion files stay together.

## Playlists, channels, profiles, boards

Inside each platform's own page: load a whole listing, review the entries, pick the quality for that listing when you queue it, and queue all of them or just a selection. Quality is chosen per download, never per platform.

## Queue and history

- Simultaneous downloads are set in Settings to **Automatic** or a fixed number from **1 to 6**, always at full speed.
- Pause and resume (resumes from the partial `.part` file), cancel, retry.
- When the network fails, a download keeps retrying until it finishes or you cancel it; cancelled downloads never retry.
- The queue and the history survive restarts. Adding the same link and quality twice is refused instead of duplicated.

## Library

Browse, open and delete the files in your downloads folder from inside the app, with each file's thumbnail, and convert a downloaded video to an animated GIF where it sits.

## Faster transfers

On a direct connection, downloads run through the bundled aria2c with 16 connections per file, with an automatic fallback to the native downloader. Tunnel transfers stay native and use 16 concurrent stream fragments.
