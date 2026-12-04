# Dokiman Desk · a Kiro Crew app

**A school's signing desk inside Kiro Crew.** A Haitian school or civil registry signs diplomas, transcripts and birth certificates on its own computer. The signing key never leaves that computer, and the desk keeps working when the internet is down.

| | |
|---|---|
| 🖋️ **This app** (Kiro Crew) | https://github.com/bastien509/dokiman-desk |
| 🌐 **Dokiman live site** (verify what the desk signs) | https://dokiman.amah.ai |
| 💻 **Main project** (wallet, verifier, registry, Kiro spec) | https://github.com/bastien509/dokiman |
| ▶️ **Dokiman demo video** | https://www.youtube.com/watch?v=TScVk4OhNr4 |
| 🎬 **The desk running in Kiro Crew** (57 s screen recording) | [`docs/video/desk-in-kiro-crew.mp4`](docs/video/desk-in-kiro-crew.mp4) |

Kiroween 2026 · Built with **Kiro** (IDE and Kiro Crew) · MIT license · Every key and record in this build is **DEMO** data.

![The desk in Kiro Crew: unlock the keystore, pick a signing key, fill in a diploma](docs/img/desk-walkthrough.gif)

*Recorded in Kiro Crew on 3 Dec 2026, shown 2.5× faster. A wrong passphrase is refused (`WRONG_PASSPHRASE`), the right one unlocks the keystore, then the signing key and the record form appear.*

## Why it exists

In Haiti, armed groups have burned schools and archives. Students lose the diplomas they worked years for, and some end up buying fake papers. **Dokiman** gives records back their proof: the school signs the record, the student keeps it in an encrypted wallet, and anyone checks it with one scan.

The weak point of any signing system is the school's private key. If it sits on a server, one breach can sign fake diplomas for everyone. **Dokiman Desk puts the key on the school's own computer, inside Kiro Crew, locked with a passphrase.** Schools in Haiti lose power and internet often, so the desk is built to work offline too.

## What it does

| | |
|---|---|
| **Private key stays on this computer** | Keys live in one file, `data/keys/keystore.json`, sealed with AES-256-GCM under a key derived from the desk passphrase with scrypt (N = 2¹⁷). The `keys/` folder is declared in `credentialMasks`, so Kiro Crew hides it from every other sandboxed process. The keystore locks itself after 15 minutes without use. |
| **Signs records with honest trust levels** | Diplomas, transcripts and birth certificates, Ed25519. A school can sign **ISSUED** (from its own files) or **RECONSTRUCTED** (rebuilt from surviving evidence after the archive was lost). It **refuses DECLARED** records: only the holder makes those, with witnesses, so a school can never make a self-declared record look institution-confirmed. |
| **Evidence stays private** | For a reconstructed record, evidence files (a photo of an old report card, a teacher's grade sheet) are hashed in the browser with WebCrypto. Only the description and the SHA-256 go into the record. The files are never uploaded, not even to the desk's own backend. |
| **Three ways to hand the record over** | A verification link, a QR code (SVG) and a `.dokiman.json` file. The live verifier answers Valid, Altered, Revoked, Unknown issuer or Unreadable. |
| **Revocation that survives a power cut** | Revoking a record signs a `RECORD_REVOKE` request and puts it in an **outbox**. It is sent to the Dokiman registry; if the school is offline, it waits and is sent on the next try. Each request ends as `sent`, `already`, `rejected` (with the reason) or `queued`. |
| **Keys** | Create, unlock and lock the keystore. Generate a new DEMO key, or import a DEMO seed. A key belongs to one issuer, so a card can't be signed with another school's key. |
| **Four languages** | Kreyòl, French, Spanish and English. |
| **No AI** | Every verdict comes from signatures anyone can check. |

| Keystore locked | Unlocked: keys and the sign form |
|---|---|
| ![The Dokiman Desk page in Kiro Crew, keystore locked, asking for the desk passphrase](docs/img/keystore-locked.png) | ![The unlocked desk: the DEMO lycee-demo-soleil 2026 key and the Sign a record form](docs/img/unlocked-keys-and-sign.png) |

| Record form and revocation | A signed DEMO diploma |
|---|---|
| ![The record form with the issue date in local time, and the Revoke a record section](docs/img/record-form-and-revoke.png) | ![A DEMO diploma signed in the desk, with its QR code and ISSUED stamp](docs/img/desk-in-kiro-crew.png) |

![Signing keys: the loaded DEMO key, Generate a new DEMO key, and Import a DEMO key from a seed](docs/img/signing-keys.png)

## How it works

```mermaid
flowchart LR
  P["School staff<br/>desk passphrase"] --> K["Encrypted keystore<br/>scrypt + AES-256-GCM<br/>hidden by credentialMasks"]
  K -->|"unlocked in memory only"| S["Python backend<br/>Ed25519 signing"]
  U["Desk page in the<br/>Kiro Crew dashboard"] -->|"gateway-signed requests"| S
  S --> R["Signed record<br/>link · QR · .dokiman.json"]
  R --> V["Dokiman verifier<br/>on any phone: Valid"]
  S -->|"RECORD_REVOKE"| O["Outbox<br/>queued when offline"]
  O -->|"sent when online"| L[("Dokiman public registry<br/>dokiman.amah.ai")]
  L --> V
```

- **Inside Kiro Crew.** The manifest ([`app.json`](app.json)) declares a Python backend on an automatic port with a `/health` check, one dashboard page (`/apps/dokiman-desk`, a React module built to `ui/dist/index.mjs` with the Kiro Crew SDK), a scoped API permission and `credentialMasks: ["keys/"]`. It is off by default: the school has to trust and enable it.
- **Every request is checked.** Every route except `/health` must carry Kiro Crew's gateway signature, and the backend checks it with Kiro Crew's own `verify_proxy_request`.
- **Python and TypeScript agree byte for byte.** The desk is Python; Dokiman's verifier is TypeScript. Both read the same [shared test vectors](test-vectors/dokiman-v1.json): canonical JSON, key IDs, envelopes, deterministic Ed25519 signatures, log hashes. A diploma signed in this desk inside Kiro Crew checks **Valid** on the live site.
- **The only outbound call** is the outbox sending revocations to the registry (`permissions.network`).

## Install in Kiro Crew

Requires Kiro Crew 0.13.1 or later. The UI bundle (`ui/dist/index.mjs`) is committed, so no build is needed.

```bash
git clone https://github.com/bastien509/dokiman-desk
kirocrew app install ./dokiman-desk
```

Then open the Kiro Crew dashboard, **trust** and **enable** "Dokiman Desk" (third-party app backends stay off until you trust them). To update after a change, use **Sync** on the app's card in the Library.

**Try it:**
1. Create a keystore with a passphrase, or unlock it.
2. Import the public DEMO key for *Lycée DEMO Soleil*. Its seed is the SHA-256 of `dokiman demo key: lycee-demo-soleil 2026`:
   ```powershell
   $t = "dokiman demo key: lycee-demo-soleil 2026"; -join ([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes($t)) | ForEach-Object { $_.ToString("x2") })
   ```
   Put that key's issuer ID, `lycee-demo-soleil`, and a label containing DEMO.
3. Sign a diploma, scan the QR with your phone: **Valid** on dokiman.amah.ai.

**Full test steps for judges** (revoke from the desk, Unknown issuer with a generated key, the `.dokiman.json` file on the site, evidence hashing, languages), each with its expected result: [Demo test, part 2](https://github.com/bastien509/dokiman/blob/main/docs/DEMO-TEST.md#part-2-the-kiro-crew-app-dokiman-desk).

The demo seeds are public on purpose, so anyone can try signing. A real school would press **Generate**, keep its key locked in the desk, and Dokiman would vet the school before adding its key to the registry.

## Measured results

| What | Result |
|---|---|
| Tests | **61 passing** (pytest, 3 Dec 2026): keystore, records, outbox, HTTP server with gateway-style signatures, manifest, i18n, shared vectors, UI layout (a real browser test), issue date |
| Python vs TypeScript | the desk reproduces every signed record in the shared vectors byte for byte, signatures included |
| In real use | a DEMO diploma signed in the desk inside Kiro Crew checks **Valid** on https://dokiman.amah.ai |
| Bugs found by running it in Kiro Crew | the page was cut off by the dashboard's styles (a browser test failed first, then the fix); the default issue date used UTC, so an evening signing in Haiti showed tomorrow's date (fixed to the local date, with a test) |

```bash
python -m venv .venv
.venv/Scripts/python -m pip install cryptography==47.0.0 pytest     # macOS/Linux: .venv/bin/python
cd ui && npm ci && cd ..                                              # only for the UI layout test
.venv/Scripts/python -m pytest tests
```

Kiro Crew runs the backend on its own bundled Python, which has `cryptography` but not pytest. [`tools/smoke_run.py`](tools/smoke_run.py) starts the real backend on that interpreter and runs the demo flow end to end.

## Layout

```
app.json              Kiro Crew manifest
backend/server.py     HTTP server: gateway check, keystore, keys, records, revocations, outbox
backend/desk/         canonical JSON, record rules, Ed25519 signing, keystore, outbox
ui/                   the dashboard page (React + Kiro Crew SDK), built to ui/dist/index.mjs
tests/                pytest suite (61 tests)
test-vectors/         shared vectors, the same file the TypeScript core is tested against
tools/                smoke run on Kiro Crew's Python, revocation end-to-end check
docs/                 screenshots, walkthrough GIF, screen recording
```

## How it was built

**Kiro** built this app from the Dokiman spec and steering (in the [main repo's `.kiro/`](https://github.com/bastien509/dokiman/tree/main/.kiro)): it scaffolded it with `kirocrew app init`, wrote the backend, keystore, outbox, page and tests, and installed it with `kirocrew app install`. The founder trusted and enabled it in Kiro Crew and signed DEMO records with it. Running it there exposed the cut-off page, which Kiro fixed with a failing browser test first. The issue-date fix and this standalone repository were done outside Kiro; the main repo's [Kiro journal](https://github.com/bastien509/dokiman/blob/main/docs/kiro-journal.md) records every step.

The source of truth is the `crew-app/` folder of the [Dokiman repo](https://github.com/bastien509/dokiman/tree/main/crew-app); this repository is the same app, published on its own so it can be installed directly.

## License

MIT, copyright (c) 2026 Petit Sebastien. See [LICENSE](LICENSE).
