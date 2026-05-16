# *Nos* — A Single-File Nostr Client

A lightweight, self-contained [Nostr](https://nostr.com) client that lives entirely in one HTML file. No install, no build step, no server. Open it in a browser and you're on the decentralized social web.

![Nos screenshot](screenshot.png)

---

## Features

- **Key management** — Generate a new keypair or import an existing `nsec`. Keys never leave your browser.
- **Global feed** — Connects to public relays via WebSocket and streams real-time notes (kind:1).
- **Following feed** — Syncs your contact list and filters to people you follow.
- **Encrypted DMs** — End-to-end encrypted direct messages via [NIP-04](https://github.com/nostr-protocol/nostr/blob/master/04.md) (AES-CBC).
- **Profile editor** — Publish your name, bio, picture, and NIP-05 identifier.
- **Relay manager** — Add and remove relays, with live connection status.
- **Zero dependencies at runtime** — `@noble/secp256k1` is bundled directly in the file. Nothing to install.

**NIPs implemented:** 1, 3, 4, 7, 9, 19, 25

---

## Usage

### Option 1 — Just open it

Download `nos.html` and open it in Firefox or a Chromium-based browser. That's it.

> **Note:** Some browsers restrict WebSocket connections from `file://` URLs. If relays show as disconnected, use Option 2.

### Option 2 — Serve locally (recommended)

```bash
npx serve .
```

Then open `http://localhost:3000/nos.html`. Relays will connect reliably from an `http://` origin.

Alternatively with Python:

```bash
python3 -m http.server 3000
```

---

## Getting Started

1. Open the file — the onboarding screen appears automatically
2. **Generate Keys** to create a new Nostr identity, or **Import nsec** if you have an existing key
3. Write down your `nsec` somewhere safe — it cannot be recovered if lost
4. You're on Nostr

---

## Relay Troubleshooting

If you see all relays as disconnected:

- Open from `http://` instead of `file://` (see Option 2 above)
- Some relays (especially `relay.damus.io`) restrict connections from browser clients — try adding alternative relays in Settings:
  - `wss://relay.primal.net`
  - `wss://purplepag.es`
  - `wss://relay.snort.social`

---

## Privacy & Security

- Your private key (`nsec`) is stored only in your browser's `localStorage`
- No data is sent to any server — only signed Nostr events broadcast to relays you choose
- DMs are encrypted client-side before transmission (NIP-04)
- This is a personal/experimental client — review the code before using it with keys that hold significant value

---

## Built With

- [Nostr protocol](https://github.com/nostr-protocol/nostr)
- [@noble/secp256k1](https://github.com/paulmillr/noble-secp256k1) v1.7.1 — secp256k1 elliptic curve operations
- Browser WebCrypto API — SHA-256, AES-CBC
- Vanilla HTML/CSS/JS — no frameworks

---

## License

MIT License — see header of `nos.html` for full text.

Built by [Derek Jinishian](https://github.com/derekjinishian) / [Fairport Web Services](https://fairportwebservices.com)
