# Brave Tab Messenger (experimental v0.1)

Send an HTTP(S) tab **with a short explanatory note** between Brave browsers using the **existing Brave Sync bookmark channel**, without Pushbullet, a new account, or your own server.

👉👉 **CAUTION: This is vibe-coded and untested!!!!** 👈👈

## Features and benefits
- Right-click a page > **Send tab with note**, or open the extension popup.
- Choose a named destination device; include up to **500 characters** of context.
- Receiver gets a desktop notification (where supported), clickable to open the URL, and a persistent local inbox in the popup.
- Cross-network delivery through your existing Brave Sync chain, including after temporary disconnection.
- No external extension backend, network requests, analytics, or dependencies.
- Messages are stored as encoded bookmark titles in a dedicated synced folder. Brave Sync's documented client-side encryption protects synchronized bookmark content in transit through Brave's servers. **Base64 is encoding, not additional encryption.** All devices in the chain can decrypt the content.

## Build / compile
This is a plain JavaScript **Manifest V3** extension. **No compilation or package installation is necessary.** `manifest.json` is the entry point. Optional syntax checks: `node --check background.js && node --check popup.js && node --check options.js`.

## Install on two computers
1. In Brave on **both** computers, join the **same Brave Sync chain** at `brave://settings/braveSync` and enable **Bookmarks** synchronization. This extension does **not** require Open Tabs sync.
2. Extract this ZIP into a permanent directory on each computer.
3. Visit `brave://extensions`, enable **Developer mode**, click **Load unpacked**, and select the directory containing `manifest.json`.
4. Open extension **Details > Extension options** and give each installation a distinct device name.
5. Keep Brave running on both machines and allow bookmark sync to complete. Open the extension popup on each machine and click **Refresh** until the other device appears.
6. Open an ordinary `https://` webpage on computer A, right-click > **Send tab with note**, enter a note, select computer B, and click **Send**.
7. On B, wait for sync and a notification; click it to open the page. Alternatively open the extension popup and check **Received tabs**. Test in reverse too.

**Troubleshooting:** Confirm Bookmarks sync is enabled and that the folder `Brave Tab Messenger [sync]` and its bookmarks appear on both devices in Bookmark Manager. Click Refresh in the popup. Sync may be delayed. If a destination is missing, restart Brave on both computers. Notifications may be blocked by OS/browser settings. Inspect service worker errors from `brave://extensions` > extension > Service worker.

## Architecture
- `background.js`: service worker; local installation UUID, bookmark discovery/advertisements, message creation, scan/dedupe, notification click handling.
- `popup.html` / `popup.js`: compose and view received messages.
- `options.html` / `options.js`: rename the local device.
- `.github/copilot-instructions.md`: detailed requirements, design, and extension guidance.

Each device publishes a `BTMDEVICE1:` bookmark. Sending creates a `BTM1:` bookmark whose title contains Base64-encoded UTF-8 JSON with message ID, source/destination IDs, URL, title, note, and timestamp; bookmark URL is the original page URL. Each installation scans the shared folder when bookmark events fire and via a **one-minute alarm**. Only the addressed installation displays the message. Seen IDs and inbox are stored in `chrome.storage.local`.

## Security and important limitations
- **Experimental proof of concept; not independently audited or end-to-end tested across two Brave installations.** Bookmark sync event behavior, title-length limits, and latency require real-world testing.
- No guarantee of immediate delivery, exactly-once delivery across resets, or delivery acknowledgment. A successful **Send** means bookmark creation succeeded, not that the receiver has received it.
- Messages and advertisements **remain as bookmarks indefinitely** in this version; manually deleting them removes them from synced devices. Do not delete them until tests are complete.
- **Every device in the Brave Sync chain** receives the bookmark and can decode its content. The recipient ID is a display filter, **not recipient-only cryptography**. Anyone with access to the local bookmark store, browser profile, or Sync chain secret may read messages. URLs also appear as ordinary bookmark URLs.
- Sync encryption is provided by Brave, not this extension. Brave's design says synced data is client-side encrypted; this is **not** a guarantee against compromised endpoints, malicious updates, implementation defects, or metadata exposure.
- Only HTTP(S) URLs are accepted. Avoid sharing credentials, secret-bearing URLs, or confidential work information without appropriate organizational approval.
- Bookmark folder names are not guaranteed unique; multiple simultaneous first launches could create duplicate folders. For the first test, initialize one browser and let it sync before initializing the other.
- Notification icon is a minimal placeholder. Automatic opening without user interaction is deliberately not enabled.

## Future improvements
Integration tests with two browser profiles, robust multi-folder discovery, bookmark payload-length testing, acknowledgment/expiry protocol, bounded retention/cleanup, stronger sender validation, and optional recipient-only encryption.

## References
- [Brave Sync v2 architecture](https://github.com/brave/brave-browser/wiki/Brave-Sync-v2)
- [Brave Sync help](https://support.brave.app/hc/en-us/articles/360059793111-Understanding-Brave-Sync)
- [Chrome extensions API](https://developer.chrome.com/docs/extensions/reference/api/bookmarks)

License: MIT (see LICENSE).
