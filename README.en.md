# DSH in Hand (掌上 DSH)

English · [简体中文](README.md)

<p align="center">
  <a href="https://github.com/dingchenhui0618-arch/dsh-in-hand/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dingchenhui0618-arch/dsh-in-hand?display_name=tag&amp;sort=semver&amp;label=&amp;style=flat-square&amp;color=2ea44f"></a>
  <img alt="A web page, no app to install" src="https://img.shields.io/badge/form-web_page%C2%B7no_install-2ea44f?style=flat-square">
  <img alt="Platform: iOS Safari and Android Chrome" src="https://img.shields.io/badge/platform-iOS_%C2%B7_Android-0071e3?style=flat-square">
  <img alt="Runtime dependencies: 0" src="https://img.shields.io/badge/deps-0-8957e5?style=flat-square">
  <img alt="DSH >=0.2.1-rc.2 <0.3.0" src="https://img.shields.io/badge/DSH-0.2.1_%E2%80%93_0.3.0-4d6bfe?style=flat-square">
  <a href="https://github.com/dingchenhui0618-arch/dsh-in-hand/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dingchenhui0618-arch/dsh-in-hand/actions/workflows/ci.yml/badge.svg?branch=main&amp;style=flat-square"></a>
  <a href="https://www.npmjs.com/package/dsh-in-hand"><img alt="npm" src="https://img.shields.io/npm/v/dsh-in-hand?style=flat-square"></a>
  <a href="LICENSE"><img alt="license Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square"></a>
</p>

<p align="center">
  Your desktop DSH sessions, in the phone browser: watch them run, approve a tool call, answer a question — no app to install.
</p>

https://github.com/user-attachments/assets/387ffe91-c94d-4e78-86e9-51b52213d25e

<p align="center"><em>The 45-second brand film, Deep Signal. The phone footage in it comes from the repo's <a href="docs/demo.html">demo page</a> (redacted sample data and simulated responses) with a simulated iOS shell on top — it is not a real device capture.</em></p>

| Item | What it means |
|---|---|
| Form | One web page (`/taskwatch`) — no app, no app store |
| Platform | iOS Safari · Android Chrome; can be added to the home screen as a PWA |
| Runtime deps | **0** — a single-file page, no framework, no CDN, works offline |
| DSH version | `>=0.2.1-rc.2 <0.3.0` (declared in `engines.dsh`; tested end to end on the Windows desktop build, nightly channel) |
| Public access | Built-in relay: no public IP, no port forwarding |
| Authorisation | One scan from the desktop sidebar's **Phone pairing** panel; a 6-digit code still works. Per device, revocable anytime |

**This is a plugin for DSH (DeepSeek Harness) that puts a desktop agent session into a phone browser:** you watch it run, approve a tool call, and answer a question from the phone, without installing an app. The plugin serves one narrow page, `/taskwatch`, from your own DSH instance; the phone reaches it over your LAN, or through a relay you run yourself. It is **not** a cloud service, **not** a native app, and it does **not** upload your files to a third party.

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#interface">Interface</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="#how-the-phone-gets-in">How the phone gets in</a> ·
  <a href="#phone-pairing">Phone pairing</a> ·
  <a href="#install">Install</a> ·
  <a href="#config">Config</a> ·
  <a href="#security">Security</a> ·
  <a href="#honest-limits">Honest limits</a> ·
  <a href="#docs">Docs</a>
</p>

## Quick start

1. **Install the plugin** on the machine running DSH: `dsh plugin --profile web add dsh-in-hand`.
2. **Restart DSH** — close and reopen the desktop client, or run `dsh web` if you started it from a shell. Plugin rows come from the profile's bundle graph, so nothing changes until you restart.
3. **Bring the phone in** — in the desktop sidebar open **Phone pairing** and scan the QR code with the phone camera (it rotates every 60 s and works once). Without a camera, type the 6-digit code from the same panel: LAN is `http://<computer-LAN-IP>:3099/taskwatch`, from outside use the relay's HTTPS domain.

## Interface

<p align="center">
  <img src="docs/assets/hero-en.webp" width="100%" alt="On the left the desktop DSH: sidebar, a conversation and a pending approval card; on the right a new conversation in DSH in Hand: the whale mark, three suggested questions and the composer">
</p>

<p align="center"><em>Desktop on the left, phone on the right: one DSH. Talk to it from your phone, and approvals are one tap away too.</em></p>

<p align="center">
  <img src="docs/assets/flow-approve.gif" width="240" alt="The home approval card: tap “Approve once”, confirm in the second step, the card turns into “submitted · allowed once”">
  <img src="docs/assets/flow-sessions.gif" width="240" alt="Tap ☰ to open the drawer: workspace and actions first, scroll down to the session list, open one">
  <img src="docs/assets/flow-theme.gif" width="240" alt="Set the text size to large in the drawer, then switch to dark and land on a dark home">
</p>

<p align="center"><em>Left: approve from the home card · Middle: pick a session in the drawer · Right: text size and light/dark.</em></p>

A static frame shows the hierarchy — and the run bar added in v1.10.0:

<p align="center">
  <img src="docs/screenshots/current/home-pending.png" width="300" alt="Phone home: brand row “3 to approve · 3 running”, a high-risk approval card, the running section and the composer">
</p>

<p align="center"><em>Home: `3 to approve · 3 running` on top, the first card approves with one tap, the composer is pinned at the bottom.</em></p>

While a turn is running the header grows one 44px **run bar** — `Step 3 · editing a file` on the left, `1:37 elapsed` on the right. The step count comes from that turn's own `step/start` frames and the current action from the latest tool call without a result; there is deliberately **no percentage bar**, because the host never says how many steps a turn will take. The right frame is also **simple mode**: the composer keeps only `+ / input / send`, and the two metric rows fold into the drawer.

<p align="center">
  <img src="docs/screenshots/current/runbar.png" width="300" alt="Run bar above the conversation: Step 3 · editing a file, 1:37 elapsed; the composer has just plus, input and send">
</p>

<p align="center"><em>Run bar + simple mode: which step, what it is doing, how long it has been at it — visible at a glance.</em></p>

The home "running" list holds three items, so four or five sessions mean scrolling — the parallel view ("running" header, or drawer → **Parallel view**) fixes the order to one sentence: **needs you (to approve / to answer) → failed → running → recently finished**, newest activity first inside each group. It is grouping, not colour: remove every colour and failures still sit above running and idle sessions.

The page is **not a dashboard**: one human-readable status line on top (tap for numbers), the conversation in the middle, data tables in the drawer, tool calls translated into plain words (`pwsh` → "run command"), streamed text touching a single node. Motion is "paper ink" — at most 3px of travel, every animation carries information, no glow, no fireworks. Why each screen is ordered this way is in `docs/notes/impl.md` and the screenshot index.

## Capabilities

| Capability | What you get |
|---|---|
| **Keep talking** | The same sessions as the desktop: answer from the phone and it continues, token by token. Interrupt, switch sessions and models, reorder the next-turn queue ("send now" uses the host's native steer). |
| **Approve once** | While a phone page is online the approval card grows "Approve once / Reject". No phone, a timeout, or the desktop acting first hands it straight back; there is no always-allow, and duplicates get `409`. |
| **Answer questions** | Option prompts and plan approvals work too: single / multi select, several questions, custom answers; submit stays disabled until every question has an answer. |
| **Two steps for risk** | Risk is judged on the host side (`assessRisk`) and the page only receives `risk:'high'`; on a high-risk card "Approve once" first expands the tool and the reason, and only "Confirm" submits. |
| **Deliverables inline** | Generated images and PDFs open on the same page (50 MB per file); attachments are sniffed by content, not by extension. |
| **Shoot and send** | The camera button opens the system camera and the thumbnail lands in the composer; before sending it is resized to 1600px on the long edge, so the original never leaves the phone. |
| **Devices and entries** | The drawer lists recently used devices and revokes them one by one (revoking yourself asks twice); several home/office machines become one entry list you switch between. |
| **Push to your wrist** | When something is stuck, push it to Feishu, WeChat (ServerChan) or straight to the lock screen with Web Push — no third-party account, no cost. |
| **Confirmation forms** | With `dsh-genui` installed, `dsh-ui` fences in an assistant reply render as tappable forms on the phone (text / radio / checkbox / input / textarea / submit). |
| **Progress you can see** | The run bar shows the step, which file is being edited, and how long it has been running. The clock ticks every second and a reconnect does not repaint the screen. |
| **Simple mode** | One switch in the drawer's display settings hides the two metric rows and folds attach/camera into a single "+" (files, photos and camera all remain). Remembered per phone, off by default. |

Every version's failure semantics and the reasons behind them live in `docs/notes/features.md` (with screenshots for notifications, camera and confirmation forms).

## How the phone gets in

| Route | Address | Requires |
|---|---|---|
| **Scan** (easiest) | Desktop sidebar → **Phone pairing** → phone camera | Relay running; a public code needs the relay and the host to share one ticket secret |
| **6-digit code** | `http://<LAN IP>:3099/taskwatch` (same Wi-Fi) or the relay's HTTPS domain | The code in the panel: 2 minutes, 5 attempts, single use |
| **LAN direct** | `http://192.168.x.x:3099/taskwatch` | Relay started with an empty `.lan` marker file (or `RELAY_LAN=1`) |

The cookie you get lasts 30 days and slides on every visit. **Adding it to the home screen requires HTTPS** (or localhost): `http://` is not a secure context, so there is no PWA install and no offline shell. Both routes, the principles behind them and the layered 502 triage are in `docs/notes/remote.md`.

## Phone pairing

The sidebar's second entry does one thing: get a phone in.

| The relay runs on this computer | The relay is on a server and cannot be found locally |
|---|---|
| <img src="docs/screenshots/current/pair-panel.png" width="380" alt="The pairing panel in the desktop sidebar: a live QR code, a 6-digit code as fallback, recently seen devices with revoke"> | <img src="docs/screenshots/current/pair-panel-remote.png" width="380" alt="With no relay on this computer, the panel states the prerequisite under the remote QR code: one shared ticket secret and a relay at v1.1.0 or newer"> |
| Scan this, type nothing. | The panel states the prerequisites (state screenshot: domain replaced with an example). |

- **Scan.** The QR code rotates every 60 seconds. It does not contain the 6-digit code; it contains a **single-use hop ticket** (v3, audience `remote`, 60 s, burnt on use) appended to the LAN entry. The phone camera opens it, the relay redeems it, a 30-day cookie is set, and the browser lands on `/taskwatch` — no typing at all.
- **6-digit fallback.** Camera broken, or the screen is too far away: type the code from the panel. The panel asks the relay's own mint endpoint on your behalf (that endpoint only listens on loopback) and shows the result here.
- **Recently seen devices.** Which device, which entry, how long ago. Revoking takes two taps, and that device's next request gets `401` with a hint to pair again.
- **It says why when it cannot connect.** Relay not running / listening on loopback only / no `publicUrl` / a configured LAN address that is no longer on this machine — all four are named in the panel instead of leaving a dead QR code.

On one computer the relay needs no change: both sides share the ticket secret (`~/.dsh/taskwatch-ticket.key`). The QR code is drawn by the host itself (`lib/qr.js` over a vendored `qrcode-generator`, MIT) — **no runtime dependency**, no external image host.

**With the relay on a server** (the `docs/deploy/` layout) scanning still works, but two things must be true: that relay is **v1.1.0 or newer** (it verifies v3 tickets) and it uses the **same** ticket secret as this computer (pass `--ticket-secret-file` at install time, or write the value into `/etc/taskwatch-relay/env` as `TASKWATCH_TICKET_SECRET=`). Without them, asking for a code fails with "the relay is not running on this computer"; a scanned ticket can be minted but not redeemed, so the phone lands on the pairing page — use the older 6-digit route then (`ssh -N -L 13099:127.0.0.1:3099 root@your-server`, then open `http://127.0.0.1:13099/taskwatch/pair`).

**Acting from outside needs relay v1.2.0.** 1.1.0 forwards reads, messages and uploads only, so approving, answering, reordering the queue, revoking a device or configuring notifications from the phone answers 404. 1.2.0 extends the allow-list to 35 routes and advertises its capabilities in `/taskwatch/lan.json`; the plugin reads that and writes "needs 1.2.0" on the card instead of leaving a button that does nothing.

## Install

```sh
dsh plugin --profile web add dsh-in-hand
```

Then **restart DSH** — close and reopen the desktop client, or run `dsh web` if you started it from a shell. Plugin rows come from the profile's bundle graph, while client-side module metadata is cached per specifier with no invalidation path, so adding or removing a plugin always needs a restart.

- **Environment:** Node ≥ 20 (`engines.node`). `engines.dsh` declares `>=0.2.1-rc.2 <0.3.0` — that is the range tested end to end; anything lower (including the 0.1.x stable line) was never verified and may fail outright. The declaration matches the measurement, it is not a deliberately narrow gate.
- **No build step:** `lib/` is committed and runs as-is, and the client bundle is a plain script calling `window.__ModuleLoader__.load`; installing from source needs no build permission.
- **Local development** can point at a working copy: `dsh plugin --profile web add <absolute-path>/dsh-in-hand`. Paths inside a profile patch must be absolute (a relative path resolves against the patch file and breaks across drives).
- **A public entry assumes DSH Web is pinned to 3080:** the desktop build hardcodes `--port 0` (a random port each start), and the only entry that survives upgrades is a profile patch overriding the `webserver` row. How to write that patch, and the three places to change together when the port changes, are in `docs/notes/remote.md`.

## Config

```yaml
- insert:
    - id: dsh-in-hand
      name: dsh-in-hand
      config:
        publicUrl: https://dsh.example.com
        lanUrl: http://192.168.1.5:3099     # LAN entry of the relay (token-gated)
        approveFromPhone: true              # default true; false falls back to observe-only
        approvalTimeoutMs: 120000           # default 120000, allowed 10000-600000
        riskConfirm: true                   # default true; false keeps only the badge, click submits
        # highRiskPatterns:                 # 19 defaults; providing a list replaces it
        #   - rm -rf
```

- `publicUrl` only decides what the public entry looks like; it also reads the `DSH_TASKWATCH_PUBLIC_URL` environment variable. No domain is hardcoded. Without it, remote `ticket` requests answer `409 no-public-entry`.
- `approveFromPhone: false` makes the phone observe-only: both kinds of pending item are shown, no action buttons appear.
- Out-of-range values are clamped to the nearest bound and warn at startup instead of silently falling back. `highRiskPatterns` takes at most 64 entries of up to 120 characters each.
- **The plugin's own routes have no token gate** (the relay does the authorisation), so point `lanUrl` at a relay that authenticates, not straight back at the plugin host.

## Security

Plain facts, no promises — the full reasoning is in `docs/notes/security.md`:

- **The agent runs as you.** A session executes with your user account's permissions under whatever preset DSH is using (`danger-full-access` by default). The phone page is another way to drive that session, so treat access to it as access to a terminal on this machine.
- **Approvals happen on the phone; every failure falls back to the desktop.** No phone online, a hidden page, an abort signal, or a timeout (default **120 s**, `approvalTimeoutMs`, 10000–600000) all hand the request back. There is no always-allow: a decision succeeds once — a duplicate gets `409`, an expired or already-returned request `410`.
- **High-risk actions need two steps.** The host decides risk from `toolName + reason + displayReason` (19 patterns by default) and sends only `risk: high | normal` to the page. On a high-risk card, "Approve once" opens an in-card confirmation with the tool and the reason, and only "Confirm" submits. `riskConfirm: false` skips that second step and keeps the badge only.
- **Files are read one at a time.** `/taskwatch/file` serves a single file referenced by that session's messages, up to **50 MB**. No directory listing, no globs, no parent-directory access; symlink escapes are rejected. `DSH_TASKWATCH_ROOTS` is unchanged: `~/.dsh/attachments` and `~/.dsh/outbox`.
- **Devices can be revoked.** Each browser gets an HttpOnly cookie; the ledger keeps a readable summary name, first/last seen, entry, pairing count and a revoked flag — no IP, no full UA. At most 50 devices, entries idle for 30 days are dropped. This is not an account system.
- **The phone never stores the full command text.** Audit lines keep `{at, session, toolName, outcome, by, risk, reason?}` with `reason` cut to 120 characters; question audits keep the title, outcome and counts, not the selected option or the custom answer.
- **Starring uses GitHub OAuth Device Flow (v1.8.23).** Tapping "star" only opens a panel; the access token lives in host memory for a few seconds, is used immediately for that one star, then nulled — never logged, never written to disk, never returned to the page. Empty scope (public star only). This happens only after your own click and your own confirmation on GitHub; there is no automatic or bulk starring.
- **Do not expose DSH itself.** The plugin registers only its own `/taskwatch` routes and listens on loopback; it does not proxy the GUI. A public entry must go through a relay that whitelists paths and checks a token or a short-lived ticket. Never publish port 3080 directly.

| <img src="docs/screenshots/current/risk-card.png" width="300" alt="A high-risk card on the phone: red badge, tool and reason, confirm button"> | <img src="docs/screenshots/current/approval-card.png" width="300" alt="An approval card on the phone: approve once / reject, with a countdown"> |
|---|---|
| A high-risk request: the card says what will change before anything runs. | A normal approval: one decision, a countdown, and a fallback to the desktop. |

## Honest limits

- **UI copy is Chinese only.** There is no i18n yet; this file documents the plugin, it does not translate the interface.
- **On iOS, add it to the Home Screen to get the app-like shell** (icon, fullscreen, no address bar). That is a PWA, not a native app, and there is no true background refresh: polling stops when you leave the page and resumes when you come back.
- **Files outside `attachments` / `outbox` that the session never referenced stay invisible**, even if you know the path: the read route widens only to absolute paths quoted in that session's messages, one file per request.
- **The service has no authentication of its own.** Never expose it directly to the internet; put a relay in front.
- **`/taskwatch/session` covers in-memory sessions only.** A session on disk but not loaded cannot be read — the route says so instead of returning an empty list.
- **Lists cap at 40 rows** (30 in the GUI panel); a single message over 4000 characters is truncated.
- **The phone cannot edit an existing long text input** on the agent's behalf; it approves one tool call and answers one question at a time.
- **The run bar says which step, never how many remain.** The host exposes no total per turn, so the bar reports steps taken and elapsed time instead of drawing a percentage.
- **Acting from outside needs relay v1.2.0**; on 1.1.0 the approve / answer / device / notification routes answer 404, and the page says the version is too old instead of leaving a dead button.
- **Sub-agent sessions do not appear in the phone lists** — they are internal workers, and their logs need the parent address.
- **Real-device verification is incomplete.** Screenshots and interaction checks come from real Chrome over CDP (DPR 2, 390 px wide) with injected data; the iOS Safari camera entry, HEIC input, a 2.5 MB upload on a weak network, Wi-Fi ↔ 4G switching, ten minutes locked, and returning through the iOS bfcache have only been simulated.
- **The page has no CSP yet.** It shares an origin with the DSH Web GUI, which has no auth and defaults to `danger-full-access`, so any missed escape is a lost entry point. Four sinks (body, tool tip, tool name, session title) go through `textContent` or `esc()` and are pinned by contract tests, but that is a **proxy**, not "the whole page is XSS-free". Adding a sha256-hashed `Content-Security-Policy` is the most valuable next hardening step.

The full list — SSE disconnect edges, cold-session titles, session ids that are layout rather than redaction, the real-device status of the v1.8.1 file widening — is in `docs/notes/limits.md`.

## Docs

The detailed notes are kept in Chinese, one file per topic:

| Topic | File |
|---|---|
| Each capability: why it works this way, failure semantics, which version added it | [`docs/notes/features.md`](docs/notes/features.md) |
| Implementation notes: polling, reconnect, no full re-render, end-to-end traps | [`docs/notes/impl.md`](docs/notes/impl.md) |
| Every HTTP route, its body, its error codes, and what it reads from the host | [`docs/notes/api.md`](docs/notes/api.md) |
| Two entries, SSH reverse tunnel, ticket format, 502 triage | [`docs/notes/remote.md`](docs/notes/remote.md) |
| Security boundaries in full (ticket single-use, file widening, star authorisation) | [`docs/notes/security.md`](docs/notes/security.md) |
| Known limits in full, and what has not been verified on a real phone | [`docs/notes/limits.md`](docs/notes/limits.md) |
| What each check script proves, and why the host half is pinned too | [`docs/notes/dev.md`](docs/notes/dev.md) |
| Relay deployment (three steps, nginx template, health check) | [`docs/deploy/README.md`](docs/deploy/README.md) |
| Screenshot index and history | [`docs/screenshots/README.md`](docs/screenshots/README.md) |
| A demo page you can open in a browser, nothing to install | [`docs/demo.html`](docs/demo.html) |

## Development

```sh
npm run check                   # bundle, file boundaries, upload route, page contract and ticket HMAC tests
node scripts/make-icons.mjs     # regenerate icons (hand-rolled PNG encoder, zero dependencies)
node scripts/make-demo.mjs      # generate docs/demo.html (fake data, for screenshots and previews)
```

All 29 scripts in `check` really run: `check-bundle.mjs` imports the host half and asserts the `name` / `apply` / `inject` exports, `cordis.patch.yml`, `exports` and the `dsh` metadata; `check-files.mjs` covers 75 file boundaries; `check-webpush.mjs` compares byte for byte against the RFC 8291 Appendix A vectors; and when the relay checkout exists locally, the check **spawns a temporary instance on a scratch port** (never the 3099 production process) — otherwise it SKIPs explicitly.

What each script proves, and why even "installed but silently broken" traps are written as assertions, is in `docs/notes/dev.md`.

## License

Apache-2.0, see [LICENSE](LICENSE).
