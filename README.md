# TuneCamp Ecosystem

> 🌐 **Language**: **English** | [Italiano](README.it.md) — [Docs (EN)](https://scobru.github.io/tunecamp/) · [Documentazione (IT)](https://scobru.github.io/tunecamp/it/)

Overview of the TuneCamp network of projects: **what exists, what it does, how the pieces talk, and what we're thinking of building next.**

This repo holds no code and no vendored documentation — only this file (and its Italian translation [`README.it.md`](README.it.md)). It answers "what is there" without cloning nine repos first. For anything version- or time-sensitive (endpoint lists, current behaviour, threat models), go to the source repo's own docs; the canonical set lives in [`scobru/tunecamp` → `docs/`](https://github.com/scobru/tunecamp/tree/dev/docs), in English with an Italian mirror under [`docs/it/`](https://github.com/scobru/tunecamp/tree/dev/docs/it).

**For agents:** read this file top to bottom before proposing changes or new ideas for any TuneCamp-adjacent project. It records decisions that are easy to contradict by accident. Find something stale here — fix it in the same change.

## What exists

| Component | Repo | Role | Stack | Status |
| --- | --- | --- | --- | --- |
| **TuneCamp** | [scobru/tunecamp](https://github.com/scobru/tunecamp) | Core: self-hosted federated music server. Streaming, Subsonic API, ActivityPub federation, payments (Stripe + on-chain), free sample/sample-pack library, MCP server, Collab (multi-artist collaborative track building), Single Artist portfolio mode (alongside Record Label and Community). Example instance: [sudorecords.scobrudot.dev](https://sudorecords.scobrudot.dev) | Node/Express, SQLite (better-sqlite3), React/Vite frontend | **Stable core** at `7.0.0`, several areas Beta/New — see [`docs/STATUS.md`](https://github.com/scobru/tunecamp/blob/dev/docs/STATUS.md) |
| **Sidecamp** | [scobru/sidecamp](https://github.com/scobru/sidecamp) | Desktop companion app: P2P content acquisition (Soulseek/torrents) and peer file-sharing, kept off the server so the core stays clean and compliant. npm-workspaces monorepo hosting Sidecamp + Sidecamp CLI. | Electron, Capacitor (Mobile), npm workspaces | **`0.27.2`** |
| **Sidecamp CLI** | `scobru/sidecamp` → `apps/sidecamp-cli` (same monorepo, not a separate repo) | Headless terminal client for the same Sidecamp functionality without Electron: multi-source search/download (YouTube, SoundCloud, Bandcamp, archive.org, torrent, Soulseek, instance library), track upload, and the P2P sharing daemon (`sidecamp share`, connects via WebSocket `/ws/peer`) — for servers, headless boxes, or scripting. Auth via `sidecamp login` (stores a JWT). | Node.js (`commander`, `axios`, `webtorrent`, `andrade-soulseek-downloader`), published as the global bin `sidecamp` | **New** |
| **FID (Fediverse-ID)** | [scobru/fid](https://github.com/scobru/fid) | Self-sovereign identity & SSO protocol (Ed25519 since `5.0.0`). **No longer used by TuneCamp**: core `7.0.0` and the website removed FID sign-in, SSO, passports and FID-signed library sync (see **Facts worth knowing**). | TypeScript (ESM) | **Dropped from TuneCamp** |
| **TuneCamp Website** | [scobru/tunecamp-website](https://github.com/scobru/tunecamp-website) | Landing page, Community Directory (`community.html`) and Community Player (`player.html`). The player's library lives in the browser and can sync across devices by signing in to one TuneCamp instance (`/api/library`). | Static HTML + Tailwind CSS (CDN) | **Live** |
| **TuneCamp Iris** | [scobru/tunecamp-iris](https://github.com/scobru/tunecamp-iris) | Air-gapped optical file transfer via fountain codes and WASM — move stems and keys with light, no network. Deployed at [tunecamp-iris.vercel.app](https://tunecamp-iris.vercel.app). Standalone — no longer embeddable in a TuneCamp instance. | Vanilla TS, WebAssembly (zxing), Canvas API | **Standalone** |
| **Wormhole** | [scobru/wormhole](https://github.com/scobru/wormhole) | Secure private remote file transfer (IPFS/WebRTC). Deployed at [wormhole.scobrudot.dev](https://wormhole.scobrudot.dev). Standalone — no longer embeddable in a TuneCamp instance. | — | **Standalone** |
| **Design System** | `scobru/tunecamp-design-system` | Deprecated. Design tokens are inlined directly in app styles now. | — | **Deprecated** |

## Architecture at a glance

```
                                ┌──────────────────────┐
                                │      TuneCamp        │  Federation (ActivityPub)
                                │  core server + DB    │◄──── other TuneCamp instances
                                │  (Node/Express,      │      (HTTP gossip discovery)
                                │   SQLite, React)     │
                                └──────────┬───────────┘
                                │ Subsonic API / REST
                                │ /ws/peer
                     ┌──────────▼───────────┐
                     │ Sidecamp (Electron)  │──── P2P (Soulseek/torrents)
                     │ desktop companion    │
                     │ └── sidecamp-cli     │
                     └──────────────────────┘
                     sidecamp-cli: same monorepo, headless (no Electron),
                     same REST + /ws/peer to core, own P2P daemon

  TuneCamp Website ──── static; queries /api/community/sites
                        player library sync: POST /api/library/login on the
                        listener's instance → library-scoped token → /api/library/me
```

## Facts worth knowing before suggesting network-wide ideas

These are settled decisions. Contradicting one by accident is the most common way a good-sounding idea turns out to be unbuildable. The full list is in core's own [`docs/ARCHITECTURE-DECISIONS.md`](https://github.com/scobru/tunecamp/blob/dev/docs/ARCHITECTURE-DECISIONS.md).

- **Instance autonomy, no cross-instance identity.** Auth is username + password + JWT, per instance, and nothing else. FID (cross-instance SSO, passports, identity portal) was removed on 2026-12-09 (core `7.0.0`): it added a second identity system, a portal, and recovery dead ends (FID-only accounts had no password) for a feature few used. The website player syncs its library by signing in to **one** instance with a token scoped to `/api/library/*`. Do not propose re-adding a global identity layer without revisiting why it was cut.
- **Zen is gone everywhere.** No Zen relay, graph or SEA keys in core or the website. Legacy `zen_*` / `fid_*` DB columns stay only so old databases open.
- **Federation carries interactions, not logins.** Follows and shares federate Mastodon/Funkwhale-style; purchases and collections stay local to the artist's instance.
- **SQLite only, single writer.** No Postgres or Redis in core's data layer, unless the idea is explicitly about the multi-machine scaling problem.
- **Lab apps were removed from core, in full**, on 2026-08-28: the sandboxed-iFrame embedding mechanism (`lab_apps` table, `/api/lab-apps`, `/lab` route, admin panel, PostMessage bridge) is gone — low adoption did not justify the maintenance surface for a single-maintainer project. Audiofabric and 4-Track Recorder (the two apps built specifically for that integration) were dropped from the ecosystem entirely, local clones and all. Iris and Wormhole remain real standalone web apps (see **What exists**) — they never depended on Lab, just no longer embeddable in a TuneCamp instance. Do not propose re-adding a Lab-style embedding surface, or re-adding Audiofabric/4-Track Recorder, without revisiting why they were cut.
- **Chat is not TuneCamp's problem.** Peer chat — lobby, rooms, E2EE DMs and its cross-instance federation — was removed from core on 2026-08-24, along with the `@tunecamp/chat` library and Sidecamp's copies of it. Messaging belongs to [linda-pear](https://github.com/scobru/linda-pear), a serverless P2P messenger on the Holepunch stack. TuneCamp stays music, federation and publishing. Do not propose features that assume an in-instance chat surface.

## Core innovations

What is genuinely novel here, as opposed to assembled from parts:

1. **P2P acquisition kept off the server.** Strict separation between the self-hosted streaming core and P2P acquisition (Soulseek, WebTorrent), which lives in Sidecamp.
2. **Decentralized track discovery.** `tunecamp-website` aggregates and plays federated catalogs across instances over HTTP gossip, with no central indexer.
3. **ActivityPub federated music network.** Full federation of follows and track shares, so sovereign music nodes interact with the wider Fediverse.
4. **First-class MCP server.** An MCP server built into core, authenticated with per-user API tokens (`tc_…`) or a session JWT.

## Ideas and open threads

A running log — this is the half of the repo that is about the future rather than the present. Each entry states the idea, why it is worth doing, and what it would touch. **Prune an entry once it is decided** (built, rejected, superseded) rather than leaving it to rot.

### Ideas

- **Outbound MusicBrainz metadata contribution.** The metadata pipeline (`/api/metadata/search`) only pulls in — MusicBrainz, Discogs, iTunes, TheAudioDB. Invert it: a self-released record published on a TuneCamp instance gets submitted back to MusicBrainz as a new entry, with the returned MBID stored on the local release. This closes a real gap, since indie and self-released catalogs are chronically underrepresented there and no competing platform contributes metadata outward instead of only consuming it. Would touch the `/api/metadata` module (a new submit path) and the release publish flow (trigger plus MBID storage). Needs research first: MusicBrainz's submission API may require a registered editor account per instance, and has rate limits and a moderation queue.

### Open threads

Known, verified, not yet resolved. Unlike ideas, these are things already true about the system.

- **Routes and services bypass the manager layer.** `core/managers/` exists, yet `modules/auth/auth.service.ts` and `routes/auth/library.ts` call `db.prepare` directly for columns like `subsonic_token` and the `library_sync` table. Not a correctness or security problem — those statements are parameterised with literal column names — but the layer only holds if it is used.

## Maintaining this repo

When a new TuneCamp component appears (companion app, deployable service):

1. Add a row to **What exists**.
2. Update the architecture diagram if component-to-component communication changed.
3. Record the deployed URL and the actual repo — and watch for upstream-vs-fork drift.

Two standing rules:

- **Do not vendor documentation here.** This repo used to carry a `docs/` snapshot of core's documentation. It drifted — copies fell behind their originals while still reading as authoritative — so it was removed. Link to the source repo instead; a link cannot go stale in the way a copy can.
- **Record decisions, not just inventory.** The Components table says what exists; **Facts worth knowing** says what was decided and why. The second is what stops a plausible idea from being built against a constraint nobody remembered.
