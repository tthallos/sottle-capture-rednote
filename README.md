# sottle-capture-rednote

Community declarative capture plugin (`kind: "capture"`) for **Sottle** that syncs **RedNote (小红书)** favorites (`收藏`) and likes (`赞过`) into your local Sottle knowledge base.

## How It Works

This plugin contains **zero executable JavaScript** — only `manifest.json` and a pure declarative JSON `recipe.json` executed locally by **Sottle Capture v1.1+**'s built-in Isolated-World Capture & Anti-Risk Engine:

- **Live Click Capture**: Like or bookmark a note on `www.xiaohongshu.com` to archive it immediately.
- **Passive Browse & Lossless Upgrade**: Naturally browsing your Favorites/Likes syncs new cards, and opening any note detail modal upgrades the saved item with full body text, `#hashtags`, and all gallery images.
- **Manual Catch-Up & Optional Schedule**: Sync notes you saved on mobile directly from **Sottle Capture Dashboard → Site Plugins** with human-paced scrolling, incremental early-stop (stops after 5 already-saved notes), in-page modal detail hydration, and an instant 60-minute circuit breaker if any verification prompt appears.
- **Permanent Offline Media**: Captures already-loaded cover and gallery photos directly from the browser canvas into Sottle's local `sottle-capture://` store so images never break when signed CDN URLs expire.

## Privacy & Safety

- Runs exclusively in Chrome's Isolated World — never hooks `window.fetch`, `XMLHttpRequest`, or page globals.
- Never forges signatures or bypasses captchas/rate limits.
- 100% local-first: data flows only to `http://127.0.0.1:43822` on your Mac.
