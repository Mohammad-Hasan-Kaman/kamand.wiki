# Privacy and Security

- Kamand collects nothing and has no server of its own: no accounts, no analytics, no telemetry.
- Your public IP and country are fetched only to decide the route a download needs.
- Settings, queue and history are stored locally in the app's data folder.
- A sign-in session, when you make one, is captured in the app's own login window and stored locally; platform passwords are typed on the platform's own page and are never seen or stored by the app. The single exception is an optionally remembered page-scan sign-in, kept solely as an OS-encrypted value (see [[Page Scan]]).
- Kamand is a downloader, not a VPN: it does not route other apps' traffic and does not change your system connection.
- A built-in blocklist of adult sites (129 domains, subdomains included) is always on; downloads, previews and playlist loads from those hosts are refused. There is no setting for it.
- To report a vulnerability, see [SECURITY.md](https://github.com/Mohammad-Hasan-Kaman/kamand/blob/main/SECURITY.md).
