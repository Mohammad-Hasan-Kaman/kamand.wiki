# Privacy and Security

- Kamand collects nothing and has no server of its own: no accounts, no analytics, no telemetry.
- Your public IP is fetched only to show it to you and to decide whether a download needs the internal route.
- Settings, queue and history are stored locally in the app's data folder.
- A sign-in session, when you make one, is captured in the app's own login window and stored locally; platform passwords are typed on the platform's own page and are never seen or stored by the app. The single exception is an optionally remembered page-scan sign-in, kept solely as an OS-encrypted value (see [[Page Scan]]).
- Kamand is a downloader, not a VPN: it does not route other apps' traffic and does not change your system connection.
- A built-in blocklist of adult sites (128 domains, subdomains included) is always on; downloads, previews and playlist loads from those hosts are refused. There is no setting for it.
- To report a vulnerability, see [SECURITY.md](https://github.com/Mohammad-Hasan-Kaman/youtube-downloader/blob/main/SECURITY.md).