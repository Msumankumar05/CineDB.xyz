# 🎯 CineDB — Programmatic SEO & Search Engineering Strategy

> **Author:** Makoju Suman Kumar  
> **Domain:** [https://www.cinedb.xyz](https://www.cinedb.xyz)  
> **Technical Stack:** Vite + React SPA, build-time HTML prerendering, runtime head injection, Vercel edge routing

---

## 📑 Strategy Overview

Single-Page Applications usually lose search visibility because the first HTML response contains no page-specific content. CineDB solves this with a **two-layer SEO architecture**:

1. **Build-time prerendering** writes real HTML shells for entities, categories, genre hubs, streaming/region/provider guides, best collections, releases, legal pages, 404, and the SPA fallback — titles, descriptions, canonicals, `hreflang`, Open Graph, Twitter, and JSON-LD are present before JavaScript runs.
2. **Runtime head management** (`CineDBSEOManager` + `RouteSEOPolicy`) keeps metadata and canonical/robots policy correct during client-side navigation, and swaps in richer entity graphs after hydration.

```mermaid
graph LR
    Crawler[Search Crawler / Social Bot] --> Edge[Vercel Edge]
    Edge -->|prerendered route| Shell[Prerendered HTML shell]
    Edge -->|unprerendered app route| SPA[spa.html fallback]
    Edge -->|404| NF[404.html noindex]
    Shell --> Meta[Title · Description · Canonical · hreflang · OG · Twitter · JSON-LD]
    Shell --> JS[React boot]
    SPA --> JS
    JS --> Policy[RouteSEOPolicy]
    JS --> Manager[CineDBSEOManager]
    Manager --> Runtime[Runtime meta + richer JSON-LD]
    Build[Vite build + generate-sitemap.js] --> Shell
    Build --> SPA
    Build --> NF
    Build --> Sitemaps[5 sitemap XML files]
    Weekly[GitHub Action — Mon 04:00 UTC] --> Hook[Vercel deploy hook] --> Build
```

This gives CineDB four wins:

- **Crawlable entity and hub pages** without operating an SSR server.
- **Rich link previews** on WhatsApp, X, Telegram, Discord, and Slack.
- **No metadata drift** between static and hydrated shells, because runtime injection replaces (or removes) marked prerendered JSON-LD and replaces `hreflang` alternates; unmarked baseline and category/legal shell JSON-LD remain untouched by the manager.
- **Query-facet consolidation** — pagination, sort, and filter URLs canonicalise away from hub pages or become `noindex`, keeping crawl equity on the indexable targets.

---

## 1. Document Head & Primary Metadata

### Baseline head (`index.html`)

Every route inherits a complete baseline:

- **Title:** `Watch Movies & TV Shows Online Free | CineDB`
- **Description:** `Watch movies and TV shows online free on CineDB — trending films worldwide, web series, trailers, cast details, ratings and your watchlist.`
- **Keywords:** watch movies online, tv shows online, new movies, ott releases, movie trailers, where to watch, cast, ratings, streaming guide, cinedb
- **Author / rating:** `Makoju Suman Kumar`; `rating: general`
- **Robots / Googlebot / Bingbot:** `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1`
- **Canonical:** `https://www.cinedb.xyz/`
- **Open Graph:** `og:site_name` CineDB, `og:type` website, URL and title/description, image `https://www.cinedb.xyz/cinedb.png` (`og:image:secure_url`, type `image/png`, `512×512`, alt `CineDB Cinematic Universe Logo`), `og:locale` `en_US` with alternates `en_GB`, `hi_IN`, `te_IN`, `ta_IN`
- **Twitter / X:** `summary_large_image`, `@itsmskdev` (site + creator), title, description, image, image alt
- **Mobile / PWA metadata:** theme color `#0d0d12`, `color-scheme: dark light`, `mobile-web-app-capable`, Apple web-app meta, `application-name: CineDB`, `apple-touch-icon: /cinedb.png`. There is **no manifest or service worker** — PWA installability remains on the roadmap.
- **Resource hints:** preconnect to `fonts.googleapis.com`, `fonts.gstatic.com`, `image.tmdb.org`, `api.themoviedb.org`; DNS prefetch for `image.tmdb.org`, `api.themoviedb.org`, and `img.youtube.com`; Google Fonts (Inter + Outfit) stylesheet with `display=swap`

### Structured data in the baseline

`index.html` ships one unmarked `@graph` that is safe on every page:

- **`WebSite`** (`@id` `#website`) — `alternateName` array (`CineDB`, `CineDB Streaming`, `CineDB Movies`, `CineDB XYZ`), `inLanguage: en-US`, and a `SearchAction` targeting `https://www.cinedb.xyz/search?q={search_term_string}`
- **`Organization`** (`@id` `#organization`) — 512×512 logo, founder `Makoju Suman Kumar` linked to the portfolio, `sameAs` GitHub repository + portfolio, `publishingPrinciples` → `/terms`
- **`SiteNavigationElement`** (`@id` `#navigation`) — eight `WebPage` entries: Home, Popular Movies (`/category/popular`), Trending Series (`/category/tv_popular`), Top Rated Cinema (`/category/top_rated`), Indian Cinema (`/category/indian`), New Movies (`/new-movies`), OTT Releases (`/ott-releases`), Streaming Guide (`/streaming`)

Because this graph is global, it does not need re-injection at runtime. Page-specific JSON-LD is written separately to a marked `script[data-cinedb-schema="true"]` node managed by `CineDBSEOManager`.

### Runtime head manager (`src/utils/seo.js`)

| Method | Used on | Canonical | Robots |
|---|---|---|---|
| `setMovie(movie)` | `/watch/movie/:id` | `/movie/:id` | `noindex, follow` |
| `setTvEpisode(series, season, episode)` | `/watch/tv/:id` | `/tv/:id` | `noindex, follow` |
| `setPage({...})` | Home, detail entities, categories, genres, streaming, releases, person, legal, search | Route-appropriate | Explicit or default full directive |
| `setCanonical(path)` | `RouteSEOPolicy` | Route policy canonical | — |
| `setRobots(content)` | `RouteSEOPolicy` | — | Meta robots + googlebot |
| `reset()` | Unmount | `/` | Restores baseline metadata |

**Implementation details**

- Tags are updated in place with `getOrCreateMeta`, so repeated navigation cannot duplicate meta tags.
- Descriptions are truncated to roughly 160 characters on a word boundary.
- Canonical targets always point at indexable entity or hub pages, never at `/watch/*`.
- OG/Twitter/normal images use the `w780` TMDB image where available, falling back to the baseline `cinedb.png` logo.
- `setPage` accepts `alternates`; `updateAlternateLinks` removes every `link[data-cinedb-alternate="true"]` node before writing the new `hreflang` set.
- Page-level JSON-LD lives in a marked `script[data-cinedb-schema="true"]` node; if a page calls `setPage` without `structuredData`, any marked prerendered schema is removed rather than left stale. Prerendered category and legal shells emit unmarked JSON-LD, so those static scripts are not replaced or removed by the manager.
- Default `applyTags` robots is `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1`; `RouteSEOPolicy` applies `index, follow` or `noindex, follow` for the active route.

---

## 2. Structured Data (JSON-LD)

### A. WebSite + Sitelinks Searchbox

The baseline `WebSite` advertises the search endpoint:

```json
{
  "@type": "WebSite",
  "@id": "https://www.cinedb.xyz/#website",
  "url": "https://www.cinedb.xyz/",
  "name": "CineDB",
  "alternateName": ["CineDB", "CineDB Streaming", "CineDB Movies", "CineDB XYZ"],
  "potentialAction": {
    "@type": "SearchAction",
    "target": {
      "@type": "EntryPoint",
      "urlTemplate": "https://www.cinedb.xyz/search?q={search_term_string}"
    },
    "query-input": "required name=search_term_string"
  }
}
```

### B. Movie entities (`MovieDetails.jsx`)

Runtime page metadata and JSON-LD are generated from `buildTitleTag`, `buildEntityFaq`, and the TMDB detail response:

- **Title tag:** `${title}${year ? ` (${year})` : ''} - Cast, Trailer & Where to Watch | CineDB`
- **`Movie`** (primary type) — name, URL, image, description, release date, genres, runtime when available, and `AggregateRating` from TMDB vote average/count
- **Trailer `VideoObject`** — added as a `trailer` when a trailer exists, making the page eligible for video-rich results
- **`WatchAction`** — target `/watch/movie/:id` with Desktop and Mobile web entry points
- **`Offer`** — free playback, `price: 0`, `priceCurrency: USD`, availability InStock
- **People** — director and up to 12 billed actors, each linked to `/person/:id`
- **`FAQPage`** — four generated questions: where to watch, Netflix/Prime availability, cast, and about the title
- **`BreadcrumbList`** — Home → `/category/popular` → title

### C. TV entities (`MovieDetails.jsx` / `/tv/:id`)

TV pages emit the same graph shape with `TVSeries` as the primary type, including:

- `numberOfSeasons` and `numberOfEpisodes`
- `WatchAction` targeting `/watch/tv/:id`
- Series-level ratings, genres, trailer, FAQ, and a breadcrumb Home → `/category/tv_popular` → title

### D. Person pages (`ActorDetails.jsx`)

- **Title:** `${name} - Biography, Movies, Filmography & Photos | CineDB`
- **`Person`** fields: name, image (TMDB profile `w500`), biography excerpt, `jobTitle` (known-for department), `birthDate`, `deathDate`, `birthPlace`, and IMDb `sameAs` when available
- **`BreadcrumbList`** — Home → People → person
- Twitter labels surface known-for department and credit count

### E. Category and genre pages

- **Category shells (`dist/category/<id>.html`, 16 files):** unmarked static `CollectionPage` + `BreadcrumbList` (Home → category hub).
- **Genre shells (`dist/genre/<slug>.html`, 19 files):** marked `@graph` with `WebPage`, `ItemList` of catalog-derived titles, `FAQPage` from the hub definition, and `BreadcrumbList`.
- **Legal shells (`dist/terms.html`, `privacy.html`, `contact.html`):** unmarked static `WebPage` + `BreadcrumbList`.
- **Schema markers:** releases, streaming/region/provider/collection, genre, and entity shells mark their JSON-LD with `data-cinedb-schema="true"`; category and legal shells do not.
- **Runtime (`Category.jsx`):** builds a richer `CollectionPage` with an `ItemList` of the top 15 results, adds `FAQPage` on genre hubs, and emits a three-level `BreadcrumbList` (Home → category root → current listing).

### F. Streaming, provider, collection, and release pages

- **Streaming hub / region hubs:** static shells and runtime graphs use `WebPage`/`CollectionPage`, an `ItemList` of tracked or region-filtered platforms, and `BreadcrumbList`. Region-aware pages also carry `hreflang` alternates.
- **Provider guides:** static shell lists fetched titles; runtime adds `CollectionPage`, an `ItemList` of up to 20 current titles, the provider `FAQPage`, and a three-level `BreadcrumbList` (Home → Streaming → provider).
- **Best collections:** runtime graph includes `CollectionPage`, an `ItemList` of up to 20 titles, `FAQPage` from the collection definition, and a four-level breadcrumb (Home → Streaming → provider → collection).
- **Releases (`/new-movies`, `/ott-releases`):** static shells include title lists and FAQ; runtime adds `CollectionPage`, an `ItemList` of up to 30 titles, the release `FAQPage`, and `BreadcrumbList` (Home → OTT Releases or New Movies).
- **Prerendered entity shells:** `movie/<id>.html` and `tv/<id>.html` carry a marked graph with primary type, URLs, genres, image, release date, `WatchAction`, free `Offer` (USD), `AggregateRating` when rated, `FAQPage`, and `BreadcrumbList`, plus `<noscript>` fallback content. Priority titles enriched with credits add director and cast (the graph builder supports up to 12 actors; the shell populates from fetched credits).

---

## 3. Social Graph Protocol (Open Graph & Twitter Cards)

Every prerendered shell and runtime navigation writes absolute, platform-safe values:

| Property | Content format | Example |
|---|---|---|
| `og:title` | Entity title tag, or conceptual page title | `Fight Club (1999) - Cast, Trailer & Where to Watch \| CineDB` |
| `og:description` | Synopsis capped at ~160 characters | Plot summary + genre hints |
| `og:image` | TMDB `w780` backdrop, poster fallback; baseline `cinedb.png` elsewhere | `https://image.tmdb.org/t/p/w780/...jpg` |
| `og:image:alt` | Descriptive entity label | `Fight Club - CineDB` |
| `og:type` | `video.movie`, `video.tv_show`, or `website` | `video.movie` |
| `og:url` | Canonical URL | `https://www.cinedb.xyz/movie/550` |
| `og:locale` | `en_US` plus alternates `en_GB`, `hi_IN`, `te_IN`, `ta_IN` | Baseline head |
| `twitter:card` | `summary_large_image` | Large image card |
| `twitter:site` / `twitter:creator` | `@itsmskdev` | Attribution |
| `twitter:label1` / `data1` | Page-specific stat | Rating, Duration, Platform, Region, etc. |
| `twitter:label2` / `data2` | Page-specific stat | Runtime, Language, Region, etc. |

Entity shells replace title, description, OG/Twitter title and description, `og:url`, canonical, and image (the baseline `og:image:type`/width/height tags are removed when a TMDB image replaces the logo). On entity routes, title, description, image, and social tags are rewritten from TMDB data at runtime, and marked JSON-LD is swapped for the richer credit-aware graph.

**Why this matters:** messaging apps do not execute JavaScript. Without prerendered shells, a shared CineDB link would show the generic site title and logo. With shells, previews show the title, year, synopsis, and artwork.

---

## 4. Build-Time Prerendering Pipeline

`scripts/generate-sitemap.js` runs after `vite build` through `npm run build` and writes both sitemaps and HTML shells into `dist/`.

### Inputs

- `VITE_TMDB_API_KEY` from `process.env` or the project `.env`
- `dist/index.html` as the shell template (referenced by exact placeholders through `replaceOrThrow`, which fails the build if a template marker is missing)

### Catalogue fetch

- **With a key:** 7 endpoints × 10 pages (`PAGES_PER_ENDPOINT = 10`) with a 250ms pause between endpoints:
  - Movies: `/trending/movie/week`, `/movie/popular`, `/movie/top_rated`, `/movie/upcoming`
  - TV: `/trending/tv/week`, `/tv/popular`, `/tv/top_rated`
- Deduplicated by TMDB ID; priority movie IDs `[1634905, 1395627, 278]` are fetched with `append_to_response=credits` and prepended (priority TV list is currently empty).
- Requests resolve through Google/Cloudflare DNS (`8.8.8.8`, `1.1.1.1`) with a 20s timeout and up to three attempts per request. Partial page failures are tolerated.
- Static streaming lists fetch 12 movies + 12 TV titles per provider, 12 items per collection, and 12 per genre for prerendered shells.
- Without a key, the build warns and still generates the static sitemap and all non-entity shells (releases, legal, streaming/region/provider/collection, genre, category) with empty title lists; entity shells and entity sitemap entries are skipped.

### Outputs

| Output | Content |
|---|---|
| `dist/sitemap_index.xml` | Index of `sitemap-static.xml` + `sitemap-movies.xml` / `sitemap-tvshows.xml` when those have URLs; `<lastmod>` = build date |
| `dist/sitemap.xml` | Combined sitemap for backward compatibility |
| `dist/sitemap-static.xml` | 68 base URLs: 6 static + 16 categories + 19 genres + 27 streaming |
| `dist/sitemap-movies.xml` / `dist/sitemap-tvshows.xml` | Entity URLs with image extensions; always written even when empty |
| `dist/{new-movies,ott-releases,terms,privacy,contact,streaming}.html` | Static page shells |
| `dist/streaming/<code>.html` × 10 | Region hubs with filtered provider lists and `hreflang` alternates |
| `dist/streaming/<providerId>.html` × 11 | Provider guide shells (JioHotstar copy names India) |
| `dist/best/<slug>.html` × 5 | Best-collection shells with FAQ + item list |
| `dist/genre/<slug>.html` × 19 | Genre hub shells with FAQPage + ItemList + BreadcrumbList + WebPage |
| `dist/category/<id>.html` × 16 | Category shells with CollectionPage + BreadcrumbList |
| `dist/movie/<id>.html`, `dist/tv/<id>.html` | Entity shells (requires TMDB key and fetched titles) |
| `dist/404.html` | Generated from the template with `noindex, follow` and canonical removed |
| `dist/spa.html` | Template with canonical and `og:url` removed so unprerendered dynamic routes do not inherit the homepage canonical |

Static streaming shells default to region `US`; JioHotstar always resolves to India.

### Serving contract

`vercel.json` enables `"cleanUrls": true`, so a request for `/movie/550` maps to the static `movie/550.html` **before** the SPA rewrite applies. Unprerendered app routes (for example `/person/:id`, non-sitemap entity IDs, dynamic `/streaming/:provider` values, auth/profile pages) rewrite to `/spa`, handled by `spa.html`; React's `RouteSEOPolicy` and `CineDBSEOManager` then supply the route's real canonical/robots/metadata. Unmatched paths serve `404.html`.

### Why output goes to `dist/`

`vite build` copies `public/` into `dist/` before `generate-sitemap.js` runs. Writing generated files directly to `dist/` guarantees Vercel deploys the fresh output. The former `public/sitemap.xml` fallback has been removed entirely; all sitemap output is generated into `dist/`.

---

## 5. Sitemap Strategy

### File graph

`sitemap_index.xml` lists:

- `sitemap-static.xml` (always)
- `sitemap-movies.xml` (when the movie node list is non-empty)
- `sitemap-tvshows.xml` (when the TV node list is non-empty)

All five XML files (`sitemap_index.xml`, `sitemap.xml`, `sitemap-static.xml`, `sitemap-movies.xml`, `sitemap-tvshows.xml`) are written on every build. `public/robots.txt` points to the index, not the combined file.

### URL composition

| Class | Count | Priority | Changefreq | `<lastmod>` |
|---|---|---|---|---|
| Homepage | 1 | 1.0 | daily | omitted |
| New Movies | 1 | 0.9 | daily | build date |
| OTT Releases | 1 | 0.9 | daily | build date |
| Legal / contact | 3 | 0.7 | monthly | omitted |
| Category hubs | 16 | 0.85 | daily | omitted |
| Genre hubs | 19 | 0.75 | weekly | build date |
| Streaming hub (`/streaming`) | 1 | 0.85 | daily | build date + alternates |
| Region hubs | 10 | 0.8 | daily | build date + alternates |
| Provider guides | 11 | 0.75 | daily | build date |
| Best collections | 5 | 0.8 | daily | build date |
| Movie entities | catalog-dependent | 0.8 | weekly | omitted |
| TV entities | catalog-dependent | 0.8 | weekly | omitted |

**Static subtotal:** 68 base URLs — 6 static + 16 category + 19 genre + 27 streaming (1 hub + 10 region hubs + 11 providers + 5 collections).

**Production snapshot (December 22, 2026):** combined sitemap contained **1,202 URLs** — 68 static + 609 movies + 525 TV. Counts are catalogue-dependent and change with every rebuild; the 68 base URLs are the only deterministic number.

### Image extensions

Entity URLs include Google Image sitemap tags:

```xml
<image:image>
  <image:loc>https://image.tmdb.org/t/p/w780/poster.jpg</image:loc>
  <image:title>Fight Club</image:title>
</image:image>
```

The image is the `w780` poster path, falling back to the backdrop when no poster exists. Movie/TV `<lastmod>` is intentionally omitted because TMDB release dates are not page modification dates (and future releases would produce impossible values). Entity `<changefreq>` is `weekly`.

### Freshness

- `sitemap_index.xml` child entries use the build date.
- Static routes with build-date `<lastmod>`: `/new-movies`, `/ott-releases`, all 19 genres, and every streaming URL (hub, region hubs, providers, collections). The homepage and category hubs omit `<lastmod>`; legal pages omit it as well.
- Sitemaps regenerate on every production build. `.github/workflows/weekly-seo-rebuild.yml` triggers a rebuild every Monday at 04:00 UTC via `secrets.VERCEL_DEPLOY_HOOK_URL` (skips with a warning if the secret is unset), so catalogue windows refresh without manual edits.

---

## 6. Crawl Budget & Index Directives

### `robots.txt` (`public/robots.txt`)

```
User-agent: *
Allow: /
Allow: /movie/
Allow: /tv/
Allow: /series/
Allow: /person/
Allow: /category/
Allow: /terms
Allow: /privacy
Allow: /contact
Allow: /cinedb.png
Allow: /sitemap.xml
Allow: /sitemap_index.xml
Allow: /sitemap-movies.xml
Allow: /sitemap-tvshows.xml
Allow: /sitemap-static.xml

Disallow: /watchlist
Disallow: /profile
Disallow: /login
Disallow: /register
Disallow: /forgot-password
Disallow: /verify-email
Disallow: /watch/
Disallow: /search
Disallow: /spa
Disallow: /spa.html

Sitemap: https://www.cinedb.xyz/sitemap_index.xml
```

### HTTP headers (`vercel.json`)

`X-Robots-Tag: noindex, follow` is sent for:

- `/search` and `/search/`
- `/watch/:path*`
- `/login`, `/register`, `/forgot-password`, `/verify-email`
- `/profile`, `/watchlist`

Static assets: `Cache-Control: public, max-age=31536000, immutable`; `/cinedb.png`: 1 day + 7-day stale window; all five sitemap XML files: `public, max-age=3600, s-maxage=86400, stale-while-revalidate=86400` with `application/xml; charset=utf-8`.

### Canonical hierarchy

| Request | Canonical / target | Index |
|---|---|---|
| `/movie/550` | `/movie/550` | ✅ |
| `/tv/1399` | `/tv/1399` | ✅ |
| `/series/1399` | edge 301 → `/tv/1399` | ✅ via `/tv/1399` |
| `/watch/movie/550` | metadata canonical `/movie/550` | ❌ `noindex` |
| `/watch/tv/1399?s=1&e=1` | metadata canonical `/tv/1399` | ❌ `noindex` |
| `/person/287` | `/person/287` | ✅ |
| `/category/popular` | `/category/popular` | ✅ |
| `/category/popular?page=2` | canonical `/category/popular` | ❌ `noindex` |
| `/category/popular?sort=popularity.desc&page=1` | `/category/popular` | ✅ (default params) |
| `/category/genre?genre=28` | `/genre/action` | ✅ (known hub) |
| `/category/genre?genre=36` | `/genre/history` | ✅ (single numeric genre) |
| `/genre/action` | `/genre/action` | ✅ |
| `/genre/action?page=2` | canonical `/genre/action` | ❌ `noindex` |
| `/streaming` | `/streaming` | ✅ |
| `/streaming/in` | `/streaming/in` + `hreflang` set | ✅ |
| `/streaming/netflix` | `/streaming/netflix` | ✅ |
| `/streaming/xx` (non-hub region) | redirect → `/streaming?region=XX` | ❌ `noindex` |
| `/streaming?region=IN` | `/streaming` | ❌ `noindex` |
| `/best/telugu-movies-on-prime-video` | self | ✅ |
| `/new-movies`, `/ott-releases` | self | ✅ |
| `/new-movies?region=IN` | `/new-movies` | ✅ (single 2-letter region allowed) |
| `/search?q=rrr` | — | ❌ `noindex` + disallowed |
| `/profile`, `/watchlist`, auth screens | — | ❌ `noindex` + disallowed |
| `/spa`, `/spa.html` | — | ❌ disallowed |
| Unknown category/genre/streaming/best slug | — | ❌ `noindex, follow` (or 404) |
| `/spa` fallback for unprerendered route | set by `RouteSEOPolicy` after boot | Route-dependent |

### Route-level index policy (`resolveRouteSEOPolicy`)

`RouteSEOPolicy` in `App.jsx` evaluates every navigation:

- **Indexable base paths:** `/`, numeric `/movie/:id`, `/tv/:id`, `/series/:id`, `/person/:id`, `/streaming`, the 10 region hubs, the 11 provider guides, the 5 configured `/best/:slug` collections, the 19 genre hubs, `/new-movies`, `/ott-releases`, the 16 configured category hubs, legacy `/category/genre?genre=<single numeric id>`, and `/terms`, `/privacy`, `/contact`.
- **Configured categories:** the 16 feeds = 9 movie hubs + 7 TV hubs. `sports` powers a home feed but is **not** in `INDEXABLE_CATEGORIES`; arbitrary category names are not indexable.
- **Query strings allowed:** configured categories with only default listing params (`page=1`, `sort=popularity.desc`); legacy genre landings with exactly one numeric `genre` plus defaults; genre hubs with defaults; release pages with a single two-letter `region` query parameter. Any other query string is `noindex, follow`.
- **Everything else:** `noindex, follow`.

### Host consolidation & redirects

- `cinedb.xyz/*` returns a **308** redirect to `https://www.cinedb.xyz/:path*`, so canonicals, sitemap `<loc>` values, `hreflang`, and Open Graph URLs all share one hostname.
- Legacy 301 redirects preserve equity: `/series/:id` → `/tv/:id`, `/category/top_series` → `/category/tv_top_rated`, `/category/trending_series` → `/category/tv_trending`.

---

## 7. Verification & Monitoring

- **Google Search Console** — submit `https://www.cinedb.xyz/sitemap_index.xml`, monitor entity/hub coverage, and validate every structural change.
- **Rich Results Test / Schema Validator** — test representative URLs covering `Movie`, `TVSeries`, `Person`, `CollectionPage`, `FAQPage`, `ItemList`, `BreadcrumbList`, `VideoObject`, and `Offer`.
- **Link preview checks** — verify a movie URL in WhatsApp, X, and Telegram after deployment to confirm the prerendered shell is being served.
- **Sitemap smoke test** — in production, confirm:
  - `/sitemap_index.xml` lists `sitemap-static.xml`, `sitemap-movies.xml`, and `sitemap-tvshows.xml`.
  - `/sitemap-static.xml` contains exactly 68 `<url>` entries.
  - `/sitemap.xml` reflects the current catalogue window (1,202 URLs at the Dec 22, 2026 snapshot; counts vary).
  - `/robots.txt` points to `sitemap_index.xml` and includes the `/spa`, `/spa.html`, and `/search` disallows.
- **Header/canonical checks** — confirm `X-Robots-Tag: noindex, follow` on `/search`, `/watch/*`, auth, `/profile`, and `/watchlist`; confirm 301/308 redirects; confirm `hreflang` alternates on `/streaming` and the 10 region hubs.
- **Vercel Analytics** — monitor first-party page-view trends and custom `provider_click` / `streaming_link_click` events; no behavioural profiling.
- **Build logs** — watch for `[sitemap] TMDB API key not set` warnings, partial-fetch warnings, and `replaceOrThrow` failures (which abort the build on template drift).
- **Weekly workflow runs** — verify the Monday 04:00 UTC rebuild succeeds and that `VERCEL_DEPLOY_HOOK_URL` is configured (a missing secret logs a warning and skips).

---

## 8. Known Constraints

1. **No SSR for every route.** Prerendered shells exist for static, category, genre, streaming/region/provider, collection, release, legal, and error routes, plus entity routes when a TMDB key fetched titles. Home, entity pages outside the fetched window, person pages, search, and watch routes rely on baseline head + runtime injection.
2. **Entity prerendering requires a TMDB key at build time.** Without it, the static sitemap (68 URLs) and all non-entity shells (releases, legal, streaming/region/provider/collection, genre, category) still generate with empty title lists, but movie/TV entity shells and entity sitemap entries do not.
3. **Sitemaps are catalogue snapshots, not the full TMDB database.** They cover trending/popular/top-rated/upcoming windows plus the three priority movie IDs; long-tail titles remain crawlable through internal links and metadata hydration.
4. **Third-party embeds stay `noindex`.** `/watch/*` is both disallowed and noindexed; its runtime canonical points at the entity page, never itself.
5. **Reviews are publicly readable but not part of the crawlable prerendered surface.** Firestore rules allow public review reads; reviews are client-rendered and are not emitted as review structured data, so review content is not part of the crawlable HTML.
6. **Static metadata can lag a title edit** until the next build; runtime injection corrects metadata for users and JavaScript-capable crawlers immediately. Marked prerendered JSON-LD is replaced or removed by the runtime manager; unmarked category and legal shell graphs remain untouched.
7. **Region coverage is intentionally asymmetric.** 30 regions are supported in the UI, but only 10 region hubs are indexable and carry `hreflang`; `?region=XX` stream hub views and non-hub region codes are `noindex`. JioHotstar is India-only and its prerendered copy reflects that.
8. **The 68-URL static count is the only fixed figure.** Movie/TV counts are catalog-dependent; use the production snapshot only as a reference, not a guarantee.
9. **No committed sitemap fallback.** `public/sitemap.xml` was removed; generated `dist/` files are required for deployment.
10. **Weekly rebuild depends on one secret.** If `VERCEL_DEPLOY_HOOK_URL` is missing or revoked, the scheduled workflow skips and catalogue freshness falls back to normal deployments.

---

<div align="center">
  <p><strong>CineDB SEO Engineering Strategy © 2026 Makoju Suman Kumar</strong></p>
</div>
