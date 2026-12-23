# 🏛️ CineDB — System Architecture & Technical Specifications

> **Author:** Makoju Suman Kumar  
> **Repository:** [CineDB.xyz](https://github.com/Msumankumar05/CineDB.xyz)  
> **Live Site:** [cinedb.xyz](https://www.cinedb.xyz)  
> **Last Updated:** December 22, 2026

---

## 📑 Table of Contents

1. [Architectural Overview](#1-architectural-overview)
2. [Component & Route Topology](#2-component--route-topology)
3. [State Management Layer](#3-state-management-layer)
4. [External API Integrations](#4-external-api-integrations)
5. [Streaming Failover Engine](#5-streaming-failover-engine)
6. [Original Audio & Subtitle Routing](#6-original-audio--subtitle-routing)
7. [Cloud Firestore Data Model & Security](#7-cloud-firestore-data-model--security)
8. [Programmatic SEO Lifecycle](#8-programmatic-seo-lifecycle)
9. [Performance & Asset Pipeline](#9-performance--asset-pipeline)
10. [Edge Configuration & Deployment](#10-edge-configuration--deployment)
11. [Operational Constraints](#11-operational-constraints)

---

## 1. Architectural Overview

CineDB is a **static React SPA with serverless edge routing**. There is no application server to operate: Vercel serves the build output, rewrites a single API path to TMDB, and Firebase provides identity and persistence directly to the browser. Post-build Node tooling turns the production bundle into a crawlable, prerendered catalogue before deployment.

```mermaid
flowchart TD
    subgraph Browser["Client Runtime"]
        UI[React 18 component tree]
        State[5 contexts + hooks]
        SEO[CineDBSEOManager + RouteSEOPolicy]
        Player[3-mirror streaming engine + health memory]
        Analytics[Vercel Analytics + custom events]
    end

    subgraph Edge["Vercel Edge"]
        Shells[Prerendered HTML shells + spa.html + 404.html]
        Sitemaps[5 sitemap XML files]
        Rewrite["/api/tmdb rewrite"]
        Headers[Redirects + cache / noindex headers]
    end

    subgraph External["External Services"]
        TMDB[(TMDB REST API v3)]
        Firebase[(Firebase Auth + Firestore)]
        Mirrors[3 third-party embed mirrors]
        YT[YouTube IFrame / no-cookie embed]
    end

    Shells --> UI
    UI --> State
    State <--> Firebase
    UI --> Rewrite
    Rewrite --> TMDB
    UI -. direct endpoint failover .-> TMDB
    Player --> Mirrors
    Player -. validated postMessages .- Mirrors
    UI --> SEO
    UI --> Analytics
    UI --> YT
    Sitemaps --> Edge
    Headers --> UI
```

**Design principles**

- **Static-first delivery** — the browser receives a real HTML shell for entity, category, genre, streaming, collection, release, legal, and error routes.
- **No backend surface** — auth, data, and file access are handled by Firebase SDKs under security rules.
- **Fail open on metadata** — TMDB traffic switches between the same-origin proxy and the direct endpoint automatically.
- **Fail over on playback** — three verified mirrors, health memory, reachability preflights, a playback-signal watchdog, and manual recovery controls.
- **Progressive enhancement** — crawlers and link-preview bots see meaningful HTML; users get the full SPA.

---

## 2. Component & Route Topology

Routing uses `react-router-dom` v6 with route-level lazy loading:

| Route | Component | Access | Index policy |
|---|---|---|---|
| `/` | `Home.jsx` | Public | `index, follow` |
| `/movie/:id` | `MovieDetails.jsx` | Public | `index, follow` |
| `/tv/:id` | `MovieDetails.jsx` | Public | `index, follow` |
| `/series/:id` | `MovieDetails.jsx` | Public | Edge 301 → `/tv/:id`; canonical `/tv/:id` |
| `/person/:id` | `ActorDetails.jsx` | Public | `index, follow` |
| `/genre/:genreSlug` | `GenreRoute` → `Category.jsx` or `NotFound.jsx` | Public | `index, follow` for valid hubs with default params |
| `/category/:category` | `Category.jsx` | Public | `index, follow` for configured hubs with default params; legacy single-genre landings allowed |
| `/streaming` | `Streaming.jsx` | Public | `index, follow` |
| `/streaming/:providerId` | `StreamingRoute` | Public | See routing rules below; hubs/providers `index, follow` |
| `/best/:slug` | `BestCollection.jsx` | Public | `index, follow` for the 5 configured slugs |
| `/new-movies` | `Releases.jsx` (`mode="new-movies"`) | Public | `index, follow` (single `?region=XX` allowed) |
| `/ott-releases` | `Releases.jsx` (`mode="ott-releases"`) | Public | `index, follow` (single `?region=XX` allowed) |
| `/watch/:type/:id`, `/watch/:id` | `Watch.jsx` | Public | `noindex, follow` (edge header + runtime) |
| `/search` | `Search.jsx` | Public | `noindex, follow` |
| `/login`, `/register` | `Auth/*.jsx` | Guests | `noindex, follow` |
| `/forgot-password` | `Login` with `initialForgot={true}` | Guests | `noindex, follow` |
| `/verify-email` | `VerificationScreen.jsx` | Pending users | `noindex, follow` |
| `/profile` | `Profile.jsx` | Protected + verified | `noindex, follow` |
| `/watchlist` | `Watchlist.jsx` | Protected + verified | `noindex, follow` |
| `/terms`, `/privacy`, `/contact` | Static pages | Public | `index, follow` |
| `*` | `NotFound.jsx` | Public | `noindex, follow` |

**`StreamingRoute` resolution**

1. If `:providerId` is one of the 10 configured region hubs (`us`, `gb`, `ca`, `au`, `in`, `de`, `fr`, `br`, `mx`, `jp`), render `Streaming` with `regionOverride`.
2. Else if it is any valid two-letter region code, redirect to `/streaming?region=XX`.
3. Else render `StreamingProvider` (unknown slugs fall through to the provider page's not-found state and remain `noindex` under the route policy).

**`GenreRoute` resolution** — valid genre slugs render `Category`; unknown slugs render `NotFound`.

**Shell composition**

```
ThemeProvider
└── AuthProvider
    └── ToastProvider
        └── WatchlistProvider
            └── ReviewsProvider
                └── Router
                    ├── ScrollToTop
                    ├── RouteSEOPolicy
                    ├── Navbar
                    ├── AppRoutes (lazy + Suspense)
                    ├── FooterWrapper (hidden on /login, /register, /verify-email, /forgot-password)
                    └── MobileBottomNav (hidden on /login, /register, /verify-email)
```

`RouteSEOPolicy` calls `resolveRouteSEOPolicy(pathname, search)` on every navigation and applies the resulting canonical (when the route defines one) and robots policy via `CineDBSEOManager`. It is mounted after `ScrollToTop`.

**Indexability rules**

- **Indexable base routes** — `/`, numeric `/movie/:id`, `/tv/:id`, `/series/:id`, `/person/:id`, `/streaming`, the 10 region hubs, the 11 provider guides, the 5 best collections, the 19 genre hubs, `/new-movies`, `/ott-releases`, the 16 configured category hubs, legacy `/category/genre?genre=<single numeric id>`, and `/terms`, `/privacy`, `/contact`.
- **Queries** — allowed only on configured categories (`page=1`, `sort=popularity.desc`), legacy genre landings (`genre` + defaults), genre hubs (defaults), and release pages (single `region=<2 letters>`). All other query strings are `noindex, follow`.
- **Canonicalisation** — `/series/:id` → `/tv/:id`; legacy genre with a known ID → `/genre/<slug>`, otherwise stays at `/category/genre?genre=<id>`; `/streaming/<code>` → lowercase hub path; `/streaming?region=XX` has no indexable canonical; `/watch/*` metadata canonicalises to `/movie/:id` or `/tv/:id` while staying `noindex`.
- **Everything else** — `/search`, auth screens, `/profile`, `/watchlist`, `/spa*`, unknown hub slugs, and unrelated paths are `noindex, follow`.

---

## 3. State Management Layer

State is split into five focused contexts plus reusable hooks. No external state library is used.

| Module | Responsibility |
|---|---|
| **`AuthContext`** | Firebase session, user profile shape, `emailVerified`, pending verification email, login/logout, provider sign-in, password reset, `updateProfile` display-handle edit, and `deleteAccount` orchestration |
| **`WatchlistContext`** | Real-time `onSnapshot` subscription to `users/{uid}/watchlist`, derived ID set, add/remove/toggle operations with verification guards |
| **`ReviewsContext`** | Per-title real-time review subscription, aggregate rating, rating distribution, create/edit/delete, likes, replies (client-side sort) |
| **`ThemeContext`** | Persists `cinedb_theme` and applies `data-theme` to the document root; production defaults to dark |
| **`ToastContext`** | Global transient notifications with type-specific styling |

**Hooks**

- `useDebounce` — delays navbar typeahead queries.
- `useLocalStorage` — persistence helper for small UI preferences.
- `useRegion` — derives region state from the hub path or `?region=` query, exposes region name/phrase/path setters, and defaults to `US`.
- `useUpdateWatchHistory` — merges a watch-session document into `users/{uid}/watchHistory` with `setDoc(..., { merge: true })`.
- `useStreamWatchdog` (under `components/streaming/`) — provider signal validation, hint/backstop timers, and TV `ended` / `episodeChange` callbacks.

**Local persistence keys**

| Key | Purpose |
|---|---|
| `cinedb_theme` | Theme preference (defaults to dark) |
| `cinedb_stream_health_v1` | Mirror health memory: `good` per language bucket (`indian` / `global`), failed server timestamps (6h TTL), per-title failures (7d TTL, max 300 title keys) |

Audio and subtitle preference keys (`cinedb_audio_language`, `cinedb_subtitle_language`) were intentionally removed along with the language pickers.

---

## 4. External API Integrations

### TMDB v3 — catalogue and metadata

- **Client base URL:** `/api/tmdb` (same origin) when `VITE_TMDB_BASE_URL` is unset; setting the variable overrides it (`.env.example` ships the direct endpoint). Image base defaults to `https://image.tmdb.org/t/p`.
- **Production:** `vercel.json` rewrites `/api/tmdb` and `/api/tmdb/:path*` to `https://api.themoviedb.org/3...`.
- **Development:** Vite proxies `/api/tmdb` to TMDB using a custom resolver pinned to public DNS (`8.8.8.8`, `1.1.1.1`) to bypass Indian ISP DNS poisoning. `generate-sitemap.js` uses the same DNS setup and a custom HTTPS agent.
- **Timeout and retries:** 8s request timeout per attempt; network/5xx failures retry with exponential backoff (1s, 2s). The interceptor falls back between the same-origin proxy and direct `https://api.themoviedb.org/3` on network/5xx errors. `404` responses are never retried or switched to another transport.
- **Images:** `https://image.tmdb.org/t/p` with responsive sizes (`w185`, `w342`, `w500`, `w780`, `w1280`).

**Endpoint surface**

- Lists: popular, top rated, upcoming, now playing, trending, on the air, plus TV/movie sports catalogue helpers.
- Discovery: language, genre, year, minimum rating, sort order, page.
- Detail: credits, videos, similar, recommendations, watch/providers (region-aware), external IDs, content ratings.
- Season detail: episode lists and counts.
- Search: multi-search filtered to movies and TV series.
- Genres: movie and TV genre lists.

### Firebase

- **Authentication:** Google OAuth popup, Facebook Login popup, email/password, verification emails, password reset, re-authentication, and account deletion.
- **Firestore:** user profile documents, watchlist, watch history, and reviews.
- **Rules:** see [section 7](#7-cloud-firestore-data-model--security).

### YouTube

- `HeroTrailer.jsx` loads the YouTube IFrame Player API only on demand (9s API timeout), hosts the player on `https://www.youtube-nocookie.com`, and plays muted autoplay trailers with a sound toggle.
- Autoplay loops are skipped for reduced-motion or Save-Data users; static slides replace the trailer at 6s, trailer slides run 26s, the next slide is prefetched, and rotation pauses when the tab is hidden.

### Vercel Analytics

- `inject()` runs in `src/main.jsx` before React mounts, so the first page view is captured.
- `src/utils/analytics.js` wraps `track` with `trackEvent(name, props)`, `trackProviderClick(provider, title, source)` → `provider_click`, and `trackStreamingLink(providerId, tab, source)` → `streaming_link_click`. Analytics failures are swallowed.
- First-party, cookieless usage measurement — no advertising or data-broker scripts.

---

## 5. Streaming Failover Engine

### Mirror registry

All language buckets share the same order; health memory may skip known-bad hosts.

| # | ID | Movie URL | TV URL | Parameters / role |
|---|---|---|---|---|
| 1 | `vidsrcparty` | `https://vidsrc.party/embed/movie/{id}` | `https://vidsrc.party/embed/tv/{id}/{s}/{e}` | `sub=en` (only mirror with a working ISO subtitle parameter); TV adds `autonext=0&nextbutton=0`. Only provider that emits playback signals |
| 2 | `vidlink` | `https://vidlink.pro/movie/{id}` | `https://vidlink.pro/tv/{id}/{s}/{e}` | `selectedLanguage=<lowercase English name>`; `dub` is always `false`, so `multiLang` is never sent. Silent mirror; broad catalogue but observed stuck at "FETCHING DATA" and missing most Indian titles |
| 3 | `vidsrcsu` | `https://vidsrc.su/embed/movie/{id}` | `https://vidsrc.su/embed/tv/{id}/{s}/{e}` | No parameters; silent last-resort mirror |

Removed legacy mirrors: `autoembed`, `videasy`, `vidsrcpm`, `2embedcc`, `2embedskin`, and `embedwave`.

### Failure lifecycle

| Mechanism | Behaviour |
|---|---|
| **Load / reveal timer** | `LOAD_TIMEOUT_MS = 4500` stops covering the embed. `onLoad` is deliberately **not** a success signal — Chrome fires it for DNS errors and carrier block pages. |
| **vidsrc.party preflight** | Revealed unconditionally at 4.5s, with a 10s background root-origin preflight (`PARTY_PREFLIGHT_TIMEOUT_MS = 10000`). Rotates early only on a definitive `unreachable` result; a timeout does not rotate. |
| **Silent-mirror preflight** | 5s `no-cors` reachability preflight after the 4.5s reveal point (`PREFLIGHT_TIMEOUT_MS = 5000`; 9.5s worst case). Rotates only if the host is unreachable. |
| **Playback watchdog** | Only `vidsrcparty` emits `PLAYER_EVENT` (`play`, `timeupdate`, `pause`, `seeked`, `ended`, `episodeChange`) and legacy `PLAYER_PHASE` (`searching`, `starting`, `playing`, `ready`, `failed`). Messages are validated against origin `vidsrc.party` and the active media ID, media type, season, and episode. |
| **Hint timer** | 30s for the signal provider (`HINT_DELAY_SIGNAL_PROVIDER_MS = 30000`); silent mirrors never show a timed hint. |
| **Backstops** | 60s no-signal rotation (`AUTOROTATE_SILENT_PHASE_MS = 60000`) and a 60s post-signal silence guard (`AUTOROTATE_AFTER_PHASE_MS = 60000`). Window blur pauses timers while the viewer engages with the iframe. |
| **Confirmation** | `play`/`seeked`/phase `playing`/`ready`, or a `timeupdate` with a positive position/duration, confirms playback, cancels timers, records the host as healthy in bucket-aware health memory, and clears per-title server failures. `ended` advances TV episodes in the app. |
| **Rotation** | `findNextServerIndex(current, failedIndexes, total)` wraps around and returns the first untried mirror. A monotonic `attemptRef` prevents stale preflight results from overriding a newer attempt. |
| **Late language re-route** | If `original_language` arrives after mount, the engine re-resolves the start index once, only if the viewer has not touched the source. |
| **Full retry** | `clearTitleFailures(titleKey)` plus a fresh `failedIndexes` set, then `resolveStartIndex` with both failure memories ignored. |
| **Total failure** | Error dashboard with retry, popout, and an official TMDB/JustWatch link. The iframe is unmounted while `all_failed` to prevent zombie connections. |

### Health memory (`src/components/streaming/streamHealth.js`)

```
localStorage["cinedb_stream_health_v1"] (module-cached)
{
  good:   { indian: "vidsrcparty", global: "vidsrcparty" },  // last confirmed playing mirror per bucket
  failed: { vidsrcsu: 1797... },                             // last hard failure per server (6h TTL)
  titles: { "movie-579974": { vidlink: 1797... } }           // per-title/episode failures (7d TTL)
}
                                                             // title keys: movie-<id> | tv-<id>-<s>-<e>
                                                             // capped at 300 title keys; oldest pruned on write
```

`resolveStartIndex(servers, originalLanguage, titleKey)`:

1. Prefers a host marked good in the active language bucket (`indian` for Indian languages, `global` otherwise).
2. Otherwise follows the language's server order (both `DEFAULT_ORDER` and `INDIAN_ORDER` are `['vidsrcparty', 'vidlink', 'vidsrcsu']`).
3. Skips servers recorded as recently failed and title/episode failures for the current key.
4. Falls back to all servers when everything is marked bad.

### Watchdog protocol (`useStreamWatchdog.js`)

- **Signal-emitting provider** — `vidsrcparty` only; accepts `PLAYER_EVENT` and legacy `PLAYER_PHASE` postMessages from origins matching `https://*.vidsrc.party` (or `https://vidsrc.party`), after checking media ID, media type, season, and episode.
- **Silent mirrors** — `vidlink` and `vidsrcsu` have no playback protocol. They never show the timed "not starting" hint; `Next Server` stays available and the reachability preflight still rotates unreachable hosts.
- **TV continuity** — `ended` advances the player to the next episode; `episodeChange` syncs the episode/season and URL if the embed advances itself (older builds without `autonext=0`).
- **Hidden mirror names** — viewers see `Connecting…`, `Finding Stream…`, `Starting…`, `Stream Online`, `Switching source…`, `No source available`, and an `Auto-Failover` pill — never server labels.

### Player UI

- **Controls** — `Next Server`, `Reload`, and `Popout` (new-tab playback to bypass carrier iframe inspection); TV adds Prev/Next episode, a season selector, and an episode pill grid.
- **TV episode metadata** — real per-season counts come from TMDB's series `seasons[]`; unknown/failed season calls fall back to synthetic counts (50 episodes / 10 seasons), and stale `?s=&e=` values are clamped into range.
- **Iframe isolation** — `referrerPolicy="no-referrer"`, `allowFullScreen`, restricted `allow` list, no `scrolling` UI; 16:9 canvas reserves layout space while loading.
- **Origin warm-up** — `preconnectStream` adds preconnect/DNS-prefetch hints for the active mirror origin and the next mirror in rotation.

---

## 6. Original Audio & Subtitle Routing

CineDB fixes playback to the title's original audio with English subtitles requested where available. There is no viewer language picker and no persisted audio/subtitle preference.

### Resolution pipeline

1. TMDB details supply `original_language`.
2. `src/components/streaming/audioLanguages.js` maps the language code to the lowercase English label VidLink expects (`ja` → `japanese`, etc.).
3. The mirror URL builders attach the supported parameters for the active mirror.
4. `dub` is always `false`, so VidLink's `multiLang` is never exposed.
5. `sports` and Indian-language detection (`isIndianLanguage`) determine only the health-memory bucket (`indian` / `global`), not mirror order.

### Parameter contract

| Mirror | Movie | TV | Notes |
|---|---|---|---|
| vidsrc.party | `?sub=en` | `?sub=en&autonext=0&nextbutton=0` | Only mirror with a working `?sub=<ISO>` subtitle parameter. Its `?audio=` parameter only supports sub/dub and is not used for routing. |
| VidLink | `?selectedLanguage=<lowercase English name>` | `/tv/{id}/{s}/{e}?selectedLanguage=<lowercase English name>` | Lowercase label match is required. `multiLang=true` is never sent in current code. |
| vidsrc.su | none | none | Last-resort silent mirror |

**Example** — a Japanese-language title resolves `original_language: "ja"` to `selectedLanguage=japanese`.

**Limits**

- Tracks exist only where the upstream catalogue provides them.
- CineDB cannot create a missing dub or subtitle file.
- The in-player CC/⚙ menus remain the final fallback, and the player chrome tells viewers original audio + English subtitles stay on.

---

## 7. Cloud Firestore Data Model & Security

### Document schema

```
users/{uid}
  ├── watchlist/{mediaType}_{id}        # e.g. movie_550
  │     id, itemId, movieId, media_type, title, name, poster_path,
  │     backdrop_path, vote_average, release_date, first_air_date,
  │     overview, addedAt
  │
  └── watchHistory/{type}_{mediaId}     # e.g. movie_550, tv_1399
        mediaId, title, posterPath, type, timestamp,
        seasonNumber (TV), episodeNumber (TV)

movies/{movieId}/reviews/{uid}
      userId, userName, userAvatar, movieId, rating, title, content,
      createdAt, editedAt, likes, likedBy[], replies[]
```

### Security rules (`firestore.rules`)

```javascript
function isSignedIn() { return request.auth != null; }
function isVerified() {
  return isSignedIn() && request.auth.token.email_verified == true;
}
function isOwner(uid) {
  return isSignedIn() && request.auth.uid == uid;
}
```

| Collection | Read | Write |
|---|---|---|
| `users/{uid}` | Any signed-in user | Owner only (rules do not require verification for profile writes) |
| `users/{uid}/watchlist/*` | Verified owner | Verified owner |
| `users/{uid}/watchHistory/*` | Verified owner | Verified owner |
| `movies/{id}/reviews/*` | **Anyone** (`allow read: if true`) | Create: verified, `reviewId == request.auth.uid`, `userId == request.auth.uid`. Update/delete: verified owner (`resource.data.userId == request.auth.uid`) |
| Everything else | Denied | Denied |

**Why verification is enforced twice:** the client blocks unverified accounts from mutating data for clean UX, while Firestore rules enforce the same constraint at the trust boundary. Rules are the source of truth.

**Review ownership nuance:** rules bind create to both the review document ID and `userId`, enforcing one review per user per title at the database level. Update/delete checks `resource.data.userId` against the authenticated UID. Client-side, edit/delete verify `user.uid === reviewId`, while `toggleLike` and `addReply` only check authentication and then call `updateDoc` on the review document; with the current owner-only update rule, non-owner likes and replies are rejected.

**Document ID strategy:** `{type}_{tmdbId}` for user data and `{uid}` for reviews. This makes writes idempotent, prevents duplicate reviews, and allows a single `deleteDoc` to remove an item without a query.

**Account deletion (`src/api/account.js`):** re-authenticate with the email/password credential or an OAuth popup, purge `users/{uid}/watchlist` and `users/{uid}/watchHistory` in 400-write batches, delete `users/{uid}`, then delete the Firebase Auth user. Posted reviews are shared content and remain online unless deleted by their owner first.

---

## 8. Programmatic SEO Lifecycle

CineDB runs two complementary SEO layers.

### A. Runtime head management (`src/utils/seo.js`)

`CineDBSEOManager` exposes:

| Method | Purpose |
|---|---|
| `setMovie(movie)` | Watch-page movie metadata; canonical → `/movie/:id`; `robots: noindex, follow` |
| `setTvEpisode(series, season, episode)` | Watch-page episode metadata; canonical → `/tv/:id`; `robots: noindex, follow` |
| `setPage({...})` | Generic title/description/canonical/OG/Twitter/keywords/alternates/JSON-LD for home, category, entity, static, and search pages |
| `setCanonical(path)` | Updates canonical link + `og:url` only |
| `setRobots(content)` | Updates meta robots + googlebot only |
| `reset()` | Restores baseline head metadata on unmount |

**Implementation details**

- Tags are updated in place with `getOrCreateMeta`, so repeated navigation never duplicates meta tags.
- Descriptions are truncated to ~160 characters on a word boundary.
- `updateAlternateLinks` removes previous `link[data-cinedb-alternate="true"]` nodes and writes the new `hreflang` set for streaming/region pages.
- Page-level JSON-LD lives in a marked `script[data-cinedb-schema="true"]` node (separate from the unmarked static baseline `@graph` in `index.html`); the manager replaces it, and if a page calls `setPage` without `structuredData`, any marked prerendered schema is removed rather than left stale. Prerendered category and legal shells also emit unmarked JSON-LD (like `index.html`), so the manager does not touch those static scripts.
- `RouteSEOPolicy` in `App.jsx` calls `resolveRouteSEOPolicy(pathname, search)` for canonical corrections and per-route robots on every navigation.
- Default robots directive in `applyTags`: `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1`; route policy switches to `noindex, follow` where appropriate.

### B. Build-time prerendering (`scripts/generate-sitemap.js`)

Runs as the second half of `npm run build` (`vite build && node scripts/generate-sitemap.js`):

1. Reads `VITE_TMDB_API_KEY` from `process.env` or the project `.env`; `dns.setServers(['8.8.8.8', '1.1.1.1'])`.
2. With a valid key, fetches 7 TMDB endpoints × 10 pages (`PAGES_PER_ENDPOINT = 10`) with a 250ms pause between endpoints:
   - Movies: `/trending/movie/week`, `/movie/popular`, `/movie/top_rated`, `/movie/upcoming`
   - TV: `/trending/tv/week`, `/tv/popular`, `/tv/top_rated`
3. Deduplicates by TMDB ID and prepends priority movie IDs `[1634905, 1395627, 278]` (priority TV list is currently empty).
4. Fetches static streaming titles (12 movies + 12 TV per provider, 12 per collection and genre page) for prerendered streaming shells.
5. Writes five sitemap XML files, prerendered HTML shells, `404.html`, and `spa.html` into `dist/`.
6. Every template mutation uses `replaceOrThrow`, which fails the build if an expected placeholder in `index.html` is missing.

**Outputs**

| Output | Content |
|---|---|
| `dist/sitemap_index.xml` | Index referencing `sitemap-static.xml` plus `sitemap-movies.xml` / `sitemap-tvshows.xml` when non-empty, each with build-date `<lastmod>` |
| `dist/sitemap.xml` | Combined compatibility sitemap of static + movie + TV URLs |
| `dist/sitemap-static.xml` | 6 static + 16 category + 19 genre + 27 streaming URLs (68 base URLs; streaming = `/streaming` + 10 region hubs + 11 providers + 5 best collections) |
| `dist/sitemap-movies.xml` / `dist/sitemap-tvshows.xml` | Entity URLs with `w780` poster (backdrop fallback) images + image titles; no `<lastmod>`; written even when empty |
| `dist/new-movies.html`, `ott-releases.html`, `terms.html`, `privacy.html`, `contact.html`, `streaming.html` | Static shells |
| `dist/streaming/<code>.html` × 10 | Region hub shells with region-filtered provider list and `hreflang` alternates |
| `dist/streaming/<providerId>.html` × 11 | Provider guide shells (JioHotstar copy explicitly says "in India") |
| `dist/best/<slug>.html` × 5 | Best-collection shells with FAQ + item list |
| `dist/genre/<slug>.html` × 19 | Genre shells with FAQPage + ItemList + BreadcrumbList + WebPage JSON-LD |
| `dist/category/<id>.html` × 16 | Category shells with CollectionPage + BreadcrumbList |
| `dist/movie/<id>.html`, `dist/tv/<id>.html` | Entity shells when a TMDB key fetched titles: primary entity + WatchAction + free Offer (USD) + AggregateRating + FAQPage + BreadcrumbList + `<noscript>` content; priority titles enriched with director/cast credits (schema builder supports up to 12 actors; shell fetches up to 6) |
| `dist/404.html` | Rendered from the build template with `noindex, follow` and canonical removed |
| `dist/spa.html` | Build template with canonical and `og:url` removed so unprerendered routes do not inherit homepage canonical |

Static streaming shells use region `US` unless the provider is region-restricted (JioHotstar → India). Static sitemap node values: homepage 1.0 daily; releases 0.9 daily with build-date lastmod; legal 0.7 monthly without lastmod; categories 0.85 daily without lastmod; genres 0.75 weekly with build-date lastmod; `/streaming` 0.85 daily, region hubs 0.8 daily, providers 0.75 daily, collections 0.8 daily (all with build-date lastmod); movie/TV entities 0.8 weekly without lastmod.

### C. Serving contract

- `vercel.json` enables `"cleanUrls": true`, so `/movie/550` maps to the static `movie/550.html` **before** rewrites apply.
- Routes without a prerendered shell use explicit SPA rewrites to `/spa`, which resolves to `spa.html` (canonical and `og:url` stripped). React writes the real metadata once data resolves.
- `404.html` handles unmatched paths with a noindex shell.
- `public/sitemap.xml` is no longer committed; the generated files in `dist/` are the only sitemap outputs.

### D. Index hierarchy summary

| URL class | Canonical target | Index policy |
|---|---|---|
| `/movie/:id`, `/tv/:id`, `/person/:id` | itself | index |
| `/series/:id` | edge 301 → `/tv/:id` | index via `/tv/:id` |
| `/genre/:slug` | `/genre/<slug>` with default params | index |
| `/category/:id` | `/category/<id>` with default params | index |
| `/category/genre?genre=<id>` | `/genre/<slug>` if known, else self | index only with single numeric genre + defaults |
| `/streaming` | `/streaming` | index |
| `/streaming/<region-hub>` | `/streaming/<lowercase code>` | index + hreflang alternates |
| `/streaming/<provider>` | `/streaming/<id>` | index |
| `/best/<slug>` | `/best/<slug>` | index for the 5 configured slugs |
| `/new-movies`, `/ott-releases` | self | index; `?region=XX` allowed |
| `/watch/*` | `/movie/:id` or `/tv/:id` (metadata only) | noindex + disallowed |
| `/search` | — | noindex + disallowed |
| Auth, `/profile`, `/watchlist` | — | noindex + disallowed |
| `/streaming?region=XX`, non-hub regions | `/streaming` | noindex |
| `/spa`, `/spa.html` | — | disallowed |

### E. Crawl and discovery plumbing

- **`public/robots.txt`** allows `/`, `/movie/`, `/tv/`, `/series/`, `/person/`, `/category/`, `/terms`, `/privacy`, `/contact`, `/cinedb.png`, and all five sitemap files; disallows `/watchlist`, `/profile`, `/login`, `/register`, `/forgot-password`, `/verify-email`, `/watch/`, `/search`, `/spa`, `/spa.html`; points to `https://www.cinedb.xyz/sitemap_index.xml`.
- **HTTP headers** add `X-Robots-Tag: noindex, follow` to `/search`, `/search/`, `/watch/*`, `/login`, `/register`, `/forgot-password`, `/verify-email`, `/profile`, and `/watchlist`.
- **Host consolidation** — `cinedb.xyz/*` returns a 308 to `https://www.cinedb.xyz/*`.
- **Legacy 301s** — `/series/:id` → `/tv/:id`, `/category/top_series` → `/category/tv_top_rated`, `/category/trending_series` → `/category/tv_trending`.
- **Weekly rebuild** — `.github/workflows/weekly-seo-rebuild.yml` runs Mondays at 04:00 UTC plus `workflow_dispatch`, POSTing `secrets.VERCEL_DEPLOY_HOOK_URL` (warns and exits cleanly if the secret is missing).

---

## 9. Performance & Asset Pipeline

- **Route-level splitting** — every page loads through `React.lazy` + `Suspense`.
- **Vendor chunk strategy** (`vite.config.js`):
  - `vendor-react` — React, React DOM, React Router, Scheduler
  - `vendor-firebase` — Firebase packages
  - `vendor-misc` — Axios, date-fns, remaining dependencies
- **Cache policy** — `/assets/*`: `public, max-age=31536000, immutable`; `/cinedb.png`: 1 day + 7-day stale window; all five sitemap XML files: 1h browser cache, 1d edge TTL, 1d stale window, `application/xml; charset=utf-8`.
- **Home loading strategy** — two `Promise.allSettled` batches: above-the-fold hero/top shelves first, then background genre/regional shelves, avoiding 5G concurrent-request caps and blank pages on partial failure.
- **Hero trailer discipline** — YouTube IFrame API loaded on demand, `youtube-nocookie.com` embeds, muted autoplay with sound toggle, 26s trailer / 6s static slide pacing, reduced-motion/Save-Data respect, hidden-tab pause, next-slide prefetch.
- **Image strategy** — fixed aspect ratios, TMDB CDN resizing, poster-first fallbacks, `w780` pre-rendered social/entity images.
- **Font strategy** — Inter and Outfit via Google Fonts with `display=swap`, preconnected origins.
- **CSS strategy** — hand-written token-driven CSS; no runtime CSS-in-JS and no component library.
- **Player warm-up** — preconnect/DNS-prefetch for the active and next mirror origins; failed state unmounts the iframe; loading overlays reserve the 16:9 canvas.
- **Stack versions (`package.json`)** — React `^18.2.0`, React DOM `^18.2.0`, Vite `^5.0.8`, React Router DOM `^6.30.3`, Axios `^1.13.5`, Firebase `^12.10.0`, `@vercel/analytics` `^2.0.1`, `date-fns` `^4.1.0`. No lint or test scripts are configured.

---

## 10. Edge Configuration & Deployment

### Vercel (`vercel.json`)

| Concern | Configuration |
|---|---|
| Canonical host | `cinedb.xyz/*` → `https://www.cinedb.xyz/:path*`, status 308 |
| Legacy redirects | `/series/:id` → `/tv/:id` (301); `/category/top_series` → `/category/tv_top_rated` (301); `/category/trending_series` → `/category/tv_trending` (301) |
| Clean URLs | `cleanUrls: true` so prerendered `.html` files resolve from extensionless URLs before rewrites |
| TMDB proxy | `/api/tmdb` → `https://api.themoviedb.org/3`; `/api/tmdb/:path*` → `https://api.themoviedb.org/3/:path*`; CORS `*`, `GET, OPTIONS` |
| SPA fallback | Explicit rewrites for app routes (movie, tv, person, watch, category, genre, streaming, best, releases, search, legal, auth, profile, watchlist) → `/spa` |
| Robots headers | `X-Robots-Tag: noindex, follow` on `/search`, `/search/`, `/watch/*`, `/login`, `/register`, `/forgot-password`, `/verify-email`, `/profile`, `/watchlist` |
| Sitemap headers | All five XML files: `public, max-age=3600, s-maxage=86400, stale-while-revalidate=86400` + `application/xml; charset=utf-8` |
| Static caching | `/assets/:path*` immutable 1 year; `/cinedb.png` 1 day + 7-day SWR |

### Build pipeline

```bash
npm run build

# 1. vite build
# 2. node scripts/generate-sitemap.js
#      → dist/sitemap_index.xml
#      → dist/sitemap.xml
#      → dist/sitemap-static.xml / sitemap-movies.xml / sitemap-tvshows.xml
#      → dist/new-movies.html / ott-releases.html / streaming.html
#      → dist/terms.html / privacy.html / contact.html
#      → dist/streaming/<10 region hubs>.html + dist/streaming/<11 providers>.html
#      → dist/best/<5 collections>.html
#      → dist/genre/<19 hubs>.html
#      → dist/category/<16 categories>.html
#      → dist/movie/<id>.html + dist/tv/<id>.html   (requires TMDB key)
#      → dist/404.html + dist/spa.html
```

Deployment is triggered from `main`. `firebase.json` is an alternate Firebase Hosting configuration pointing at `dist/` with rewrites and headers; Vercel remains the canonical production deployment.

### Environment variables

```env
VITE_TMDB_API_KEY=
# .env.example ships the direct endpoint; leave unset to use the same-origin /api/tmdb proxy.
VITE_TMDB_BASE_URL=https://api.themoviedb.org/3
VITE_TMDB_IMAGE_BASE_URL=https://image.tmdb.org/t/p

VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

The TMDB key is required in the build environment for movie/TV entity shells, entity sitemap entries, and prerendered title lists. Without it, the static sitemap (68 base URLs) and all non-entity shells (releases, legal, streaming/region/provider/collection, genre, category) still generate with empty title lists.

---

## 11. Operational Constraints

1. **Third-party catalogue coverage** — no mirror carries every title, language, or subtitle track. Routing and health memory improve the odds; they cannot create missing media.
2. **Iframe opacity** — cross-origin embeds cannot be inspected. The engine infers health from validated playback signals, `no-cors` reachability preflights, and provider failure messages rather than DOM state. `onLoad` is not trusted as success, and silent mirrors never display a timed hint.
3. **Sitemap is a catalogue snapshot** — entries cover TMDB's trending/popular/top-rated/upcoming windows and curated priority titles at build time, not the full TMDB database. The Dec 22, 2026 production snapshot contained 1,202 combined URLs (68 static + 609 movies + 525 TV); counts vary with catalogue data and rebuilds.
4. **Public review reads** — Firestore rules allow anyone to read reviews; writes remain verified-owner operations, which also currently blocks non-owner likes and replies stored on the review document. Profile documents are readable by signed-in users and writable only by the owner.
5. **Analytics is minimal but not page-views-only** — first-party cookieless page views plus `provider_click` and `streaming_link_click` interaction events; no behavioural profiling, ads, or data brokers.
6. **Account deletion is live; data export is not** — deletion purges watchlist/history, removes the profile document, and deletes the Firebase Auth user. Reviews persist unless deleted by their owner. Data export, public watchlist sharing, push notifications, PWA installability (currently mobile/PWA meta only, no manifest or service worker), and GitHub OAuth remain roadmap items.
7. **Prerendered metadata can lag edits** — static shells reflect the last build; runtime head management corrects metadata for users and JavaScript-capable crawlers immediately.
8. **`sports` is not an indexable category hub** — it powers a home feed but is excluded from `INDEXABLE_CATEGORIES`. `/streaming?region=XX` and non-hub region codes are likewise noindex; the indexable surfaces are `/streaming` and the 10 `/streaming/<hub>` pages.
9. **Two hosting configs exist** — `vercel.json` is the canonical production config; `firebase.json` mirrors rewrites/headers for alternate static hosting.
10. **No committed sitemap fallback** — `public/sitemap.xml` was removed to avoid shipping stale files; generated sitemaps live in `dist/`.

---

<div align="center">
  <p><strong>CineDB Architecture Documentation © 2026 Makoju Suman Kumar</strong></p>
</div>
