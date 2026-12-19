# Troubleshooting

- **SmartScreen warns on first run.** Builds are not code-signed yet; the warning is expected. Verify the SHA-256 in the release notes, then "More info" → "Run anyway".
- **Instagram says an account is needed.** Instagram refuses most anonymous reads. Sign in on the Instagram page inside the app with your own account (see [[Sign-In and Accounts]]).
- **YouTube asks for a bot check.** The app retries through other player clients automatically; signing in on the YouTube page is the stronger answer.
- **A site says "not supported yet".** The engine does not know that site yet. The message carries a button to tell the developer about it.
- **A download is slow.** Speed through the internal route is bounded by that route; direct downloads are as fast as your connection and the source site allow. The platform page shows which connection is in use.
- **TikTok profile listing times out.** It can on slow or filtered networks; retry, or paste a direct video link instead.
- **A platform refuses the route.** Some sites refuse certain network exits; the app says so in plain words and retries the other route where that can help. It never fails silently.
