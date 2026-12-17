# Connection and Routing

## First, what Kamand is not

Kamand is a **media downloader, not a VPN**. It does not install a system tunnel, it does not change your IP for other apps, and it has no server of its own. The routing described here exists for one purpose only: letting Kamand's own downloads reach sites that sanctions or filtering block, so you do not need a separate VPN or filter-breaker just to download.

## How a download finds its route

You never configure anything. In the default automatic mode:

1. The app detects your public IP and country and shows both to you (Diagnostics).
2. On an unrestricted network, downloads go direct and the internal route never starts.
3. On a restricted network (Iranian IPs), downloads that need it go through the app's own internal route: the official [Aether](https://github.com/CluvexStudio/Aether) core binary, unmodified, run as a separate process by Kamand. Direct connections stay direct, and the choice is made per site, not just per country — Iranian sites such as Aparat are always direct.
4. Extraction tries the preferred route first and falls back to the other; a download refused with a geo-block error is retried once on the direct route.
5. Psiphon is the last resort, never the default: when a platform refuses the normal exit, that platform alone is retried through a second Aether process chained into Psiphon. It is never the route for all traffic.

Protocol order inside the internal route is fixed (MASQUE over HTTP/3 first, then gool — WireGuard over MASQUE — then WireGuard, with MASQUE over HTTP/2 as the last fallback), and an attempt only counts when real traffic verifiably flows. The identity the core needs is created automatically on first run, kept in the app data folder, and reused while it works. Credentials are never logged.

## The three connection modes (Settings)

- **Automatic** (default): the app decides per site, as above.
- **Your own connection**: everything runs on your own connection; the app's internal route is never used. If you already run your own VPN, this is the mode that leaves it in charge.
- **The app's own connection**: everything Kamand does travels its own separate route, and never falls back to your connection when that route is down.

Whichever mode you pick, only Kamand's own traffic is affected. Nothing else on your computer changes.