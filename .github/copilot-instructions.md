# Copilot instructions: Brave Tab Messenger

## Product specification
Build and maintain a Brave-compatible Manifest V3 browser extension providing a Firefox-like **Send Tab to Device** workflow plus a user-authored explanatory note. No Pushbullet, additional third-party relay, extra account, or self-hosted service. Use the existing Brave Sync **bookmarks** channel. The user wants direct targeted delivery and notifications, not manual browsing through synchronized tabs. Network-agnostic across machines in the same Brave Sync chain. Preserve the security properties of Brave's documented client-side encryption, but never claim that a target device alone can decrypt a bookmark: all chain members can.

## Current MVP
- Right-click menu and toolbar popup for sending active HTTP(S) page.
- URL, title, target device, free-text note <=500 characters.
- Locally generated UUID and editable device name; synced discovery advertisement.
- Notification and click-to-open; local inbox; event-triggered scan plus one-minute alarm fallback; local duplicate suppression.
- Zero external runtime dependencies, no network fetch, no remote telemetry.
- Source is directly loadable via `brave://extensions` > Developer mode > Load unpacked.

## Design overview
`manifest.json` registers `background.js` as the MV3 service worker. The worker maintains a dedicated bookmark folder named `Brave Tab Messenger [sync]`. Device advertisements use `BTMDEVICE1:` prefix; message records use `BTM1:` prefix. JSON records are UTF-8 Base64 encoded into bookmark titles. The message bookmark URL equals the shared URL. All chain devices sync these records, but only a matching `to` UUID is displayed. Inbox and seen IDs are in `chrome.storage.local`, which is **not** Brave Sync. `popup.js` communicates with the service worker using `chrome.runtime.sendMessage`; `options.js` edits local device naming.

## Engineering rules
- Maintain MV3 compliance, least privilege, strict HTTP(S) URL checks, safe DOM rendering (`textContent`, not `innerHTML`), and no `eval` or remote scripts.
- Do not introduce external relay services or transmit notes to any service except Brave's own bookmark sync.
- Treat synced bookmark payloads as **untrusted input**. Validate schema, type, length, URL, and identifiers before opening or displaying. Consider maliciously large or truncated titles.
- Preserve versioned record prefixes and document any wire-format change. Avoid duplicate notifications and races from simultaneous bookmark events.
- Do not equate Base64 with encryption; encryption is provided by Brave Sync. Explicitly document the privacy boundary: any chain member can read all bookmark records.
- Never silently delete synced bookmarks; add acknowledgments and retention controls before implementing cleanup.
- Keep the README accurate about untested behavior and sync latency. No claims of guaranteed delivery.

## Test plan
1. Install on two distinct Brave profiles/devices in the same chain with Bookmarks enabled.
2. Verify advertisement replication, discovery and rename propagation.
3. Send short and 500-character notes; inspect title truncation and decoding.
4. Test notification and click-to-open, popup inbox, duplicate suppression, offline receiver and later reconnect.
5. Verify unrelated bookmarks are ignored; malformed records and unsafe URL schemes cannot open.
6. Check cold-start, worker suspension, browser restart, OS notification permission, duplicate folder creation, and multiple devices.
7. Review bookmark records in Bookmark Manager to ensure user understands persistent metadata.

## Known MVP gaps
No acknowledgment, automatic cleanup, recipient-only encryption, guaranteed sync latency, or automated browser integration test suite. Initial folder creation is not race-proof; encoded bookmark title length may be limited by Brave. Prioritize these before production release.
