# ✨ CineDB — Complete Feature Matrix & Capabilities

> A granular technical breakdown of every user-facing surface and background capability in CineDB.

---

## 📑 Feature Index

1. [Discovery & Catalog Browsing](#1-discovery--catalog-browsing)
2. [India-First Taxonomy, Genres & Streaming Guides](#2-india-first-taxonomy-genres--streaming-guides)
3. [Three-Tab Recommendations](#3-three-tab-recommendations)
4. [Media Detail & Metadata Hub](#4-media-detail--metadata-hub)
5. [Streaming Console & Failover Engine](#5-streaming-console--failover-engine)
6. [Original Audio & English Subtitles](#6-original-audio--english-subtitles)
7. [Watch Experience, History & Sync](#7-watch-experience-history--sync)
8. [Accounts, Authentication & Account Deletion](#8-accounts-authentication--account-deletion)
9. [Community Reviews & Ratings](#9-community-reviews--ratings)
10. [UI/UX, Navigation & Mobile Optimization](#10-uiux-navigation--mobile-optimization)
11. [Programmatic SEO, Prerendering & Performance](#11-programmatic-seo-prerendering--performance)
12. [API Resilience, Analytics & Deployment](#12-api-resilience-analytics--deployment)

---

## 1. Discovery & Catalog Browsing

- **Rotating hero** — featured titles with an auto-advancing backdrop, rating, year, synopsis, Watch Now, Trailer, watchlist toggle, share menu (X/Twitter, Facebook, WhatsApp, Telegram, copy link), live badge, and scroll indicator. Trailers are played muted through the YouTube IFrame API (`youtube-nocookie.com`); trailer slides run 26s, static fallback slides run 6s, autoplay is disabled for `prefers-reduced-motion` or Save-Data, the next slide is prefetched, and rotation pauses in hidden tabs.
- **Quick filters** — one-tap chips for All, Telugu, Hindi, Indian, Action, Comedy, Drama, Sci-Fi, Horror, Romance, Documentary, Thriller, Animation, Adventure, Crime, and Mystery. Selecting one swaps the home shelves for a filtered movie grid.
- **Highlight cards** — direct entry points to `/new-movies`, `/ott-releases`, and `/streaming`.
- **Curated shelves** — Popular, Telugu, Hindi, Indian Cinema, Trending Series, Top Rated Series, Sports Documentaries, Sports TV Shows, Top Rated, Upcoming Releases, Action, Comedy, Drama, Sci-Fi, Horror, Romance, Documentary, Thriller, Animation, Adventure, Crime, and Mystery.
- **Recently Watched row** — signed-in viewers get their last watched titles on the home page, with TV entries returning to the recorded season/episode.
- **Batched home fetching** — the above-the-fold hero and top shelves load in a `Promise.allSettled` batch, with the remaining genre and regional shelves in a second background batch, so a single TMDB failure cannot blank the page.
- **Category feeds** — 16 configured hubs: 9 movie categories (`popular`, `top_rated`, `upcoming`, `now_playing`, `telugu`, `hindi`, `indian`, `tamil`, `malayalam`) and 7 TV categories (`tv_popular`, `tv_top_rated`, `tv_trending`, `tv_on_the_air`, `telugu_series`, `hindi_series`, `sports_tv`). The `sports` listing is used on Home but is not an indexable category hub.
- **Listing controls** — release year, minimum rating, genre, sort, and page. Sort options cover most/least popular, highest/lowest rated, newest/oldest, title A-Z/Z-A, and highest/lowest grossing. Listing state is reflected in the URL; pagination is capped at 500 pages.
- **Legacy redirects** — `vercel.json` 301s `/series/:id` → `/tv/:id`, `/category/top_series` → `/category/tv_top_rated`, and `/category/trending_series` → `/category/tv_trending`.
- **Search** — debounced navbar typeahead (300ms, minimum 2 characters, movies and TV only, poster required, up to 6 results, `↑`/`↓`/`Enter`/`Escape`, `Ctrl/Cmd+K`) plus a paginated `/search?q=` page backed by TMDB multi-search filtered to movies and TV series. Queries live in the URL; search is intentionally `noindex`.

---

## 2. India-First Taxonomy, Genres & Streaming Guides

### Regional cinema hubs

| Hub | Route | TMDB filter |
|---|---|---|
| Telugu (Tollywood) | `/category/telugu` | `language=te` |
| Hindi (Bollywood) | `/category/hindi` | `language=hi` |
| Tamil (Kollywood) | `/category/tamil` | `language=ta` |
| Malayalam (Mollywood) | `/category/malayalam` | `language=ml` |
| Pan-Indian | `/category/indian` | `hi\|te\|ta\|ml\|kn` |
| Telugu series | `/category/telugu_series` | TV + `language=te` |
| Hindi series | `/category/hindi_series` | TV + `language=hi` |

### Genre hubs

- **19 indexable genre hubs** at `/genre/:slug`: `action`, `adventure`, `animation`, `comedy`, `crime`, `documentary`, `drama`, `family`, `fantasy`, `history`, `horror`, `music`, `mystery`, `romance`, `science-fiction`, `tv-movies`, `thriller`, `war`, `western`.
- `GENRE_OPTIONS` holds 20 entries across 19 unique TMDB IDs because History and Sport share ID 36.
- The legacy `/category/genre?genre=<numericId>` route remains readable; `RouteSEOPolicy` canonicalises known genre IDs to their `/genre/:slug` hub.
- `GenreRoute` renders the hub only for valid slugs; unknown slugs fall through to `NotFound`.

### Streaming discovery

- **Supported regions** — 30 region codes (`US`, `GB`, `CA`, `AU`, `IN`, `DE`, `FR`, `ES`, `IT`, `NL`, `SE`, `PL`, `PT`, `IE`, `BR`, `MX`, `AR`, `JP`, `KR`, `SG`, `MY`, `PH`, `ID`, `TH`, `AE`, `SA`, `TR`, `ZA`, `NG`, `NZ`), shared by `RegionSelector` and the `useRegion` hook.
- **10 indexable region hubs** — `/streaming/us`, `gb`, `ca`, `au`, `in`, `de`, `fr`, `br`, `mx`, `jp`. Each hub carries `hreflang` alternates (`en-us` … `en-jp`) plus `x-default` → `/streaming`.
- **11 platform guides** — Netflix, Prime Video, JioHotstar, ZEE5, SonyLIV, aha, Sun NXT, Apple TV, Lionsgate Play, Hoichoi, and ManoramaMAX.
- **5 best collections** — Telugu movies on Prime Video, Hindi movies on JioHotstar, Tamil movies on Netflix, Malayalam movies on Prime Video, and Hindi movies on Netflix. Each uses TMDB discover filters (`vote_average >= 6`, `vote_count >= 10`, sorted by popularity) with its own FAQ.
- **JioHotstar India-only availability** — JioHotstar is marked `regions: ['IN']`. Outside India, its guide still renders the India catalogue with a clear availability notice rather than dropping the page; static prerender copy names India explicitly.
- **Streaming hub (`/streaming`)** — region-aware provider grid, best collections, "How it works" steps, region chips, "Where the links go" disclaimer, `CollectionPage` + `ItemList` + `BreadcrumbList` schema, and `?region=XX` support.
- **Provider guides (`/streaming/:providerId`)** — Movies/TV tabs, discover fetch for the selected region, load-more pagination capped at 10 pages, provider search link, FAQ accordion + `FAQPage`, collection schema, and `provider_click` / `streaming_link_click` analytics.
- **Any valid two-letter region** — non-hub codes under `/streaming/:code` redirect to `/streaming?region=XX`; only configured region hubs are indexable.

### Releases, OTT & best collections

- **New Movies (`/new-movies`)** — three sections: *In Theaters Now*, *Out Now* (released in the last 45 days), and *Upcoming*, with month/year copy, region selector, and FAQ schema.
- **OTT Releases (`/ott-releases`)** — region-aware *New Movies on OTT This Week* and *New TV Shows on OTT This Week* for the last 30 days, ordered by current popularity, with a platform grid below. Both release pages are linked from the home highlights, footer, and site navigation.
- **Best collections (`/best/:slug`)** — curated language + platform lists, a provider link, FAQ, and collection schema.

> Player note: all language buckets now share the same mirror order (`vidsrcparty → vidlink → vidsrcsu`). Recognition of Indian languages (`isIndianLanguage`) and sports titles only selects the health-memory bucket (`indian` or `global`); it no longer reorders mirrors.

---

## 3. Three-Tab Recommendations

Every detail/watch discovery surface includes a contextual three-tab recommendation engine (`EnhancedRecommendations`):

1. **🎯 Recommended For You** — TMDB recommendations ranked with a genre-affinity score against the current title.
2. **🎬 Similar Titles** — TMDB's similarity graph for the title.
3. **⭐ Top Rated** — high-rated titles in the same genre space.

- **Carousel and grid views** with per-tab item counts and a view toggle.
- **One-tap watchlist toggle** on every recommendation card.
- Cleanly titled sections with an accessible tab interface (`role="tablist"`).

---

## 4. Media Detail & Metadata Hub

### Detail page (`/movie/:id`, `/tv/:id`, legacy `/series/:id`)

- **Cinematic hero** — full-bleed backdrop, poster, original title above the localized title, rating, year, runtime or season/episode counts, genres, synopsis, director, and quick actions (Watch Now, Trailer, watchlist, share).
- **Sticky jump navigation with scroll-spy** — Overview, Where to Watch, Videos, Cast, Crew, Details, Similar, Explore, FAQ, and Reviews (`overview`, `watch-providers`, `videos`, `cast`, `crew`, `details`, `similar`, `explore`, `faq`, `reviews`).
- **At a Glance rail** — status, original language, writers, and studio.
- **Watch Now** — scrolls straight to the in-page stream console (`#cinedb-stream-player`) without leaving the detail page.
- **Trailer modal** — prioritised official YouTube trailers and teasers.
- **Where to Watch** — TMDB/JustWatch provider data for a 12-region shortlist (`US`, `GB`, `IN`, `CA`, `AU`, `DE`, `FR`, `ES`, `IT`, `BR`, `JP`, `KR`) plus the detected region, any valid two-letter code, and a `US` default. Provider columns cover Stream (flatrate/free/ads), Rent, and Buy; entries use direct provider links with a search fallback, a JustWatch attribution link, and `provider_click` analytics with source `details-stream`. If no providers are listed, the panel falls back to the matching `/streaming/<hub>` or `/streaming?region=XX` guide.
- **Cast and crew** — top 12 billed actors by default, expandable, plus director/writer/producer cards linked to `/person/:id`.
- **FAQ** — four generated questions (where to watch, Netflix/Prime availability, cast, about the title) backed by `FAQPage` schema.
- **Entity SEO** — `buildTitleTag` produces `${title}${year ? ` (${year})` : ''} - Cast, Trailer & Where to Watch | CineDB`; the runtime JSON-LD graph includes `Movie` or `TVSeries`, `FAQPage`, and `BreadcrumbList` (Home → `/category/popular` or `/category/tv_popular` → title). The primary entity includes a trailer `VideoObject` when available, a `WatchAction` pointing at `/watch/movie/:id` or `/watch/tv/:id` (desktop and mobile entry points), a free `Offer` in USD, director, up to 12 actors, `AggregateRating`, and TV `numberOfSeasons`/`numberOfEpisodes`.
- **Unreleased guard** — titles with an unreleased status (`Planned`, `In Production`, `Post Production`, `Rumored`, or a future release date) show a **Coming Soon** state and disable playback and theater mode.

---

## 5. Streaming Console & Failover Engine

CineDB uses **three verified mirrors**, chosen for reliability on Indian carrier networks:

| # | Registry ID | Movie URL | TV URL | Parameters / role |
|---|---|---|---|---|
| 1 | `vidsrcparty` | `https://vidsrc.party/embed/movie/{id}` | `/embed/tv/{id}/{s}/{e}` | `?sub=en` (only mirror with a working ISO subtitle parameter); TV adds `autonext=0&nextbutton=0`; the **only** signal-emitting provider |
| 2 | `vidlink` | `https://vidlink.pro/movie/{id}` | `/tv/{id}/{s}/{e}` | `?selectedLanguage=<lowercase English name>`; `dub` is always `false`, so `multiLang` is never sent. Broad catalogue, but observed stalling at "FETCHING DATA" and missing most Indian titles in testing |
| 3 | `vidsrcsu` | `https://vidsrc.su/embed/movie/{id}` | `/embed/tv/{id}/{s}/{e}` | No parameters; last-resort mirror |

Removed mirrors: AutoEmbed, Videasy, VidSrcPM, 2EmbedCC, 2EmbedSkin, and EmbedWave.

### Failure lifecycle

| Mechanism | Behaviour |
|---|---|
| **Reveal / load timer** | `LOAD_TIMEOUT_MS = 4500ms` stops covering the embed. `onLoad` is **not** accepted as a success signal because Chrome fires it on DNS errors and carrier block pages. |
| **Signal-provider preflight** | `vidsrc.party` is revealed unconditionally at 4.5s. A 10s background root-origin preflight (`PARTY_PREFLIGHT_TIMEOUT_MS`) rotates early only on a definitive `unreachable` result; a timeout does not rotate. |
| **Silent-mirror preflight** | VidLink and VidSrc SU run a 5s `no-cors` reachability preflight after the 4.5s reveal point (`PREFLIGHT_TIMEOUT_MS`; 9.5s worst case) and rotate only when the host is unreachable. |
| **Playback watchdog** | Only `vidsrc.party` emits signals (`PLAYER_EVENT`: play, timeupdate, pause, seeked, ended, episodeChange; legacy `PLAYER_PHASE`: searching, starting, playing, ready, failed). Messages are validated against origin `vidsrc.party` and the active media ID, media type, season, and episode. |
| **Timers** | Signal provider: 30s manual hint if no signal (`HINT_DELAY_SIGNAL_PROVIDER_MS`), 60s no-signal backstop auto-rotation, and a 60s silence guard after the provider has spoken but not yet confirmed playback. Silent mirrors never show a timed hint. Window blur pauses watchdog timers while the viewer is engaging with the iframe. |
| **Playback confirmation** | `play`/`seeked`/`playing`/`ready`, or a `timeupdate` carrying a positive position/duration, confirms playback, cancels timers, marks the mirror healthy, and clears per-title failures. `ended` advances to the next TV episode in the app. |
| **Rotation** | `findNextServerIndex` scans untried mirrors with wrap-around. A monotonic `attemptRef` guards against stale preflight results. Late-arriving `original_language` re-routes only if the viewer has not touched the source. |
| **Full retry** | Clears per-title failures and the in-session failed set, then re-resolves the best starting source. |
| **Health memory** | `localStorage` key `cinedb_stream_health_v1` (module-cached) stores last-good mirrors per language bucket (`indian` / `global`), recently failed servers (6h TTL), and per-title failures keyed `movie-<id>` or `tv-<id>-<season>-<episode>` (7d TTL, capped at 300 title keys). `resolveStartIndex` prioritises the last-good bucket, then language order, then all mirrors, while skipping title failures and recently failed hosts. |
| **Total failure** | All mirrors exhausted → error dashboard with retry, popout, and an official TMDB/JustWatch link. The iframe is unmounted entirely while failed to stop zombie connections. |

### Player UI and controls

- **Status language** — `Connecting…`, `Finding Stream…`, `Starting…`, `Stream Online`, `Switching source…`, `No source available`, plus an `Auto-Failover` pill. Mirror/provider names are never shown in the player chrome.
- **Actions** — `Next Server`, `Reload`, and `Popout` (opens the active stream in a new tab to bypass carrier iframe inspection).
- **TV episode navigator** — season dropdown, episode pill grid, Prev/Next episode buttons, and previous/next episode advance on `ended`. Episode counts come from TMDB's series `seasons[]`; an unknown/call-failed season falls back to synthetic counts (50 episodes / 10 seasons) so the picker stays usable, and stale `?s=&e=` values are clamped.
- **TV episode continuity** — `episodeChange` from the embed updates app state and the URL; `ended` advances episodes in the app because `autonext=0` keeps the embed from doing it behind the page's back.
- **Isolation** — iframes use `referrerPolicy="no-referrer"`, `allowFullScreen`, and a restricted `allow` list (accelerometer, autoplay, clipboard-write, encrypted-media, gyroscope, picture-in-picture, fullscreen).
- **Preconnect** — `preconnectStream` warms DNS/TLS for the active mirror origin and the next mirror in rotation.
- **Player layout** — a 16:9 canvas reserves space for the loading overlay, and a bottom hint keeps `Next Server` / `Popout` guidance visible.

---

## 6. Original Audio & English Subtitles

Playback is fixed to the title's original audio with English subtitles requested where the source supports them. There is **no audio/subtitle picker UI** and no persisted language preference (the old pickers and `cinedb_audio_language` / `cinedb_subtitle_language` keys were removed).

- **Original language resolution** — the title's TMDB `original_language` is read from TMDB details and mapped by `src/components/streaming/audioLanguages.js` to the lowercase English language label VidLink expects.
- **VidLink** — movie and TV URLs receive `?selectedLanguage=<lowercase language name>`. Without it, foreign titles can start on VidLink's English dub. `multiLang=true` is intentionally never sent because the app always passes `dub: false`.
- **vidsrc.party** — receives `?sub=en`; it is the only mirror verified with a working subtitle parameter (`?sub=<ISO>`). Its `?audio=` parameter only implements sub/dub and is not used for language routing. TV adds `autonext=0&nextbutton=0`.
- **vidsrc.su** — receives no audio or subtitle parameters.
- **Mirror order** — `DEFAULT_ORDER` and `INDIAN_ORDER` are both `['vidsrcparty', 'vidlink', 'vidsrcsu']`; Indian-language and sports detection affects health buckets only.

> **Honest constraint:** embeds can only expose the tracks their own catalogues contain. CineDB forces the correct starting parameters and routes to the most capable source, but it cannot create a dub or subtitle file that no mirror provides. The in-player CC/⚙ menus remain the final fallback, and the player copy tells viewers original audio + English subtitles stay on.

---

## 7. Watch Experience, History & Sync

### Dedicated watch page (`/watch/:type/:id`, `/watch/:id`)

- **Top bar** — title, Theater Mode, Popout, and Fullscreen. `T` toggles Theater Mode on desktop; `Escape` exits the Theater overlay.
- **Side panel** — poster, rating, year, runtime or season/episode counts, and top cast; tabs for **Overview**, **Cast**, and **Reviews**.
- **Recommendations** — the three-tab recommendation carousel/grid sits alongside the side panel and reviews.
- **Accuracy gate** — verifies the TMDB title and media type before mounting any embed, blocking wrong-title playback and showing a not-found panel for invalid IDs.
- **History logging** — viewing is logged once per title/episode; TV entries use `?s=<season>&e=<episode>` and keep the URL in sync with the player's season/episode state.
- **Runtime metadata** — `CineDBSEOManager.setMovie` / `setTvEpisode` keep title, description, OG image, and canonical pointing at `/movie/:id` or `/tv/:id`, with `robots: noindex, follow` so `/watch/*` never canonicalises to itself.
- **Theater mode** — fullscreen lights-off `TheaterOverlay` with a visible exit control; disabled for unreleased titles.

### Cloud watchlist & history

- **Watchlist** — stored at `users/{uid}/watchlist/{mediaType}_{id}` (for example `movie_550`). Document fields: `id`, `itemId`, `movieId`, `media_type`, `title`, `name`, `poster_path`, `backdrop_path`, `vote_average`, `release_date`, `first_air_date`, `overview`, `addedAt`. Subscribed in real time with `onSnapshot`; every mutation shows toast feedback.
- **Watch history** — stored at `users/{uid}/watchHistory/{type}_{mediaId}` via `setDoc(..., { merge: true })`. Fields: `mediaId`, `title`, `posterPath`, `type`, `timestamp` (server timestamp), and TV `seasonNumber` / `episodeNumber`.
- **Recently Watched** — signed-in users see recent titles on Home with episode badges and one-tap return links to the recorded episode.
- **Access control** — watchlist and history require a verified email, enforced in the UI and in Firestore rules. User profile documents are readable by signed-in users and writable only by their owner.

---

## 8. Accounts, Authentication & Account Deletion

| Capability | Flow |
|---|---|
| **Google OAuth** | One-tap popup sign-in |
| **Facebook Login** | One-tap popup sign-in |
| **Email & password** | Registration and sign-in with client-side validation |
| **Email verification** | Mandatory gate before watchlist, history, and review writes. Unverified accounts stay signed in and are routed to `/verify-email`, where verification is polled automatically and the email can be resent. |
| **Password reset** | Firebase reset email; `/forgot-password` renders the login screen with `initialForgot={true}` |
| **Profile handle editing** | 3–20 characters from `[a-zA-Z0-9_.-]`, saved through Firebase `updateProfile` from a modal editor on Profile |
| **Account deletion** | Profile Danger Zone: re-authenticate with the account password (email/password) or a Google/Facebook popup, type `DELETE` to confirm, purge `users/{uid}/watchlist` and `users/{uid}/watchHistory` in batches of 400, delete the `users/{uid}` document, then delete the Firebase Auth user |

- **Deletion semantics** — posted reviews are shared content and remain online after deletion unless removed by their owner beforehand.
- **Not yet implemented** — self-service data export remains on the roadmap.
- **Auth routes** — `/login`, `/register`, `/forgot-password`, `/verify-email`. Footer is hidden on login, register, verify-email, and forgot-password; `MobileBottomNav` is hidden on login, register, and verify-email.
- **Protected routes** — `/profile` and `/watchlist` require auth and verified email.

---

## 9. Community Reviews & Ratings

- **1–5 star ratings** with a descriptive label per score.
- **One review per user per title** — reviews live at `movies/{movieId}/reviews/{uid}`, so the document ID is the user's UID.
- **Full lifecycle** — create, edit, and delete your own review.
- **Rating distribution** — live bar chart computed from the 1–5 star counts.
- **Likes** — one like per user, stored with `arrayUnion` / `arrayRemove` in `likedBy`.
- **Replies** — threaded replies attached to each review.
- **Rules caveat** — likes and replies call `updateDoc` on the review document as any signed-in user, but Firestore rules allow update/delete only by the verified review owner; non-owner likes and replies currently fail with a permission error.
- **Length limits** — 100-character title and 2,000-character body.
- **Real-time sync** — reviews subscribe through `onSnapshot` and sort client-side, avoiding the need for a Firestore composite index.

**Security rules**

- Reviews are **publicly readable** (`allow read: if true`) by guests and signed-in users alike.
- Creation requires a verified account, `reviewId == request.auth.uid`, and `request.resource.data.userId == request.auth.uid`.
- Update and delete require a verified account whose UID matches `resource.data.userId` (the owner).
- Because likes and replies are stored on the review document, the owner-only update rule also blocks non-owners from liking or replying.
- Everything else in Firestore is denied by default.

---

## 10. UI/UX, Navigation & Mobile Optimization

- **Hand-written CSS** — no UI framework or runtime CSS-in-JS. Token-driven OLED-dark palette with gold (`#fbbf24`) accents on deep black surfaces, subtle gold borders, glassmorphic panels, and restrained shadows.
- **Theme persistence** — `cinedb_theme` in `localStorage`; `ThemeContext` applies `data-theme` to the document root and defaults to dark.
- **Navbar** — typeahead search, Movies/Series category dropdowns, account menu, and mobile menu.
- **Mobile bottom navigation** — Home, Explore (category menu), Search, Watchlist with a count badge, and Profile or Sign In.
- **Footer** — brand + "Powered by TMDB"; Discover column (Home, Popular, Top Rated, Upcoming, Now Playing, New Movies, OTT Releases, Telugu Movies, Hindi Movies, Streaming Guide); Genres column (Action, Comedy, Drama, Horror, Sci-Fi, Romance via `FOOTER_GENRE_IDS = [28, 35, 18, 27, 878, 10749]`); Account column (My Profile, Watchlist, Sign In, Join CineDB); Legal column (Terms of Service, Privacy Policy).
- **Contact page** — redesigned with three channel cards (Email, Portfolio, GitHub), a direct-message form that composes a `mailto:` link, a topic selector, and an FAQ accordion. Constants: `ms.kumar.developer05@gmail.com`, `https://itsmsk.vercel.app/`, `https://github.com/Msumankumar05`.
- **Responsive shelves** — touch scrolling and snap on mobile, hover arrows on desktop.
- **Toast engine** — consistent feedback for auth, watchlist, reviews, player events, and errors.
- **Accessibility** — labelled icon buttons, `role="tablist"` navigation, keyboard-navigable typeahead, and explicit ARIA roles on player/status surfaces.
- **Mobile/PWA metadata only** — `theme-color: #0d0d12` and mobile web-app tags exist, but there is no manifest or service worker yet; the PWA remains a roadmap item.

---

## 11. Programmatic SEO, Prerendering & Performance

### Prerendered HTML shells

`scripts/generate-sitemap.js` runs after every `npm run build` and writes into `dist/`:

- **Static shells** — `new-movies.html`, `ott-releases.html`, `terms.html`, `privacy.html`, `contact.html`, and `streaming.html`.
- **Streaming shells** — 10 region hub pages (`streaming/<lowercase-code>.html`) with filtered provider lists, 11 provider guides (`streaming/<providerId>.html`), and 5 collection pages (`best/<slug>.html`).
- **Genre shells** — 19 `genre/<slug>.html` pages with `FAQPage` + `ItemList` + `BreadcrumbList` + `WebPage` JSON-LD.
- **Category shells** — 16 `category/<id>.html` pages, including `CollectionPage` + `BreadcrumbList`.
- **JSON-LD markers** — releases, streaming/region/provider/collection, genre, and entity shells mark JSON-LD with `data-cinedb-schema="true"` so the runtime manager can replace or remove it; category and legal shells emit unmarked JSON-LD like the baseline `index.html` graph.
- **Entity shells** — with a TMDB key, `movie/<id>.html` and `tv/<id>.html` shells carrying a full entity graph: primary `Movie`/`TVSeries`, `WatchAction` to `/watch/...`, free `Offer` in USD, `AggregateRating`, `FAQPage`, `BreadcrumbList`, and `<noscript>` fallback content; enriched credits add director and cast for priority titles (up to 12 actors in the schema builder).
- **Fallbacks** — `404.html` (noindex, canonical stripped) and `spa.html` (canonical and `og:url` stripped so unprerendered dynamic routes do not inherit the homepage canonical).
- **Safety** — every template edit goes through `replaceOrThrow`, so a changed `index.html` template fails the build instead of silently shipping stale head tags. Static provider shells include 12 movies + 12 TV titles; collection and genre shells include 12 titles each. Static streaming fallbacks use region `US`, while JioHotstar always uses India.

### Runtime SEO

- **`CineDBSEOManager`** — updates title, description (~160-char word-boundary truncation), canonical, `og:url`, robots/googlebot (default `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1` or `noindex, follow`), keywords, OG/Twitter fields, hreflang alternates, and replaces marked JSON-LD (`script[data-cinedb-schema]`). `setMovie` and `setTvEpisode` are always `noindex`; `setPage`, `setCanonical`, `setRobots`, and `reset` cover the rest.
- **`resolveRouteSEOPolicy` (in `RouteSEOPolicy`)** — computes canonical and robots on every navigation. Indexable: `/`, numeric movie/tv/series/person, `/streaming`, 10 region hubs, 11 provider guides, 5 collections, 19 genre hubs, `/new-movies`, `/ott-releases`, 16 configured category hubs, legacy single-genre landings, and legal/contact. Query strings are indexable only for configured categories/releases/genre landings with allowed default params (`page=1`, `sort=popularity.desc`; single `region=XX` on releases; single numeric `genre` plus defaults on legacy landings). `/series/:id` canonicalises to `/tv/:id`, legacy genre routes to their `/genre/:slug`, and everything else is `noindex, follow`.
- **Baseline head** — `index.html` title `Watch Movies & TV Shows Online Free | CineDB`, description/keywords, author Makoju Suman Kumar, rating general, robots/googlebot/bingbot directives, Open Graph (`en_US` + `en_GB`/`hi_IN`/`te_IN`/`ta_IN` alternates), Twitter `@itsmskdev`, canonical `/`, theme color `#0d0d12`, Inter/Outfit fonts, and preconnects for fonts, TMDB image/API, and YouTube thumbnails.
- **Baseline JSON-LD** — one `@graph` with `WebSite` (+ `SearchAction` at `/search?q={search_term_string}`), `Organization` (logo, founder, `sameAs` GitHub repo and portfolio, `publishingPrinciples` terms), and `SiteNavigationElement` (Home, Popular Movies, Trending Series, Top Rated Cinema, Indian Cinema, New Movies, OTT Releases, Streaming Guide).

### Sitemaps and crawl directives

- **Five XML files** — `sitemap_index.xml` (references `sitemap-static.xml`, plus `sitemap-movies.xml` and `sitemap-tvshows.xml` when they have URLs), `sitemap.xml` (combined, kept for compatibility), and the three child files. All five are always written to `dist/`.
- **68 static base URLs** — 6 static (`/`, `/new-movies`, `/ott-releases`, `/terms`, `/privacy`, `/contact`) + 16 categories + 19 genres + 27 streaming (`/streaming`, 10 region hubs, 11 providers, 5 collections).
- **Catalogue data** — 7 TMDB endpoints × 10 pages each with 250ms pauses, deduplicated; priority movie IDs `[1634905, 1395627, 278]`. Movie/TV nodes use priority 0.8, weekly, no `<lastmod>` (TMDB release dates are not page modification dates), and a `w780` poster image (backdrop fallback) with `<image:title>`. The `/streaming` hub and region hubs carry `hreflang` alternates.
- **Production snapshot (Dec 22, 2026)** — combined sitemap had 1,202 URLs: 68 static + 609 movies + 525 TV. Counts are catalog-dependent and refresh on each rebuild. Without a TMDB key, the 68-URL static sitemap and all non-entity shells (releases, legal, streaming/region/provider/collection, genre, category) still generate with empty title lists, but entity shells and entity sitemap entries do not.
- **Robots (`public/robots.txt`)** — allows `/` plus movie, tv, series, person, category, terms, privacy, contact, `cinedb.png`, and all five sitemap files; disallows `/watchlist`, `/profile`, `/login`, `/register`, `/forgot-password`, `/verify-email`, `/watch/`, `/search`, `/spa`, `/spa.html`; points to `https://www.cinedb.xyz/sitemap_index.xml`.
- **Edge headers (`vercel.json`)** — `X-Robots-Tag: noindex, follow` for `/search`, `/search/`, `/watch/*`, auth screens, `/profile`, and `/watchlist`; apex → `www` 308; `cleanUrls`; edge cache headers (assets immutable 1y; `cinedb.png` 1d + 7d SWR; all five sitemap XML files 1h browser/1d edge + 1d stale window with `application/xml; charset=utf-8`).
- **No committed fallback sitemap** — `public/sitemap.xml` was removed; robots and sitemaps rely on generated `dist/` output.

### Performance

- **Route-level code splitting** — every page loads through `React.lazy` + `Suspense`.
- **Stable vendor chunks** — `vendor-react`, `vendor-firebase`, and `vendor-misc` are cached independently from app code.
- **Responsive imagery** — TMDB CDN sizes (`w185`, `w342`, `w500`, `w780`, `w1280`), fixed aspect ratios, and poster-first fallbacks.
- **Resource hints** — font/TMDB preconnects, YouTube-thumbnail DNS prefetch, and dynamic active/next mirror preconnects.
- **Weekly refresh** — `.github/workflows/weekly-seo-rebuild.yml` runs Mondays at 04:00 UTC (plus `workflow_dispatch`) and POSTs the Vercel deploy hook stored in `VERCEL_DEPLOY_HOOK_URL`; if the secret is missing, it exits with a warning instead of failing the run.

---

## 12. API Resilience, Analytics & Deployment

### TMDB access

- **Same-origin proxy by default** — the client calls `/api/tmdb`; Vercel rewrites `/api/tmdb` and `/api/tmdb/:path*` to `https://api.themoviedb.org/3...`. `VITE_TMDB_BASE_URL` can still override the base URL.
- **Automatic endpoint failover** — network errors and 5xx responses switch between the proxy and direct TMDB endpoint with up to two exponential-backoff retries (1s, 2s) per attempt. `404` responses are never retried or switched to another transport.
- **Timeouts** — 8s per API attempt; sitemap script fetches use 20s, three attempts, and a custom DNS-resolving HTTPS agent.
- **Local DNS hardening** — both the Vite dev proxy and `generate-sitemap.js` resolve through Google/Cloudflare DNS (`8.8.8.8`, `1.1.1.1`) to bypass Indian ISP DNS poisoning of `api.themoviedb.org`.
- **CORS on the API path** — `/api/tmdb/:path*` sends `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Methods: GET, OPTIONS`.

### Analytics

- `@vercel/analytics` is initialised with `inject()` in `src/main.jsx` before React mounts, capturing first page views.
- `src/utils/analytics.js` wraps `track` with `trackEvent(name, props)`, `trackProviderClick(provider, title, source)` → `provider_click`, and `trackStreamingLink(providerId, tab, source)` → `streaming_link_click`. Analytics failures are swallowed so playback never breaks.
- This is first-party, cookieless product analytics — not page views only, and no advertising or data-broker scripts are present.

### Deployment & configuration

- **Vercel** — deploys from `main`; edge config covers apex 308, legacy 301s, TMDB proxy rewrites, `cleanUrls`, explicit SPA rewrites to `/spa`, cache/noindex headers, and CORS for the proxy path.
- **Build** — `npm run build` runs `vite build && node scripts/generate-sitemap.js`; `npm run dev` runs the Vite dev server with the DNS-hardened TMDB proxy; `npm run preview` serves the production build locally. There are no lint or test scripts configured.
- **Stack versions** — React `^18.2.0`, React DOM `^18.2.0`, Vite `^5.0.8`, React Router DOM `^6.30.3`, Axios `^1.13.5`, Firebase `^12.10.0`, `@vercel/analytics` `^2.0.1`, and `date-fns` `^4.1.0`.
- **Alternate hosting** — `firebase.json` points at `dist` with rewrites/headers as an alternate static hosting config; Vercel is the production config.
- **Environment** — `.env.example` documents `VITE_TMDB_API_KEY`, `VITE_TMDB_BASE_URL` (defaults to the `/api/tmdb` proxy when unset; the example file shows the direct URL for development), `VITE_TMDB_IMAGE_BASE_URL`, and the six Firebase web config values.

---

<div align="center">
  <p><strong>CineDB Feature Documentation © 2026 Makoju Suman Kumar</strong></p>
</div>
