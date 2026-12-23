<div align="center">

<img src="https://www.cinedb.xyz/cinedb.png" alt="CineDB Logo" width="110" />

# 🎬 CineDB — The Modern Cinematic Universe

<p align="center">
  <strong>An India-first entertainment discovery engine and streaming companion built with React 18, Vite 5, TMDB v3, and Firebase.</strong>
</p>

<p align="center">
  <a href="https://www.cinedb.xyz"><img src="https://img.shields.io/badge/Status-Live_Production-00E599?style=for-the-badge&logo=statuspage&logoColor=black" alt="Status" /></a>
  <a href="https://www.cinedb.xyz"><img src="https://img.shields.io/badge/Domain-cinedb.xyz-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Domain" /></a>
  <a href="https://vitejs.dev/"><img src="https://img.shields.io/badge/Vite-5-BD34FE?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" /></a>
  <a href="https://firebase.google.com/"><img src="https://img.shields.io/badge/Firebase-v12-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" /></a>
  <a href="https://developer.themoviedb.org/"><img src="https://img.shields.io/badge/TMDB_API-v3-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white" alt="TMDB" /></a>
</p>

<p align="center">
  <a href="https://www.cinedb.xyz"><strong>🌐 Launch CineDB Live (cinedb.xyz)</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="https://itsmsk.vercel.app/"><strong>👤 Developer Portfolio</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="mailto:ms.kumar.developer05@gmail.com"><strong>📫 Get in Touch</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="#-system-architecture"><strong>📐 Architecture</strong></a>
</p>

<br />

> *"Track what you love, discover what's next, obsess over filmographies, and start every stream on its original audio with English subtitles — inside an OLED-optimized, glassmorphic interface."*

</div>

---

## 📑 Table of Contents

- [Executive Summary](#-executive-summary)
- [Key Highlights](#-key-highlights)
- [System Architecture](#-system-architecture)
- [Detailed Feature Breakdown](#-detailed-feature-breakdown)
  - [1. Real-Time Global Search](#1-real-time-global-search)
  - [2. India-First Taxonomy, Genres & Streaming Guides](#2-india-first-taxonomy-genres--streaming-guides)
  - [3. Three-Tab Recommendation Engine](#3-three-tab-recommendation-engine)
  - [4. Three-Mirror Playback & Failover Engine](#4-three-mirror-playback--failover-engine)
  - [5. Original Audio & English Subtitles](#5-original-audio--english-subtitles)
  - [6. Detail Hub & Watch Experience](#6-detail-hub--watch-experience)
  - [7. Cloud-Synced Watchlist & History](#7-cloud-synced-watchlist--history)
  - [8. Community Review Engine](#8-community-review-engine)
  - [9. Actor & Talent Profiles](#9-actor--talent-profiles)
  - [10. Accounts, Authentication & Account Deletion](#10-accounts-authentication--account-deletion)
  - [11. New Releases, OTT & Best Collections](#11-new-releases-ott--best-collections)
  - [12. Programmatic SEO & Prerendered Pages](#12-programmatic-seo--prerendered-pages)
- [Tech Stack & Engineering Standards](#-tech-stack--engineering-standards)
- [Performance & Core Web Vitals](#-performance--core-web-vitals)
- [Security, Isolation & Privacy](#-security-isolation--privacy)
- [Project Directory Layout](#-project-directory-layout)
- [Local Setup & Deployment](#-local-setup--deployment)
- [Roadmap & Milestones](#-roadmap--milestones)
- [Developer & Copyright](#-developer--copyright)

---

## 🌟 Executive Summary

**CineDB** is a production-deployed cinematic discovery platform and playback companion. It pairs a bespoke, dependency-light React front end with a resilient streaming layer designed for real-world Indian carrier networks.

The product is built around three ideas:

1. **Discovery should feel instant.** TMDB's global catalogue, 16 category feeds, 19 genre hubs, curated shelves, regional streaming guides, and a three-tab recommendation engine make browsing fast and contextual.
2. **Playback should not dead-end.** Three verified embed mirrors, health memory, host reachability preflights, a playback-signal watchdog, and manual recovery controls keep the experience moving when a carrier blocks a host.
3. **Playback should respect the film.** Titles start on their original audio track with English subtitles requested where the source supports them — no language picker getting in the way.

Everything is wrapped in a custom OLED-dark interface with a gold accent system, responsive shelves, and a mobile bottom navigation bar — no heavyweight component library.

---

## 🚀 Key Highlights

| Highlight | Description |
|---|---|
| 🎧 **Original audio by default** | The title's TMDB `original_language` is resolved to the English language label VidLink expects, so foreign films start on their original track instead of the English dub. |
| 💬 **English subtitles requested** | `vidsrc.party` receives `?sub=en`, the only mirror verified with a working subtitle parameter. In-player CC/⚙ menus remain the final fallback. |
| 🛰️ **Three-mirror failover engine** | `vidsrc.party` → VidLink → `vidsrc.su`, with a 4.5s reveal, 5s silent-mirror preflight, 10s background root probe, signal-aware watchdog, health memory, and manual Next Server / Reload / Popout controls. |
| 🇮🇳 **India-first catalogue** | Dedicated Telugu, Hindi, Tamil, Malayalam, Indian Cinema, Telugu Web Series, and Hindi Web Series hubs, plus regional genre and streaming discovery. |
| 🎯 **Three-tab recommendations** | *Recommended For You*, *Similar Titles*, and *Top Rated* with carousel and grid modes. |
| ☁️ **Cloud watchlist + history** | Firestore-backed watchlist and watch history; TV cards record and display the last watched season and episode. |
| 🆕 **New releases & OTT guides** | Dedicated `/new-movies` and `/ott-releases` pages, region hubs under `/streaming/:code`, 11 platform guides, and 5 language-specific best collections. |
| 🚀 **Build-time prerendering** | Static HTML shells for movie, TV, category, genre, streaming, release, legal, 404, and SPA fallback routes — link previews work without JavaScript. |
| 🧠 **ISP-resilient TMDB access** | Same-origin `/api/tmdb` proxy by default, with automatic proxy ↔ direct endpoint failover and public-DNS resolution for local development and builds. |
| 🔐 **Three sign-in paths + deletion** | Google OAuth, Facebook Login, and email/password with mandatory verification, password reset, profile handle editing, and self-service account deletion. |

---

## 📐 System Architecture

```mermaid
graph TD
    Client[React 18 SPA] --> Router[React Router v6 + lazy routes]
    Router --> Pages[Home / Detail / Watch / Category / Genre / Streaming / Releases / Search / Profile]
    Pages --> Context[Auth · Watchlist · Reviews · Theme · Toast]
    Context <--> Firebase[(Firebase Auth + Firestore)]

    Pages --> API[TMDB API layer]
    API --> Proxy["/api/tmdb same-origin proxy"]
    Proxy --> TMDB[(TMDB v3)]
    API -. automatic endpoint failover .-> TMDB

    Pages --> Engine[Streaming engine]
    Engine --> Mirrors[3 embed mirrors + health memory + signal watchdog]

    Pages --> SEO[CineDBSEOManager + RouteSEOPolicy]
    SEO --> Head[Title · Meta · OG · Twitter · JSON-LD · hreflang]

    Build[Vite build + generate-sitemap.js] --> Shells[Prerendered HTML shells]
    Build --> Sitemaps[5 sitemap XML files]
    Shells --> Edge[Vercel Edge]
    Weekly[GitHub Action — Mon 04:00 UTC] --> Hook[Vercel Deploy Hook]
    Hook --> Build
```

**Request path in production**

1. Vercel serves the prerendered HTML shell when one exists (movie, TV, category, genre, streaming, region/provider/collection, releases, legal, 404) and the stripped `spa.html` fallback everywhere else.
2. React hydrates. `RouteSEOPolicy` applies the route's canonical and robots policy; `CineDBSEOManager` writes page metadata and replaces marked prerendered JSON-LD with the richer runtime schema (category and legal shells ship unmarked JSON-LD, so their static scripts are not replaced).
3. Catalogue data is fetched from `/api/tmdb/*`, rewritten at the edge to `https://api.themoviedb.org/3/*`.
4. The player resolves its starting mirror from health memory and the title's language bucket, then rotates through the remaining mirrors if the active one fails.

---

## 🔍 Detailed Feature Breakdown

### 1. Real-Time Global Search

- **Debounced navbar typeahead** (300ms, minimum 2 characters) with poster thumbnails, movies and TV only, up to 6 results, and keyboard navigation (`↑`, `↓`, `Enter`, `Escape`, `Ctrl/Cmd+K`).
- **Full search page** at `/search?q=...` using TMDB multi-search filtered to movies and TV series, with pagination.
- **Shareable URLs** — every query lives in the query string, so results can be linked or refreshed without state loss.
- **Search is intentionally `noindex`** — it is a utility surface, not a landing page.

### 2. India-First Taxonomy, Genres & Streaming Guides

Dedicated, crawlable hubs for the regional industries that matter most to the target audience:

| Hub | Route | Filter |
|---|---|---|
| Tollywood | `/category/telugu` | `language=te` |
| Bollywood | `/category/hindi` | `language=hi` |
| Kollywood | `/category/tamil` | `language=ta` |
| Mollywood | `/category/malayalam` | `language=ml` |
| Pan-Indian | `/category/indian` | `hi\|te\|ta\|ml\|kn` |
| Regional series | `/category/telugu_series`, `/category/hindi_series` | TV + language |

**Catalogue taxonomy**

- **16 configured category feeds** — 9 movie hubs (`popular`, `top_rated`, `upcoming`, `now_playing`, `telugu`, `hindi`, `indian`, `tamil`, `malayalam`) and 7 TV hubs (`tv_popular`, `tv_top_rated`, `tv_trending`, `tv_on_the_air`, `telugu_series`, `hindi_series`, `sports_tv`). The `sports` listing used on the home page is not an indexable category hub.
- **19 genre hubs** at `/genre/:slug` — `action`, `adventure`, `animation`, `comedy`, `crime`, `documentary`, `drama`, `family`, `fantasy`, `history`, `horror`, `music`, `mystery`, `romance`, `science-fiction`, `tv-movies`, `thriller`, `war`, `western`. `GENRE_OPTIONS` holds 20 entries across 19 unique TMDB IDs because History and Sport share ID 36.
- **Streaming discovery** — 30 supported region codes, 10 indexable region hubs (`/streaming/us`, `gb`, `ca`, `au`, `in`, `de`, `fr`, `br`, `mx`, `jp`), 11 platform guides (Netflix, Prime Video, JioHotstar, ZEE5, SonyLIV, aha, Sun NXT, Apple TV, Lionsgate Play, Hoichoi, ManoramaMAX), and 5 best-collection pages.
- **Regional provider availability** — JioHotstar is marked India-only; outside India its guide renders the India catalogue with a clear availability notice instead of dropping the page.

### 3. Three-Tab Recommendation Engine

The detail page ends with a context-aware recommendation surface rather than a single "More Like This" strip:

- **🎯 Recommended For You** — TMDB recommendation results blended with a genre-affinity score.
- **🎬 Similar Titles** — TMDB similarity graph for the current title.
- **⭐ Top Rated** — high-rated titles within the same genre space.

Each tab supports a **carousel** and **grid** view, shows item counts, and includes a one-tap watchlist toggle on every card.

### 4. Three-Mirror Playback & Failover Engine

CineDB treats playback as a failover problem, not a single embed.

| Layer | Behaviour |
|---|---|
| **Mirror registry** | `vidsrc.party` (primary, emits playback signals) → VidLink (fallback) → `vidsrc.su` (last resort), in that order for every language bucket |
| **Reveal / load timer** | 4.5s — stops covering the embed; `onLoad` is deliberately **not** trusted as a success signal |
| **Signal provider** | `vidsrc.party` is revealed unconditionally at 4.5s; a 10s background root probe rotates early only on a definitive `unreachable` result |
| **Silent mirrors** | 5s `no-cors` reachability preflight after the 4.5s reveal point; rotate only when the host is unreachable (9.5s worst case) |
| **Playback watchdog** | Only `vidsrc.party` reports `PLAYER_EVENT` / legacy `PLAYER_PHASE`; 30s manual hint if no signal, 60s no-signal backstop rotation, 60s post-signal silence guard |
| **Health memory** | `localStorage` `cinedb_stream_health_v1`: last-good per language bucket, host failures (6h TTL), per-title/episode failures (7d TTL, capped at 300 title keys) |
| **Manual controls** | `Next Server`, `Reload`, and `Popout`; total failure shows an error dashboard with retry and official TMDB/JustWatch fallback |
| **TV episode navigator** | Season and episode pickers with real per-season counts from TMDB's `seasons[]`, synthetic fallback if a season call fails, and stale `?s=&e=` clamping |

Mirror names are **hidden from the UI**: viewers see statuses such as `Connecting…`, `Finding Stream…`, `Starting…`, `Stream Online`, `Switching source…`, and `No source available`, plus an `Auto-Failover` pill.

### 5. Original Audio & English Subtitles

Playback is fixed to the title's original audio with English subtitles requested where available — there is no audio/subtitle picker UI or persisted language preference.

- `Original` resolves to the title's TMDB `original_language`; `src/components/streaming/audioLanguages.js` maps language codes to the English labels VidLink matches.
- **VidLink** receives `?selectedLanguage=<lowercase language name>`. Without it, foreign films can fall back to the English dub. `multiLang=true` is not sent (dubs remain off).
- **vidsrc.party** receives `?sub=en`; it is the only mirror with a working subtitle parameter. Its `?audio=` parameter only implements sub/dub and is not used for language routing.
- **vidsrc.su** receives no audio or subtitle parameters.
- TV links add `autonext=0&nextbutton=0` to `vidsrc.party` so CineDB owns episode navigation.

> **Honest constraint:** embeds can only expose the tracks their own catalogues contain. CineDB forces the correct starting parameters and routes to the best source, but it cannot invent a dub or subtitle file that no mirror provides. The in-player CC/⚙ menus remain the fallback.

### 6. Detail Hub & Watch Experience

**Movie/TV detail page (`/movie/:id`, `/tv/:id`)**

- Cinematic hero with original title, poster, rating, year, runtime/season info, genres, synopsis, director, watchlist, share, and trailer controls.
- **At a Glance** rail (status, language, writers, studio) and sticky section-jump navigation covering Overview, Where to Watch, Videos, Cast, Crew, Details, Similar, Explore, FAQ, and Reviews.
- **Watch Now** opens the in-page stream console (`#cinedb-stream-player`) without leaving the page.
- **Where to Watch** uses TMDB/JustWatch provider data with a 12-region shortlist (`US, GB, IN, CA, AU, DE, FR, ES, IT, BR, JP, KR`) plus the detected region, any valid two-letter region, Stream / Rent / Buy columns, direct provider links with search fallbacks, and a JustWatch attribution link.
- Cast/crew cards link to `/person/:id`; FAQ, recommendations, and reviews complete the page.
- Unreleased titles show a **Coming Soon** state and disable playback.

**Watch page (`/watch/:type/:id`, `/watch/:id`)**

- Dedicated playback environment with Theater Mode (including a `T` keyboard shortcut), Popout, and fullscreen-capable embed.
- Side panel with poster, rating, year, runtime or season/episode counts, and top cast; tabs for **Overview**, **Cast**, and **Reviews**.
- **Accuracy gate** verifies the TMDB title and media type before mounting an embed, blocking wrong-title playback and showing a not-found panel for invalid IDs.
- Viewing is logged once per title/episode; TV episode changes sync back to the URL as `?s=<season>&e=<episode>`.

### 7. Cloud-Synced Watchlist & History

- **Watchlist** lives at `users/{uid}/watchlist/{type_id}` (for example `movie_550`) and syncs in real time via Firestore `onSnapshot`, with toast feedback on every mutation.
- **Watch history** lives at `users/{uid}/watchHistory/{type}_{mediaId}` and stores `mediaId`, `title`, `posterPath`, `type`, `timestamp`, and TV `seasonNumber` / `episodeNumber`.
- The **Recently Watched** row on the home page (signed-in users) shows episode badges and one-tap return links.
- Both features require a **verified email**, enforced client-side and in Firestore security rules.

### 8. Community Review Engine

- **1–5 star ratings** with a labelled rating scale.
- **One review per user per title** (document ID = user UID), with full edit and delete support.
- **Rating distribution chart** computed from live review data.
- **Likes and threaded replies** — stored on the review document (`likedBy`/`likes`, `replies`) via `updateDoc`; because the current rules allow updates only by the verified review owner, non-owner attempts fail with a permission error.
- Reviews are **publicly readable**; creation requires a verified account whose UID matches the review document ID and `userId`, and update/delete requires the verified owner.
- Review title limit is 100 characters and body limit is 2,000 characters.

### 9. Actor & Talent Profiles

- Biography, known-for department, birthday/deathday, and place of birth.
- Filterable filmography with department, sort, and media-type controls.
- Direct jumps between people, movies, and series.
- `Person` JSON-LD (name, image, description, jobTitle, birthDate, deathDate, birthPlace, and IMDb `sameAs`) so filmography pages are eligible for entity rich results.

### 10. Accounts, Authentication & Account Deletion

| Method | Flow |
|---|---|
| **Google OAuth** | One-tap popup sign-in |
| **Facebook Login** | One-tap popup sign-in |
| **Email & password** | Registration and sign-in with client-side validation |
| **Email verification** | Mandatory gate before watchlist, history, and review writes |
| **Password reset** | Emailed reset link via Firebase Auth |
| **Profile handle editing** | 3–20 characters (`A-Z`, `a-z`, `0-9`, `_`, `.`, `-`) saved to the Firebase display name |
| **Account deletion** | Re-authenticate with password or OAuth popup, type `DELETE`, purge watchlist/history in 400-write batches, remove the user document, then delete the Firebase Auth user |

Unverified accounts remain signed in but are routed to `/verify-email`, where verification is polled automatically and the email can be resent. Posted reviews remain online after account deletion unless removed beforehand; **data export is not implemented yet** and remains on the roadmap.

### 11. New Releases, OTT & Best Collections

- **New Movies** (`/new-movies`) — three sections: *In Theaters Now*, *Released This Month* (last 45 days), and *Upcoming*, with month/year copy and FAQ schema.
- **OTT Releases** (`/ott-releases`) — region-aware *New Movies on OTT This Week* and *New TV Shows on OTT This Week* for the last 30 days, ordered by current popularity, with a platform grid below.
- **Streaming Guide** (`/streaming`) — region-aware platform grid, best collections, "How it works" steps, region chips, and a "Where the links go" disclaimer; supports `?region=XX`.
- **Region hubs** (`/streaming/:code`) — 10 indexable markets (`US, GB, CA, AU, IN, DE, FR, BR, MX, JP`) with `hreflang` alternates and `x-default`.
- **Provider guides** (`/streaming/:providerId`) — Movies/TV tabs, live discover results for the selected region, load-more up to 10 pages, provider search link, FAQ accordion, and `provider_click` / `streaming_link_click` analytics.
- **Best collections** (`/best/:slug`) — 5 curated pages (Telugu on Prime Video, Hindi on JioHotstar, Tamil on Netflix, Malayalam on Prime Video, Hindi on Netflix), filtered to `vote_average >= 6`, `vote_count >= 10`, and sorted by popularity.
- **Releases pages** are linked from the home highlight cards, footer, and site navigation.

### 12. Programmatic SEO & Prerendered Pages

- **Build-time HTML shells** for movie and TV entities, 16 category hubs, 19 genre hubs, `/streaming` + 10 region hubs + 11 provider guides + 5 best collections, `/new-movies`, `/ott-releases`, `/terms`, `/privacy`, and `/contact`, plus `404.html` and `spa.html`.
- Each shell carries a unique title, description, canonical, Open Graph/Twitter tags, and route-appropriate JSON-LD (`Movie`, `TVSeries`, `WebPage`, `ItemList`, `FAQPage`, `BreadcrumbList`, etc.).
- **Runtime head management** via `CineDBSEOManager` plus `RouteSEOPolicy` for per-route robots and canonical corrections.
- **Sitemap index + child sitemaps** — `sitemap_index.xml` references `sitemap-static.xml`, `sitemap-movies.xml`, and `sitemap-tvshows.xml`; `sitemap.xml` remains as a combined file. The static sitemap contains **68 base URLs** (6 static + 16 category + 19 genre + 27 streaming), before catalog-dependent movie/TV URLs. At the December 22, 2026 production snapshot, the combined sitemap contained 1,202 URLs (68 static + 609 movies + 525 TV); counts vary with TMDB at build time.
- **Crawl hygiene** — `/watch/*`, `/search`, auth screens, `/profile`, `/watchlist`, and `/spa*` are `noindex`/disallowed; faceted listing URLs canonicalise away from indexable hubs.
- **Apex consolidation** — `cinedb.xyz` permanently redirects (308) to `www.cinedb.xyz`.
- **Weekly rebuild** — `.github/workflows/weekly-seo-rebuild.yml` runs every Monday at 04:00 UTC (and supports `workflow_dispatch`), POSTing the `VERCEL_DEPLOY_HOOK_URL` secret.

---

## 💻 Tech Stack & Engineering Standards

```
Frontend
  ├── Core:         React 18.2 (Strict Mode)
  ├── Build:        Vite 5.0 (ESM, code splitting, manual vendor chunks)
  ├── Routing:      React Router DOM 6.30 (React.lazy + Suspense)
  ├── Styling:      Hand-written CSS3 (custom properties, no UI framework)
  └── HTTP:         Axios 1.13 (8s timeout, retry interceptor, endpoint failover)

Cloud & Data
  ├── Auth:         Firebase Authentication 12 (Google, Facebook, email/password)
  ├── Database:     Cloud Firestore with verified-owner security rules
  ├── Hosting:      Vercel (edge redirects, rewrites, cache/noindex headers, clean URLs)
  ├── Analytics:    @vercel/analytics 2 (page views + custom events)
  ├── Build SEO:    scripts/generate-sitemap.js (sitemaps + HTML shells)
  └── Metadata:     TMDB v3 through the same-origin /api/tmdb proxy

Playback
  └── 3 third-party embed mirrors with health memory, reachability preflights,
      signal watchdog, and automatic rotation
```

**Engineering conventions**

- No global state library: five focused React contexts cover auth, watchlist, reviews, theme, and toasts.
- Every route is lazily imported; heavy vendor code is split into `vendor-react`, `vendor-firebase`, and `vendor-misc` chunks.
- TMDB access is wrapped in one API module with consistent errors, image helpers, retries, and automatic endpoint switching. 404 responses are never retried on another transport.
- Player behaviour is configuration-driven — mirror registries, reachability timings, signal watchdog constants, region hubs, providers, genres, collections, and SEO copy live in dedicated modules.

---

## ⚡ Performance & Core Web Vitals

- **Route-level code splitting** — home, detail, watch, category, streaming, releases, search, profile, auth, and legal pages load on demand behind `Suspense`.
- **Stable vendor chunks** — `vendor-react`, `vendor-firebase`, and `vendor-misc` are cached independently from application code.
- **Immutable asset caching** — `/assets/*` is served with `Cache-Control: public, max-age=31536000, immutable`.
- **Cache headers** — all five sitemap XML files are cached for an hour at the edge with a one-day edge TTL and stale window; `/cinedb.png` gets one day plus a seven-day stale window.
- **Batched home fetching** — above-the-fold hero and top shelves load in a small `Promise.allSettled` batch, with the remaining genre and regional shelves in a background second batch, avoiding 5G concurrent-request caps and partial-failure blank pages.
- **Hero trailer discipline** — YouTube IFrame API loads through `youtube-nocookie.com`, muted autoplay is disabled for reduced motion or Save-Data, the next slide is prefetched, and rotation pauses in hidden tabs. Static slides rotate at 6s; playing trailers get 26s.
- **Responsive imagery** — TMDB CDN sizes (`w185`, `w342`, `w500`, `w780`, `w1280`) keep cards, heroes, and social images lightweight.
- **Resource hints** — baseline preconnects to Google Fonts and TMDB image/API hosts, DNS prefetch for YouTube thumbnails, and dynamic preconnect/DNS-prefetch for the active and next mirror origins.
- **Player resilience** — loading overlays reserve the 16:9 canvas, and the embed iframe is unmounted entirely when every mirror fails, stopping zombie connections on metered networks.

---

## 🔒 Security, Isolation & Privacy

1. **Iframe isolation** — third-party players run in iframes with `referrerPolicy="no-referrer"`, a restricted `allow` list (autoplay, encrypted media, picture-in-picture, fullscreen), and native fullscreen.
2. **Verified-only writes** — watchlist and history access is restricted to verified owners; profile documents are readable by signed-in users and writable only by the owner:
   ```javascript
   match /users/{userId}/watchlist/{itemId} {
     allow read, write: if isVerified() && isOwner(userId);
   }
   ```
3. **Public reviews, protected writes** — anyone can read reviews; creation requires a verified account and `reviewId == request.auth.uid` with matching `userId`, enforcing one review per user per title at the database level. Only the owner can edit or delete.
4. **Account deletion** — re-authenticates with the password or an OAuth popup, removes watchlist/history documents in 400-write Firestore batches, deletes the user document, then deletes the Firebase Auth account. Reviews are shared content and remain unless deleted by their owner.
5. **No advertising or data-broker scripts** — analytics is Vercel's first-party product with optional custom interaction events (`provider_click`, `streaming_link_click`).
6. **Minimal data model** — the app stores only what the product needs: account identity, display handle, watchlist items, watch history, and reviews.

---

## 📂 Project Directory Layout

```
CineDB/
├── .github/
│   └── workflows/
│       └── weekly-seo-rebuild.yml          # Monday 04:00 UTC deploy-hook rebuild
├── public/
│   ├── cinedb.png                          # Brand asset / favicon
│   └── robots.txt                          # Crawl directives + sitemap index
├── scripts/
│   └── generate-sitemap.js                 # Sitemaps, static shells, 404, SPA fallback
├── src/
│   ├── api/
│   │   ├── account.js                      # Reauth + purge + Firebase Auth deletion
│   │   ├── auth.js                         # Google, Facebook, email/password wrappers
│   │   ├── firebase.js                     # Firebase app / auth / Firestore init
│   │   └── tmdb.js                         # TMDB client, proxy failover, image helpers
│   ├── components/
│   │   ├── dashboard/                      # RecentlyWatchedRow
│   │   ├── Recommendations/                # Three-tab recommendation surface
│   │   ├── Reviews/                        # Review form, cards, rating distribution
│   │   ├── streaming/                      # Player components, health memory, watchdog, audio map
│   │   ├── HeroTrailer.jsx                 # Muted autoplay hero trailer
│   │   ├── RegionSelector.jsx              # Reusable region picker
│   │   ├── Navbar.jsx                      # Header, typeahead search, dropdown menus
│   │   ├── Footer.jsx                      # Discover / Genres / Account / Legal columns
│   │   ├── MobileBottomNav.jsx             # Native-feel mobile navigation
│   │   ├── MovieCard.jsx                   # Poster card with rating + watchlist toggle
│   │   └── VerificationScreen.jsx          # Email verification gate
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   ├── WatchlistContext.jsx
│   │   ├── ReviewsContext.jsx
│   │   ├── ThemeContext.jsx
│   │   └── ToastContext.jsx
│   ├── hooks/
│   │   ├── useDebounce.js
│   │   ├── useLocalStorage.js
│   │   ├── useRegion.js                    # Region state in hub path or ?region= query
│   │   └── useUpdateWatchHistory.js
│   ├── pages/
│   │   ├── Home.jsx                        # Hero, quick filters, highlights, shelves
│   │   ├── MovieDetails.jsx                # Movie / TV detail hub
│   │   ├── Watch.jsx                       # Playback environment, tabs, side panel
│   │   ├── Category.jsx                    # Category and genre listing pages
│   │   ├── Streaming.jsx                   # Region-aware streaming hub
│   │   ├── StreamingProvider.jsx           # Platform guide with Movies/TV tabs
│   │   ├── BestCollection.jsx              # Language + platform best lists
│   │   ├── Releases.jsx                    # /new-movies and /ott-releases
│   │   ├── Search.jsx
│   │   ├── ActorDetails.jsx
│   │   ├── Watchlist.jsx
│   │   ├── Profile.jsx                     # Account, handle editor, Danger Zone
│   │   ├── Auth/                           # Login, Register
│   │   └── Contact.jsx, TermsOfService.jsx, PrivacyPolicy.jsx, NotFound.jsx
│   ├── styles/                             # Design tokens, themes, page styles
│   └── utils/
│       ├── analytics.js                    # trackEvent, provider & streaming-link events
│       ├── collections.js                  # 5 best-collection definitions
│       ├── constants.js                    # Categories, genres, languages, sort options
│       ├── genres.js                       # 19 genre hub definitions + FAQ copy
│       ├── regions.js                      # 30 regions, 10 region hubs, alternates
│       ├── releasesSeo.js                  # Release page titles, descriptions, FAQ
│       ├── seo.js                          # CineDBSEOManager + route policy resolver
│       ├── streamingProviders.js           # 11 platform guide definitions
│       ├── titleSeo.js                     # Entity title tags + FAQ schema builders
│       ├── trailers.js                     # Hero trailer scoring + cache
│       └── validators.js, helpers.js
├── firestore.rules                         # Verified-owner + public-review rules
├── firestore.indexes.json
├── vercel.json                             # Redirects, rewrites, headers, clean URLs
├── firebase.json                           # Alternate static hosting config
└── vite.config.js                          # Dev proxy, vendor chunk strategy
```

---

## 🛠️ Local Setup & Deployment

### Prerequisites

- **Node.js** 18 or newer
- **npm** 9 or newer
- A **TMDB API key** ([developer.themoviedb.org](https://developer.themoviedb.org/docs/getting-started))
- A **Firebase project** with Authentication and Firestore enabled

### Installation

> **Note:** the application source is proprietary and lives in a private repository. The commands below document how CineDB is built, configured, and deployed; running them requires repository access.

```bash
git clone https://github.com/Msumankumar05/CineDB.git
cd CineDB
npm install
cp .env.example .env
```

Configure `.env`:

```env
# TMDB
VITE_TMDB_API_KEY=your_tmdb_api_key_here
# .env.example ships the direct endpoint; leave unset to use the same-origin /api/tmdb proxy.
VITE_TMDB_BASE_URL=https://api.themoviedb.org/3
VITE_TMDB_IMAGE_BASE_URL=https://image.tmdb.org/t/p

# Firebase
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

> **Networking note:** when `VITE_TMDB_BASE_URL` is unset, the client calls TMDB through `/api/tmdb`. In development, Vite proxies that path using public DNS resolvers (`8.8.8.8`, `1.1.1.1`) to bypass Indian ISP DNS poisoning of `api.themoviedb.org`. In production, Vercel rewrites the same path at the edge.

### Scripts

```bash
npm run dev       # Vite dev server with the TMDB proxy
npm run build     # Production bundle + sitemaps, prerendered shells, 404, spa.html
npm run preview   # Serve the production build locally
```

### Deployment

The repository deploys to Vercel from `main`. The build step is `vite build && node scripts/generate-sitemap.js`, which writes five sitemap XML files, prerendered HTML shells, `404.html`, and `spa.html` into the deployed `dist/` output. Without a TMDB key at build time, the script still writes the 68-URL static sitemap and every non-entity shell (releases, legal, streaming/region/provider/collection, genre, category) with empty title lists, but movie/TV entity shells and their sitemap entries require the key.

`vercel.json` provides the apex→www 308 redirect, legacy 301 redirects (`/series/:id` → `/tv/:id`, `/category/top_series` → `/category/tv_top_rated`, `/category/trending_series` → `/category/tv_trending`), `cleanUrls`, SPA rewrites, TMDB proxy rewrites, cache headers, and noindex headers for `/search`, `/watch/*`, auth screens, `/profile`, and `/watchlist`. A weekly GitHub Action triggers a rebuild through `VERCEL_DEPLOY_HOOK_URL`; `firebase.json` remains as an alternate static hosting configuration.

---

## 🗺️ Roadmap & Milestones

- [x] **Google, Facebook & email authentication** — three production sign-in paths
- [x] **Original audio + English subtitles** — fixed playback track parameters and health-aware mirror selection
- [x] **Three-mirror failover engine** — reachability preflights, signal watchdog, health memory, retry dashboards
- [x] **India-first catalogue taxonomy** — regional hubs, 19 genre hubs, provider/region guides and best collections
- [x] **New releases & OTT discovery** — `/new-movies`, `/ott-releases`, streaming guide
- [x] **Three-tab recommendations** — recommended, similar, and top rated
- [x] **Prerendered SEO architecture** — sitemap index, static/entity shells, JSON-LD, weekly rebuild hook
- [x] **Watch history** — season/episode tracking with Recently Watched row and URL sync
- [x] **Self-service account deletion** — reauthentication, data purge, Firebase Auth removal, display handle editor
- [ ] **Data export** — self-service download of watchlist, history, and reviews
- [ ] **Public watchlist sharing** — shareable community lists
- [ ] **Push notifications** — new episode and release alerts
- [ ] **Progressive Web App** — offline shell and installable manifest (currently only mobile/PWA theme metadata; no service worker)
- [ ] **GitHub OAuth** — additional developer-friendly login option

---

## 📬 Developer & Copyright

**Built with passion by Makoju Suman Kumar**  
*Full-Stack Engineer & Designer*

- 🌐 **Portfolio:** [itsmsk.vercel.app](https://itsmsk.vercel.app/)
- 🐙 **GitHub:** [@Msumankumar05](https://github.com/Msumankumar05)
- 💼 **LinkedIn:** [in/itsmskdev](https://www.linkedin.com/in/itsmskdev/)
- ✉️ **Email:** [ms.kumar.developer05@gmail.com](mailto:ms.kumar.developer05@gmail.com)

---

### ⚖️ Copyright Notice

**Copyright © 2026 Makoju Suman Kumar. All rights reserved.**

*This showcase repository and its documentation are provided publicly for viewing, evaluation, and portfolio assessment purposes. The source code, UI designs, and original architectures are proprietary. Movie metadata and imagery are provided courtesy of [The Movie Database (TMDB)](https://www.themoviedb.org/). CineDB does not host, upload, or control third-party video streams.*

<br />

<div align="center">
  <a href="https://www.cinedb.xyz">
    <img src="https://img.shields.io/badge/Launch-CineDB.xyz-E50914?style=for-the-badge&logo=netflix&logoColor=white" alt="Launch CineDB" />
  </a>
</div>
