# TriKey Vault Web

**Zero-knowledge 3-key security, in the browser.** TriKey Vault Web is the web edition of the TriKey Vault security product: client-side AES-256-GCM encryption with three-key custody, a zero-knowledge relay for secure hand-off, a sensitive-data scanner, and integrity tooling. Everything that matters happens in your browser with WebCrypto; the server only ever sees ciphertext.

![Project status](screenshots/00-project-status.png)

## Features

- **3-Key Vault.** Encrypt text or files with a fresh 256-bit AES-GCM key per vault. The key is split into three custody keys (XOR 3-of-3, or Shamir 3-of-5 over GF(256)); an optional passphrase adds memory-hard key stretching.
- **Encrypt Anything.** Whole files and folders, with progress and a verified round trip.
- **Secure Transit.** A scrambled hand-off: per-chunk HKDF keys, random chunk order, padding, all-or-nothing release and replay protection, delivered through an in-memory, ciphertext-only relay with a 15-minute TTL and burn-after-read.
- **Data Masker and Smart Scan.** Detects SSNs, Luhn-valid card numbers, emails, phone numbers, IP addresses, API keys, names and addresses; signature rules for risky file content; an optional local AI pass (Ollama, loopback or private network only).
- **Integrity.** SHA-256/384/512 and HMAC-SHA-256 for files and text, with a verified-match badge against an expected checksum.
- **My Vault.** Encrypted library, key custodians, recovery cards and key-file verification.
- **Network map and service launcher.** Discovers hosts and services on private and Tailscale ranges only, and opens them in one click.
- **Hardening.** Panic wipe, idle auto-lock, 30-second clipboard auto-clear, zero-knowledge inspector before any upload, strict schema checks, per-user rate limits, loopback-only bind, optional tailnet login allow-list.
- **Installable PWA** with a command palette (Ctrl+K).

![3-key vault](screenshots/01-encrypt.png)
![Encrypt anything](screenshots/11-encrypt-anything.png)
![Integrity](screenshots/05-integrity.png)

## Install

Requirements: Python 3.10+ (standard library only for the server). Optional: Node 18+ for the browser test suite.

~~~bash
git clone <this repo> trikey && cd trikey
python3 server.py                      # serves the web app on 127.0.0.1:8111
~~~

Run it as a user service and publish it privately on your tailnet:

~~~bash
cp trikey.service ~/.config/systemd/user/ && systemctl --user enable --now trikey
tailscale serve --bg --https=8446 http://127.0.0.1:8111
~~~

Configuration (environment variables): `TRIKEY_OLLAMA_URL`, `TRIKEY_AI_MODEL`, `TRIKEY_ALLOWED_LOGINS`.

## Source code

The source code in this repository is encrypted with [git-crypt](https://github.com/AGWA/git-crypt) so it cannot be copied or misused.
The README, documentation, screenshots and user-facing install scripts stay readable.
Access to the source is available on request: open an issue or contact the repository owner [@lildonny901](https://github.com/lildonny901).
Once you have a key file: `git clone <repo-url> && cd <repo> && git-crypt unlock /path/to/key`.

## License

Copyright (c) 2026 Buford. All rights reserved. See [LICENSE](LICENSE).
