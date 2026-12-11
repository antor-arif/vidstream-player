---
name: instructly-vidstream-player
description: The Instructly video player SDK (vidstream-player v2.0.0) - a framework-agnostic TypeScript player with lazy-loaded hls.js / dash.js / P2P engines, CSS-variable theming, a React wrapper, a <video-player> web component, an event bus and analytics/LMS-progress plugins. In the Instructly system its only runtime consumer is the sibling vidstream-embed Cloudflare Worker (iframe player for live classes via Instructly-Media-Engine/Bunny and recorded classes as encrypted HLS from R2), which links it via file:../vidstream-player. Covers the public API, source layout, build outputs and exports map, test/build/release commands (npm publishing is human-only), the exact APIs embed depends on, bundle/lazy-load/memory-leak rules for 10M+ viewers, and known README-vs-code drift. Use when changing anything in vidstream-player/src, its build, or when a change could affect vidstream-embed playback. LiveKit meetings are unrelated.
---

# Instructly vidstream-player

Framework-agnostic video player SDK (`vidstream-player`, v2.0.0, MIT). Vanilla
TypeScript core (`VideoPlayer`) plus a React wrapper and a `<video-player>` custom
element. Streaming engines are **optional peer deps loaded with dynamic
`import()`**; a plain MP4 page pays only the ~38 kB gzip core.

**Where it sits.** Not part of the five main Instructly repos; it is a sibling
folder in the super repo and is **not** used by Instructly-Frontend or LiveKit
meetings. Its one production consumer is `vidstream-embed` (Cloudflare Worker that
serves the iframe player):

```
Instructly app ──iframe──► vidstream-embed (web/main.ts)
                              └─ createVideoPlayer() from vidstream-player
   live classes:     signed edge URL (Instructly-Media-Engine / Bunny), refreshed in place
   recorded classes: encrypted HLS segments from R2, keys from embed's /api/vod/key
```

**Ignore `../../Instructly-Video-Player`** (outside the system folder). It is a
stale older copy of this repo; never read, edit or compare against it.

## The embed coupling (read before changing the public surface)

`vidstream-embed/package.json` has `"vidstream-player": "file:../vidstream-player"`
(also `hls.js ~1.6.15`, `@swarmcloud/hls ^2.18.0` as its **own** deps). It is a
**local file link, not a registry version**: embed builds whatever `dist/` this
repo currently has, so there is no semver safety net. Embed's Docker build ships
only `package.json` + `dist`. Consequences:

- **Build here first** (`npm run build`) or embed has nothing to import. `dist/` is
  gitignored.
- A breaking change here breaks embed on its next build, silently. Treat the table
  below as a frozen contract; changing it needs a matching embed ticket.
- Pin when versioning matters: the sibling `vidstream-release` skill documents
  GitHub-tag distribution (`github:antor-arif/vidstream-player#vX.Y.Z`). Embed does
  not use it today; move it there before a release that embed must not auto-pick up.

**APIs embed relies on** (verified in `vidstream-embed/web/main.ts`, `vite.config.ts`):

| Area | Used |
|---|---|
| Imports | `createVideoPlayer` from `vidstream-player`; CSS via `vidstream-player/styles` (`dist/player.css`) |
| Config | `mode` (`live`/`vod`), `autoplay`, `muted`, `source {src,type:'hls',title}`, `hlsConfig {maxBufferLength,maxMaxBufferLength,backBufferLength}`, `lmsProgress {enabled,videoId,saveInterval,initialProgress}`, `live {latencyMode:'standard', wakeLock}`, `security.refreshPlaybackUrl`, `p2p {enabled,provider:'swarmcloud',token,trackerZone}`, `antiPiracyText {...}`, `keyboardShortcuts`, `theme {accentColor,progressColor,hoverColor,logoUrl,logoPosition,fontFamily}`, `onHlsCreated(hls, Hls)` |
| Methods | `on`, `play`, `pause`, `setMuted`, `getCurrentTime`, `getLiveStats().watchedSeconds`, `destroy` |
| Events | `timeupdate`, `seek`, `liveStateChange`, `streamEnded`, `ended`, `error` (`{code,fatal,message}`), `p2pUnavailable` (`{reason}`), `autoplayBlocked` (`{mutedFallback}`) |
| Behaviour | `refreshPlaybackUrl` swaps the signed URL in place (no rebuffer); the embed's token URL shape must keep matching `DEFAULT_TOKEN_PREFIX` in `streaming/tokenRefresh.ts`; `onHlsCreated` fires before `loadSource` so embed can install its key loader |

**Embed build tricks that depend on our internals** (do not break):
- It **aliases `dashjs` and `p2p-media-loader-hlsjs` to stubs**, relying on the
  player importing them lazily and degrading gracefully (DASH -> "not supported",
  missing P2P module -> `p2pUnavailable`). Keep those imports lazy and
  failure-tolerant, with the same specifiers.
- It `dedupe`s `hls.js` and `@swarmcloud/hls`: our dist must keep them
  **external** (never bundle them into `dist`).
- Embed scrubs error messages itself (`<url>`, tokens). Still never put URLs,
  tokens or keys into `error` event messages here.

## Public API

Entry `src/index.ts` (`dist/player.esm.mjs` / UMD global `VidstreamPlayer`):

- **Core**: `VideoPlayer`, `createVideoPlayer(container|selector, config)`. Methods:
  `loadSource, play, pause, togglePlay, seek, setVolume, setMuted, setPlaybackRate,
  enter/exitFullscreen, enter/exitPip, setQuality, setSubtitle, next/prev/goTo,
  seekToLive/goToLive, markStreamEnded, getLiveState, getLiveStats, getLiveLatency,
  toggleStats, getHls, getDash, updateConfig, setChapters, on/off/once, destroy`.
- **Config** (`PlayerConfig`, `src/types/index.ts`, ~995 lines): `source`, `mode`,
  `theme`, `controls`, `watermark`, `antiPiracyText`, `quality`, `analytics`,
  `lmsProgress`, `security`/`sdkAuth`, `gestures`, `errorRecovery`, `pip`,
  `miniPlayer`, `playlist`, `plugins`, `live`, `lowLatency`, `p2p`, `hlsConfig`,
  `onHlsCreated`, `debug`.
- **Errors**: `VidstreamErrorCode` = `NETWORK_ERROR | DECODE_ERROR | SRC_NOT_SUPPORTED |
  STREAM_ENDED (never emitted, kept for typing) | AUTH_ERROR`. Embed forwards `code`.
- **Events**: instance bus (`player.on('timeupdate' ...)`, camelCase) and, on the web
  component, DOM `player-*` events (`PlayerEvents`: `player-play`, `player-error`,
  `player-live-state-change`, `player-token-refreshed`, ...). Two namespaces; do not
  mix them up.
- **Plugin interface**: `VidstreamAnalyticsPlugin { name; apiKey?; init(player);
  destroy?() }` via `plugins.analytics`. Also `AnalyticsManager` with
  `Console/Http` adapters, `LMSProgressManager` + storage helpers.
- **Live/signed-URL helpers**: `TokenRefresher`, `splitTokenUrl`, `redactUrl`,
  `tokenlessChannelId`, `LiveSessionStats`, `StatsOverlay`.
- **React** (`vidstream-player/react`, `"use client"` prepended): `VideoPlayer`
  (default + named, forwards a ref), `usePlayerState`, `usePlayerControls`.
- **Web component** (`vidstream-player/webcomponent`): `VideoPlayerElement`,
  `registerVideoPlayerElement(tagName='video-player')`; programmatic config supported;
  teardown is deferred one microtask so framework re-parenting does not destroy it.

## Source layout

```
src/index.ts            public exports (add every new public symbol here + react/index.ts types)
src/components/         VideoPlayer.ts (3k lines, god object), PlayerControls.ts, PlayerTheme.ts
                        (CSS-in-TS; getBaseStyles() becomes dist/player.css), Playlist, MiniPlayer,
                        ThumbnailPreview, WatermarkOverlay, StatsOverlay, Icons
src/streaming/          hlsConfig.ts, liveLifecycle.ts, tokenRefresh.ts, p2p.ts (lazy P2P loaders)
src/services/           eventBus, analyticsAdapter, lmsProgressService, errorRecovery,
                        liveSessionStats, mediaSession
src/react/              VideoPlayer.tsx, index.ts
src/webcomponent.ts     custom element
src/types/index.ts      all public types
src/utils/              security.ts (isDomainAllowed), vtt.ts
src/version.ts          VERSION from __VIDSTREAM_VERSION__ (injected from package.json)
tests/                  vitest + jsdom: videoPlayer, controls, react, webcomponent, services,
                        live{Lifecycle,Polish,Session,Streaming}, lowLatencyP2P
scripts/build.js        the real library build
.claude/skills/         sibling skills: vidstream-player (architecture, known bugs),
                        vidstream-release (GitHub-tag release), vidstream-docs
```

Deep architecture notes, change recipes and the bug audit live in the sibling
`vidstream-player` skill; this skill is the Instructly-system view.

## Build outputs and exports map

`npm run build` = `node scripts/build.js` (Vite lib mode, 6 steps): clean `dist/`;
ESM `.mjs` for three entries; thin `.js` re-export shims; CJS for webcomponent and
react; UMD for the core; extract `dist/player.css` by **regex on
`getBaseStyles()` in `PlayerTheme.ts`**; `tsc` declarations into `dist/types`.

| Export | Files |
|---|---|
| `.` | `player.esm.mjs`, `player.umd.js`, types `dist/types/index.d.ts` |
| `./webcomponent` | `player.webcomponent.{mjs,cjs}` |
| `./react` | `react-wrapper.{mjs,cjs}` (`"use client"`) |
| `./styles` | `player.css` |

Externals (never bundled): `react`, `react-dom`, `hls.js`, `dashjs`,
`p2p-media-loader-hlsjs/-core`, `@swarmcloud/hls`. All are optional peers.
`files: ["dist","README.md"]`. `prepare` runs the build, so any `npm install` of the
git repo builds it.

## Commands

```bash
npm run dev          # vite demo page (index.html), port 3000
npm test             # vitest run (jsdom, tests/**/*.test.{ts,tsx})
npm run test:watch
npm run typecheck    # tsc --noEmit (strict, noUnused*)
npm run lint         # eslint src --ext .ts,.tsx
npm run build        # scripts/build.js -> dist/
```

Before handing off: `typecheck`, `lint`, `test`, `build`, then rebuild/typecheck/test
**vidstream-embed** (`npm test` there runs node + worker tests against our `dist`).
`vite.config.ts` is dev-server only; its `lib` block is not the shipped build.

**Publishing is human-only.** Agents never run `npm publish`, `npm run publish:npm`,
`git tag`, `git push` or `gh release create`, and never `tools/sync.ps1`. The
repo's current release path is a GitHub tag (see `vidstream-release`); the
owner decides whether npm is used. Version lives in `package.json` (and the
`'2.0.0'` fallback in `src/version.ts`); bump both.

## Invariants

1. **Backward compatibility for embed.** No removal or rename of anything in the
   embed table; add options as optional with unchanged defaults. Event names and
   payload keys are API.
2. **Lazy engines.** `hls.js`, `dashjs`, `p2p-media-loader-hlsjs`,
   `@swarmcloud/hls` only via dynamic `import()` on first use (cached promise). No
   static top-level import of an engine or of React in the core entry. Core stays
   ~38 kB gzip; check size when adding code. No new runtime dependencies.
3. **No leaks (10M+ viewers, long live sessions, low-end mobile).** Everything
   `destroy()` must undo: listeners (own and on `document`/`window`),
   timers/intervals, observers, `hls`/`dash`/P2P instances, wake lock, MediaSession,
   object URLs, event bus (`EventBus.destroy`). Every `addEventListener`,
   `setInterval`, `new Observer` needs a matching teardown. Prefer one timer to many;
   no per-frame/per-`timeupdate` allocations or DOM writes; avoid layout thrash.
4. **Mobile first.** Touch gestures, native HLS fallback (iOS Safari), autoplay
   blocked -> muted fallback, fullscreen/PiP quirks. Cap buffers via `hlsConfig`,
   do not raise defaults.
5. **Accessibility.** Controls are real buttons with `aria-label`, keyboard
   shortcuts work and respect focus, captions via `setSubtitle`, visible focus,
   `prefers-reduced-motion` respected. Do not regress these when restyling.
6. **No secrets or URLs in logs.** Signed URLs carry tokens in the path. Log only
   through `redactUrl`, gate logs behind `config.debug`, never include keys,
   tokens, `sdkAuth` values or full URLs in `error` payloads or analytics events.
   (48 `console.*` calls exist in `src`; audit new ones.)
7. **Client checks are a deterrent only** (`security.ts`, watermark). Real
   protection (tickets, key release, session binding) is server-side in embed.
8. **Live and VOD are different paths.** Live: `liveLifecycle`, edge sync, wake
   lock, `getLiveStats`. VOD: `lmsProgress` resume/heartbeat. Test both when
   touching `VideoPlayer.ts` core loading.

## Known drift and gotchas

- **Distribution.** The task framing and `package.json` (`publish:npm`) say npm; the
  `vidstream-release` skill says npm 2.0.0 is frozen and releases are GitHub tags
  (`v2.1.0`...). Embed uses neither (a `file:` link). Confirm with the owner.
- README "Bundle impact" (~38 kB core, hls.js ~195 kB gzip) is not re-measured by
  any script. embed's own build notes hls.js at ~510 kB minified.
- README/package keywords advertise Vue and Angular. There are no Vue/Angular
  packages, only the web component. Treat those as usage docs.
- `.npmignore` is mostly dead (`files` whitelist wins) and has comments about a
  `README.npm.md` that is not in this repo. `prepack`/`postpack` scripts are empty.
- `dist/player.css` is extracted by a **regex on a template literal**. Changing the
  shape of `getBaseStyles()` (e.g. interpolating `${}` values, adding code before
  the return) fails or corrupts the build.
- `vite.config.ts` lib filenames (`vidstream-player.esm.js`) differ from the real
  outputs (`player.esm.mjs`).
- `./styles` types are `declare const styles: any`; the import is side-effect CSS.
- `STREAM_ENDED` error code is typed but never emitted; use `streamEnded` /
  `liveStateChange`.
- `getHls()`/`getDash()` and `onHlsCreated` expose raw engine objects typed `any`;
  embed uses `onHlsCreated` for a custom key loader, so hls.js major version bumps
  need an embed check (`hls.js ~1.6.15` there, peer `>=1.6.0` here).
- Instance events are camelCase on the bus; web-component events are `player-*`.
- The sibling `vidstream-player` skill carries a dated bug audit; check it first for
  player misbehaviour.
- The super repo currently shows `vidstream-player/` untracked: it is not yet a
  registered submodule, so sync tooling does not cover it. Commit it by hand
  (human only).
