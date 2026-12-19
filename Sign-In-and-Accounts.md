# Sign-In and Accounts

Kamand itself has no account and no server. Sign-in exists only because some sites — Instagram most often, YouTube under bot checks — refuse anonymous downloads.

In-app sign-in is offered for exactly these platforms: **Instagram, YouTube, TikTok, X, Pinterest, Reddit and Vimeo**.

- Each of those platform pages carries one slim sign-in row. The button opens the platform's real login page in a window inside the app, in that platform's own private session.
- You type your password on the platform's own page. For platform sign-ins the app never sees, receives, stores or logs it. When the sign-in lands, the window closes itself.
- The captured session stays on your machine, in the app's data folder, and is what that platform's downloads use. Signing out from the same row clears it.
- Instagram's session feeds the app's Instagram reads directly (posts, reels, stories, profile pictures, full carousels; highlights are not supported). For YouTube, TikTok, X, Pinterest, Reddit and Vimeo the session becomes a cookies file in the app's data folder for the download engine — the same session material a browser holds after signing in.
- Page scan offers the same in-app sign-in for login-gated pages; a completed scan sign-in can optionally be remembered as an OS-encrypted value only (see [[Page Scan]]).

If extraction fails with a login or bot-check error, the app says so in plain words and points at the platform page's Log in button instead of leaving a raw error on screen.
