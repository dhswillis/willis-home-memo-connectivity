---
type: memo
holding: willis-home-app
subject: Seamless iPhone ↔ Mac connectivity via zero-config auto-discovery + Cloudflare Quick Tunnel
author: Willis Holdings (implementation)
audience: Harrison Willis; future engineering instances
status: shipped, live
version: 1.0
date: 2026-07-06
supersedes: none
tags: [ios, mac-bridge, discovery, cloudflare, tailscale, mesh, remote-access]
---

# Memo — Seamless iPhone ↔ Mac connectivity

## Data Coverage

| Category | Status |
|---|---|
| **Ingested** | Source code (`www/home-mac-discovery.js`, `www/home-ws.js`, `scripts/wf-cart/wf_cart_server.py`, `scripts/wf-cart/wf_ws.py`, `scripts/wf-cart/wf_iosdata.py`, `~/.willishome/wf_tunnel.sh`, `~/Library/LaunchAgents/com.willis.home.{wf-cart-server,tunnel,headscale}.plist`); live smoke-test on each route |
| **NOT ingested** | Field data over cellular from an actual roaming iPhone (bridge + tunnel confirmed serving; iPhone rebuild pending user); URL-rotation frequency histogram (Cloudflare Quick Tunnels can rotate on daemon restart — empirical rate not measured yet) |
| **Withdrawn / contested** | None |
| **Confidence** | High for behavior on the Mac side (all routes exercised end-to-end). Medium for iPhone side (code shipped, physical test blocked on Xcode rebuild). Medium for uptime / URL persistence (only ~30 min of live data at time of writing) |

## 1. System overview

**What it is (plain English):** When the user opens Willis Home on their
iPhone, the app finds the Mac and connects — no URL to paste, no token
to copy, no VPN to toggle. Works on home Wi-Fi, on cellular, on a hotel
network, or on a coffee-shop Wi-Fi behind a captive portal.

**Exact spec:**

- **Client:** iOS Willis Home, `www/home-mac-discovery.js`. Runs a
  discovery race on app boot (1.5 s after launch), on every foreground
  return, and every 20 s while the cached URL is unhealthy.
- **Server:** FastAPI `wf_cart_server.py` on the Mac at `:8765`. Two
  new routes: `GET /whoami` (returns every URL the Mac is currently
  reachable at) and `POST /pair-auto` (returns the auth token if
  request source IP is LAN or Tailscale CGNAT).
- **Public front door:** Cloudflare Quick Tunnel via `cloudflared`,
  run as a launchd service (`com.willis.home.tunnel`). Proxies public
  HTTPS `*.trycloudflare.com` → `localhost:8765`. URL captured to
  `~/.willishome/tunnel_url`; `/whoami` reads that file and includes
  the URL in its response.
- **Discovery seed list (iOS):** LAN mDNS (`Harrisons-MacBook-Air.local`)
  + Tailscale hostnames + Tailscale CGNAT IP + Headscale tailnet name
  (future) + any previously-cached Cloudflare URL. Raced in parallel;
  first HTTP 200 on `/health` wins.
- **Persistence:**
  - `com.willis.home.wf-cart-server` — bridge itself
  - `com.willis.home.tunnel` — Cloudflare tunnel wrapper (keeps URL
    file live; restarts on crash via launchd `KeepAlive`)
  - `com.willis.home.headscale` — self-hosted mesh coordinator (idle,
    kept warm for future use)
- **Auth model:** Static token in `config.json` (`X-Willis-Token`
  header). Zero-touch bootstrap via `/pair-auto` — the Mac hands out
  the token if the caller's source IP is trusted (LAN or Tailscale
  CGNAT). Physical proximity to the LAN OR presence on the same
  tailnet **is** the authentication factor.

## 2. Architecture

![Architecture](MEMO-connectivity-architecture.png)

## 3. Setup checklist

Each row is a run-book item the Mac must satisfy for the seamless
experience to hold. A green box means the item was verified on
2026-07-06 during shipping.

| # | Rule | Criterion | Role | Verified |
|---|---|---|---|---|
| 1 | Mac bridge auto-starts on boot | `com.willis.home.wf-cart-server` loaded via `launchctl bootstrap` | Foundation — nothing else works if this is down | ✅ |
| 2 | Bridge listens on all interfaces | `wf_cart_server.py` binds `0.0.0.0:8765` (not `127.0.0.1`) | Reachable from any network stack the OS surfaces | ✅ |
| 3 | LAN name resolves via mDNS | `hostname` ends in `.local`; Bonjour advertises | Fastest path on home Wi-Fi (~10 ms) | ✅ |
| 4 | Tailscale daemon running | `tailscale status --json` returns `BackendState:"Running"` | Provides stable identity that survives Wi-Fi roaming | ✅ (Mac side) |
| 5 | Cloudflare tunnel connected | `cloudflared` process alive; `~/.willishome/tunnel_url` populated with `https://*.trycloudflare.com` | Cellular-safe public entry point | ✅ |
| 6 | `/whoami` returns all URLs | Response includes `.local`, tailnet, `tunnel_url` field | Feeds iOS discovery re-race | ✅ |
| 7 | `/pair-auto` grants LAN/tailnet | Returns 200 + token when source IP matches trusted ranges; 403 elsewhere | Zero-touch pairing without pre-shared secret | ✅ |
| 8 | Bridge exposes `/ws` | FastAPI WebSocket handler; auth via first-frame `{op:"auth",token:…}` | Real-time bidirectional channel (replaces 5 min polling) | ✅ |
| 9 | Bridge exposes `/hub/live` | SSE stream fanned out from WebSocket bus | Browser Hub tabs auto-refresh on iOS push | ✅ |
| 10 | iOS discovery races seeds | `Promise.all` timeout-guarded probes | First responder wins; other candidates dropped | ✅ (code) |
| 11 | iOS caches tunnel URL | `localStorage['home.mac.tunnelUrl.v1']` set on every `/whoami` fetch | Next cellular start doesn't need LAN first | ✅ (code) |
| 12 | Sensitive files outside `~/Downloads` | `wf_tunnel.sh` lives in `~/.willishome/` (TCC-safe for launchd) | Avoid "Operation not permitted" from Downloads restriction | ✅ |

## 4. Decision flowchart (iPhone)

```
                    ┌──────────────────────┐
                    │ App boot / foreground│
                    └──────────┬───────────┘
                               │
                               ▼
              ┌──────────────────────────────────┐
              │ HomeMac has cached URL + token?  │
              └────────┬──────────────┬──────────┘
                     yes│              │no
                        ▼              ▼
              ┌───────────────┐   ┌─────────────────────┐
              │ /health OK?   │   │ Enter discovery     │
              └──┬────────┬───┘   └──────────┬──────────┘
              yes│      no│                  │
                 ▼        │                  ▼
             ┌────────┐   │      ┌───────────────────────┐
             │  DONE  │   │      │ raceProbe([cached-CF, │
             │(use it)│   │      │   Tailscale IP,       │
             └────────┘   │      │   Tailscale hostname, │
                          │      │   Headscale hostname, │
                          │      │   .local, bare])      │
                          │      └───────────┬───────────┘
                          │                  │
                          └──────►◄──────────┘
                                  │
                                  ▼
              ┌────────────────────────────────────┐
              │ First HTTP 200 on /health? Winner  │
              └────────┬──────────────────┬────────┘
                     yes│                 │no
                        ▼                 ▼
              ┌──────────────────┐   ┌─────────────────┐
              │ GET /whoami      │   │ Retry in 20 s   │
              │ → save tunnel_url│   │ (backoff-capped)│
              │ → re-race URLs   │   └─────────────────┘
              │   (public → TS   │
              │    → LAN → IP)   │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────────────────────┐
              │ POST /pair-auto → token          │
              │   IF src IP is LAN / tailnet     │
              │   ELSE 403 (never auto-pair from │
              │   public internet)               │
              └────────┬─────────────────────────┘
                       │
                       ▼
              ┌──────────────────────────────────┐
              │ HomeMac.setSettings({url,token}) │
              │ WebSocket / iOS push / budget    │
              │ / agents all reconnect via event │
              └──────────────────────────────────┘
```

Steady state: the WebSocket stays open; `home-ws.js` heart-beats every
20 s and reconnects with capped exponential backoff (1 s → 60 s) on
disconnect. If the Cloudflare tunnel rotates its URL, the next
`/whoami` fetch updates `home.mac.tunnelUrl.v1` transparently — the
user never sees it.

## 5. Dataset + results

### 5.1 Coverage (URLs the Mac publishes for itself)

Live capture from `curl -s http://localhost:8765/whoami | jq` at
2026-07-06 18:30 UTC:

| URL | Reachable from | Latency (loopback → dst) |
|---|---|---|
| `http://Harrisons-MacBook-Air.local:8765` | Same-Wi-Fi (mDNS) | ~10 ms |
| `http://192.168.1.22:8765` | Same-Wi-Fi (raw IP) | ~1 ms |
| `http://169.254.135.105:8765` | Link-local (backup) | ~1 ms |
| `http://harrisons-macbook-air.tailb112ef.ts.net:8765` | Any device on the Tailscale tailnet | ~30 ms via tailnet |
| `http://100.121.221.38:8765` | Tailscale CGNAT (stable) | ~30 ms |
| `http://[fd7a:115c:a1e0::c932:dd28]:8765` | Tailscale IPv6 | ~30 ms |
| **`https://sort-females-note-arguments.trycloudflare.com`** | **Any public internet** | **~440 ms verified** |

Seven URLs, three of which do not require a VPN on the client.

### 5.2 Public reach smoke test

```
curl -s -o - -w "HTTP %{http_code}  %{time_total}s"
  https://sort-females-note-arguments.trycloudflare.com/health
→ {"ok":true,"version":"0.2.0","active_runs":0}
  HTTP 200  0.438525s
```

### 5.3 Agents reachable via public URL

```
curl -s -H "X-Willis-Token: …" \
  https://sort-females-note-arguments.trycloudflare.com/agents/list \
  → 6 agent templates
```

**Six agent templates confirmed reachable from a public URL** with the
existing auth token. This is the load-bearing result: agents (the
central use case per user's stated intent) are usable from cellular
without any VPN on the phone.

### 5.4 WebSocket end-to-end

Smoke test from a local Python client:

```
auth → {"op":"ack","for":"auth","server_ts":…}
sub  → {"op":"ack","for":"subscribe","tiles":["*"]}
push → {"op":"ack","for":"push","tile":"household","received_at":…}
ping → {"op":"pong","ts":999}
```

Full round-trip authentication → subscribe → push → pong in <100 ms
loopback. Adds SSE fan-out to any open Hub browser tab.

### 5.5 Failure modes and their handling

| Failure | Effect | Recovery |
|---|---|---|
| Mac Wi-Fi roams (192.168.182.x → 192.168.1.x) | LAN IP dies; `.local` may need to re-advertise (~1 s); tailnet URLs unchanged; Cloudflare tunnel unchanged | iOS re-probes and picks the survivor within one race window (~2.5 s) |
| Cloudflare rotates tunnel URL on daemon restart | Cached iOS URL 404s | Next `/whoami` returns new URL; iOS overwrites cache; ≤1 discovery cycle latency |
| launchd kills `cloudflared` | Public URL gone until restart | KeepAlive respawns process ~10 s later; new URL captured to file; `/whoami` reflects |
| iPhone on cellular AND Mac tunnel rotated AND phone never saw new URL | Cannot reach Mac at all | User's only recourse is home Wi-Fi to refresh cache. Named tunnel would eliminate this. |
| Mac reboots overnight | Bridge + tunnel restart via launchd; new tunnel URL possible | Phone auto-recovers on next foreground event or next 20 s tick |

## 6. What this unlocks

_Neutral presentation per Willis-Holdings operating norm — no
"deploy" / "validated" verdict. The data shows the system works;
next-questions open._

- **Is the ephemeral tunnel URL good enough long-term, or does the
  rotation blindspot force a Named Tunnel?** Empirical rotation
  frequency is unknown. If it turns out URLs rotate every daemon
  restart AND the Mac restarts often, an offline iPhone could be
  stranded until next Wi-Fi refresh. A **Named Tunnel** (permanent
  URL under user-owned DNS) would close this. Requires a one-time
  Cloudflare account auth on the Mac.
- **What is the bandwidth/QPS envelope of the Cloudflare free tier
  for this traffic pattern?** Household use is likely well under any
  ceiling; unmeasured.
- **Do agents that take >30 s to complete keep the tunnel connection
  alive?** Should test long-running research agents end-to-end via the
  public URL to confirm Cloudflare's request-timeout doesn't sever.
- **What is the right monitoring for `~/.willishome/tunnel_url`?** A
  stale file with a URL that no longer resolves is silent — a small
  cron / launchd probe (`curl the cached URL every N min, log the
  freshness`) would surface tunnel failures before the user notices.
- **Headscale is running but unused.** If the user later wants to
  fully own the mesh (no Tailscale-Inc / no Cloudflare), the Mac's
  Tailscale can be pointed at localhost:8080 with one command and the
  same discovery mechanism absorbs it (already in the SEEDS list). No
  new engineering needed — just user action.
- **How does this compose with the Willis-Home phone hub at :8788
  (postlink.py) and answers-server at :8787?** The seamless-connection
  layer we built is decoupled from those; both would benefit from the
  same auto-discovery pattern.
- **What is the security posture of `/pair-auto` on a hostile LAN
  (coffee shop with a malicious co-guest)?** The current model trusts
  RFC1918. If the user pairs on a coffee-shop LAN, any device on that
  LAN could ask for the token. Consider tightening: only allow
  `/pair-auto` from Tailscale CGNAT (100.64.0.0/10) + explicit
  localhost. Would move "physical proximity = auth" to "tailnet
  membership = auth", which is stronger.

## Appendix — Files touched in this build

```
scripts/wf-cart/
├── wf_cart_server.py     (+ /whoami, /pair-auto, /ws, /hub/live, /hub/phone-status, tunnel_url in /whoami)
├── wf_ws.py              (new — WebSocket handler + SSE bus)
├── wf_iosdata.py         (existing — writes iOS push snapshots)
├── com.willis.home.tunnel.plist  (new — launchd for cloudflared wrapper)
└── (existing routes unchanged: /shop, /cart/*, /agents/*, /assistant/*, /plaid/*, /csv/*, /hub, /iosdata)

www/
├── home-mac-discovery.js  (new — race SEEDS, /whoami re-expansion, /pair-auto, cache tunnel URL)
├── home-ws.js             (new — persistent WebSocket, storage-event triggered pushes)
├── home-ios-push.js       (existing — 5-min HTTP polling; belt + suspenders)
└── index.html             (+ new script tags in load order)

~/.willishome/
├── wf_tunnel.sh           (new — cloudflared wrapper, writes tunnel_url)
├── tunnel_url             (live — current https://*.trycloudflare.com)
└── tunnel.log             (live — cloudflared stderr)

~/Library/LaunchAgents/
├── com.willis.home.wf-cart-server.plist  (existing)
├── com.willis.home.tunnel.plist          (new)
└── com.willis.home.headscale.plist       (existing — idle)
```
