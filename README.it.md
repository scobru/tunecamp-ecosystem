# Ecosistema TuneCamp

> 🌐 **Lingua**: [English](README.md) | **Italiano** — [Documentazione completa (IT)](https://scobru.github.io/tunecamp/it/)

Panoramica della rete di progetti TuneCamp: **cosa esiste, cosa fa, come comunicano i componenti e cosa stiamo valutando di costruire.**

Questo repository non contiene codice né copie locali della documentazione — solo questi file di panoramica. Risponde alla domanda "cosa esiste" senza dover clonare nove repository. Per tutto ciò che dipende dalla versione o cambia nel tempo (liste di endpoint, comportamento attuale, modelli di minaccia), consulta la documentazione del repository sorgente; il set canonico risiede in [`scobru/tunecamp` → `docs/`](https://github.com/scobru/tunecamp/tree/dev/docs), in inglese con mirror italiano in [`docs/it/`](https://github.com/scobru/tunecamp/tree/dev/docs/it) (pubblicato su [scobru.github.io/tunecamp/it/](https://scobru.github.io/tunecamp/it/)).

**Per gli agenti:** leggi questo file dall'inizio alla fine prima di proporre modifiche o nuove idee per qualsiasi progetto collegato a TuneCamp. Registra decisioni già prese che sarebbe facile contraddire per errore. Se trovi qualcosa di non aggiornato, correggilo nella stessa modifica.

## Cosa esiste

| Componente | Repo | Ruolo | Stack | Stato |
| --- | --- | --- | --- | --- |
| **TuneCamp** | [scobru/tunecamp](https://github.com/scobru/tunecamp) | Core: server musicale federato self-hosted. Streaming, API Subsonic, federazione ActivityPub, pagamenti (Stripe + on-chain), libreria gratuita di sample/sample-pack, server MCP, Collab (costruzione collaborativa di brani multi-artista), modalità Single Artist portfolio (accanto a Record Label e Community). Istanza di esempio: [sudorecords.scobrudot.dev](https://sudorecords.scobrudot.dev) | Node/Express, SQLite (better-sqlite3), frontend React/Vite | **Core stabile**, diverse aree Beta/Nuove — vedi [`docs/it/STATUS.md`](https://github.com/scobru/tunecamp/blob/dev/docs/it/STATUS.md) |
| **Sidecamp** | [scobru/sidecamp](https://github.com/scobru/sidecamp) | App desktop complementare: acquisizione contenuti P2P (Soulseek/torrent) e file-sharing, tenuta fuori dal server per mantenere il core pulito e conforme. Monorepo npm-workspaces che ospita Sidecamp + Sidecamp CLI. | Electron, Capacitor (Mobile), npm workspaces | **`0.27.2`** |
| **Sidecamp CLI** | `scobru/sidecamp` → `apps/sidecamp-cli` (stesso monorepo, non un repo separato) | Client da terminale headless per le stesse funzionalità di Sidecamp senza Electron: ricerca/download multi-sorgente (YouTube, SoundCloud, Bandcamp, archive.org, torrent, Soulseek, libreria dell'istanza), upload tracce e demone P2P (`sidecamp share`, connesso via WebSocket `/ws/peer`) — per server, macchine headless o scripting. Auth via `sidecamp login` (salva un JWT). | Node.js (`commander`, `axios`, `webtorrent`, `andrade-soulseek-downloader`), pubblicato come binario globale `sidecamp` | **Nuovo** |
| **FID (Fediverse-ID)** | [scobru/fid](https://github.com/scobru/fid) | Protocollo di identità self-sovereign & SSO (Ed25519 dalla `5.0.0`). **Non più usato da TuneCamp**: il core `7.0.0` e il sito web hanno rimosso login FID, SSO, passaporti e sync libreria firmato FID (vedi **Fatti da sapere**). | TypeScript (ESM) | **Rimosso da TuneCamp** |
| **TuneCamp Website** | [scobru/tunecamp-website](https://github.com/scobru/tunecamp-website) | Landing page, guide (EN/IT), directory della community e Community Player (`player.html`). La libreria del player vive nel browser e può sincronizzarsi tra dispositivi accedendo a una singola istanza TuneCamp (`/api/library`). | HTML statico + Tailwind CSS (CDN) | **Live** |
| **TuneCamp Iris** | [scobru/tunecamp-iris](https://github.com/scobru/tunecamp-iris) | Trasferimento ottico air-gapped tramite fountain code e WASM — sposta stem e chiavi con la luce, senza rete. Deploy su [tunecamp-iris.vercel.app](https://tunecamp-iris.vercel.app). Standalone — non più incorporabile in un'istanza TuneCamp. | Vanilla TS, WebAssembly (zxing), Canvas API | **Standalone** |
| **Wormhole** | [scobru/wormhole](https://github.com/scobru/wormhole) | Trasferimento remoto privato e sicuro (IPFS/WebRTC). Deploy su [wormhole.scobrudot.dev](https://wormhole.scobrudot.dev). Standalone — non più incorporabile in un'istanza TuneCamp. | — | **Standalone** |
| **Design System** | `scobru/tunecamp-design-system` | Deprecato. I design token sono ora inclusi direttamente negli stili delle app. | — | **Deprecato** |

## Architettura a colpo d'occhio

```
                                ┌──────────────────────┐
                                │      TuneCamp        │  Federazione (ActivityPub)
                                │  server core + DB    │◄──── altre istanze TuneCamp
                                │  (Node/Express,      │      (scoperta HTTP gossip)
                                │   SQLite, React)     │
                                └──────────┬───────────┘
                                │ API Subsonic / REST
                                │ /ws/peer
                     ┌──────────▼───────────┐
                     │ Sidecamp (Electron)  │──── P2P (Soulseek/torrent)
                     │ app desktop          │
                     │ └── sidecamp-cli     │
                     └──────────────────────┘
                     sidecamp-cli: stesso monorepo, headless (senza Electron),
                     stessa REST + /ws/peer verso core, demone P2P proprio

  TuneCamp Website ──── statico; interroga /api/community/sites
                        sync libreria player: POST /api/library/login sull'istanza
                        dell'ascoltatore → token scoped libreria → /api/library/me
```

## Fatti da sapere prima di proporre idee di rete

Queste sono decisioni assodate. Contraddirne una per sbaglio è il motivo più comune per cui un'idea apparentemente buona risulta irrealizzabile. L'elenco completo è in [`docs/it/ARCHITECTURE-DECISIONS.md`](https://github.com/scobru/tunecamp/blob/dev/docs/it/ARCHITECTURE-DECISIONS.md).

- **Autonomia delle istanze, nessuna identità cross-istanza.** L'autenticazione è username + password + JWT, per singola istanza, e nient'altro. FID (SSO cross-istanza, passaporti, portale identità) è stato rimosso il 2026-12-09 (core `7.0.0`): aggiungeva un secondo sistema di identità, un portale e vicoli ciechi di recupero (gli account solo-FID non avevano password) per una funzione usata pochissimo. Il player del sito sincronizza la libreria accedendo a **una** istanza con un token limitato a `/api/library/*`.
- **Zen è stato rimosso ovunque.** Nessun relay Zen, grafo o chiave SEA nel core o nel sito web. Le colonne DB legacy `zen_*` / `fid_*` restano solo per consentire l'apertura dei vecchi database.
- **La federazione trasporta interazioni, non login.** Follow e condivisioni si federano in stile Mastodon/Funkwhale; acquisti e collezioni restano locali all'istanza dell'artista.
- **Solo SQLite, singolo writer.** Niente Postgres o Redis nel livello dati del core, a meno che l'idea non riguardi esplicitamente il problema di scaling multi-macchina.
- **Le app Lab sono state rimosse completamente dal core** il 2026-08-28: il meccanismo di embedding in iFrame sandboxed (`lab_apps`, `/api/lab-apps`, `/lab`, pannello admin, bridge PostMessage) non esiste più. Audiofabric e 4-Track Recorder sono stati rimossi dall'ecosistema. Iris e Wormhole restano web app standalone reali.
- **La chat non è un problema di TuneCamp.** La peer chat — lobby, stanze, DM E2EE e federazione relativa — è stata rimossa dal core il 2026-08-24. La messaggistica appartiene a [linda-pear](https://github.com/scobru/linda-pear), un messenger P2P serverless su stack Holepunch. TuneCamp resta focalizzato su musica, federazione e pubblicazione.

## Innovazioni chiave

Ciò che è realmente originale nel progetto:

1. **Acquisizione P2P separata dal server.** Separazione netta tra il core di streaming self-hosted e l'acquisizione P2P (Soulseek, WebTorrent), che vive in Sidecamp.
2. **Scoperta decentralizzata delle tracce.** `tunecamp-website` aggrega e riproduce cataloghi federati tra istanze via HTTP gossip, senza un indicizzatore centrale.
3. **Rete musicale federata ActivityPub.** Federazione completa di follow e condivisioni di tracce, così i nodi musicali sovrani interagiscono con il Fediverso.
4. **Server MCP di prima classe.** Un server MCP integrato nel core, autenticato con token API per utente (`tc_…`) o JWT di sessione.

## Idee e thread aperti

Registro vivo — questa metà del repository riguarda il futuro anziché il presente.

### Idee

- **Contributo metadati in uscita verso MusicBrainz.** La pipeline metadati (`/api/metadata/search`) oggi importa soltanto — MusicBrainz, Discogs, iTunes, TheAudioDB. Invertirla: un disco autoprodotto pubblicato su un'istanza TuneCamp viene inviato a MusicBrainz come nuova voce, salvando l'MBID restituito sulla release locale.

### Thread aperti

- **Alcune route e servizi bypassano il layer dei manager.** `core/managers/` esiste, ma `modules/auth/auth.service.ts` e `routes/auth/library.ts` chiamano `db.prepare` direttamente per colonne come `subsonic_token` e la tabella `library_sync`.

## Manutenzione di questo repository

Quando appare un nuovo componente TuneCamp (app complementare o servizio distribuibile):

1. Aggiungi una riga in **Cosa esiste**.
2. Aggiorna il diagramma di architettura se è cambiata la comunicazione tra componenti.
3. Registra l'URL di deploy e il repository reale.

Due regole fisse:

- **Non copiare (vendoring) la documentazione qui.** Collega invece il repository sorgente (`scobru/tunecamp/docs/` e `docs/it/`), così i link non diventano mai obsoleti.
- **Registra le decisioni, non solo l'inventario.** La tabella dei componenti dice cosa esiste; **Fatti da sapere** dice cosa è stato deciso e perché.
