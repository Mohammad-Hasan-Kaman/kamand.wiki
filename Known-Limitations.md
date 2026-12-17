# Known Limitations

Stated plainly, so nothing here is a surprise:

- **Instagram without a session is limited.** Most anonymous reads are refused; in-app sign-in with your own account is the fix. Story highlights are not supported.
- **YouTube bot walls happen.** Automatic client rotation helps; in-app sign-in remains the stronger answer.
- **Spotify and Apple Music** tracks are matched to the same track on YouTube via public metadata and downloaded from there; the preview says so. DRM audio is not downloaded directly, and the matched version may not be the original performance.
- **Google Play** APKs come from APKPure's mirror: latest version only, one merged APK, not served by Google.
- **Subtitles** come only from the tracks the video itself carries.
- **Speed** through the internal route is bounded by that route.
- **Pinterest image-only pins** are implemented and unit-tested, but a purely image-only pin has not been verified live yet.
- Kamand is a downloader for Windows. It is **not a VPN**, not a browser, and not a system-wide filter-breaker; only its own downloads are routed.