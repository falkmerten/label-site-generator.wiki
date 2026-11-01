# Templates and Modules

## Template Directory Structure

Templates are organized by site mode and shared partials:

```
templates/
  label/          # Label mode (multi-artist roster)
  artist/         # Artist mode (single band website)
  shared/         # Partials reused across both modes
  themes/         # CSS theme files
  {custom}/       # Optional custom template folder (site.template)
```

The renderer resolves templates from the custom template folder (if `site.template` is set), then the active mode directory, then `shared/`. See [[Template Blueprint]].

## Label Mode Templates (`templates/label/`)

| Template | Used for |
|---|---|
| `base.njk` | Shared layout: hero, sticky nav, footer |
| `index.njk` | Homepage: artists, latest releases, news, events, about |
| `artist.njk` | Artist page: hero photo, bio, gallery, events, streaming links, discography |
| `album.njk` | Album page: hero artwork, player, streaming links, physical release, videos |
| `releases.njk` | Full releases listing |
| `page.njk` | Static pages (Imprint, Contact, custom pages) |
| `news-list.njk` | News listing page with pagination |
| `news-article.njk` | Individual news article page |

## Artist Mode Templates (`templates/artist/`)

| Template | Used for |
|---|---|
| `base.njk` | Shared layout: hero, nav, footer (single-artist branding) |
| `index.njk` | Homepage: bio hero + discography + shows |
| `album.njk` | Album page at `/releases/{slug}/` |
| `releases.njk` | Full discography listing |
| `page.njk` | Static pages |
| `news-list.njk` | News listing page |
| `news-article.njk` | Individual news article page |

## Shared Partials (`templates/shared/`)

| Partial | Description |
|---|---|
| `release-card.njk` | Album/release card component (grid item) |
| `artist-card.njk` | Artist card component (grid item) |
| `event-row.njk` | Single event row (date, venue, city, tickets) |
| `streaming-links.njk` | Streaming platform link list |
| `physical-release.njk` | Physical formats + buy links section |
| `newsletter-form.njk` | Newsletter signup form (all providers) |
| `nav-mobile.njk` | Mobile hamburger navigation |

## Theme Files (`templates/themes/`)

| File | Description |
|---|---|
| `standard.css` | Light theme (warm neutrals, default) |
| `dark.css` | Dark theme (dark background, gold accents) |
| `bandcamp.css` | Base CSS for bandcamp theme (colors overridden at runtime from Bandcamp page) |

Theme selection via `site.theme` in `config.json`. The `bandcamp` theme uses `standard.css` as base and appends CSS custom property overrides derived from your Bandcamp page colors.

## Source Modules

| Module | Description |
|---|---|
| `generate.js` | CLI entry point: flags, deploy, command routing |
| `src/cli.js` | v5 flag parsing (`--yes`, `--theme`, `--migrate`, service filters) |
| `src/generator.js` | Top-level pipeline: onboarding → scrape/cache → merge → render → assets → summary |
| `src/configLoader.js` | Loads `config.json` (with legacy fallbacks) |
| `src/configGenerator.js` | Writes `config.json` on first run |
| `src/configSchema.js` / `src/configValidator.js` | `config.json` schema and validation |
| `src/migrator.js` | v4 → v5 config migration (`--migrate`) |
| `src/archive.js` | Internet Archive source (primary / secondary / archive modes) |
| `src/scraper.js` | Orchestrates Bandcamp scraping for the full roster |
| `src/bandcamp.js` | Bandcamp HTML scraper |
| `src/bandcampApi.js` | Bandcamp OAuth2 API client |
| `src/enricher.js` | Enrichment pipeline orchestrator (Spotify/Last.fm/Discogs) |
| `src/lastfm.js` | Last.fm API: artist bios, listener stats, tags, similar artists |
| `src/spotify.js` | Spotify Web API: album matching, UPC extraction |
| `src/discogs.js` | Discogs API: physical formats, labels, sell links |
| `src/songlink.js` | Songlink/Odesli lookup (no key) |
| `src/youtubeMusic.js` | YouTube Music search fallback (no key) |
| `src/rateLimiter.js` | Shared request throttling |
| `src/itunes.js` | iTunes/Apple Music API (gap-fill) |
| `src/deezer.js` | Deezer API (gap-fill) |
| `src/tidal.js` | Tidal API (gap-fill) |
| `src/musicfetch.js` | MusicFetch via RapidAPI (gap-fill for Amazon, Beatport, SoundCloud) |
| `src/youtube.js` | YouTube Data API v3 (video sync) |
| `src/bandsintown.js` | Bandsintown API: artist info, events, fan engagement |
| `src/sync.js` | Workspace sync (S3 or local folder via --sync-up/--sync-down) |
| `src/seoCheck.js` | SEO check of the built site (`--check-seo`, `--deploy`) |
| `src/merger.js` | Merges cache data with content overrides |
| `src/renderer.js` | Renders HTML pages via Nunjucks (mode-based template resolution) |
| `src/themeResolver.js` | Theme CSS resolution and color override generation |
| `src/content.js` | Loads content overrides and discovers pages |
| `src/assets.js` | Static assets, theme CSS output, auto-logo |
| `src/cache.js` | JSON cache read/write with atomic writes |
| `src/upcoming.js` | Upcoming releases (three-tier: announce, preview, full) |
| `src/news.js` | Local news article loader |
| `src/ghost.js` | Ghost Content API client |
| `src/newsletterCampaign.js` | Auto-creates campaign drafts (Sendy/Listmonk/Keila) |
| `src/refreshArtist.js` | Single-artist re-scrape; enrichment preservation for all re-scrapes |
| `src/slugs.js` | Slug generation (NFD normalization); keeps established album slugs, resolves same-title collisions |
| `src/releaseType.js` | Single / EP / album classification by track count and length (used for `-single` / `-ep` slug suffixes) |
| `src/markdown.js` | Markdown rendering (marked) |
| `src/importCsv.js` | Bandcamp CSV import and gap analysis |
| `src/imageOptimizer.js` | Image resize + WebP conversion |
| `src/redirects.js` | Old URL redirect generation |
| `src/downloadArtwork.js` | Batch artwork download from Bandcamp/Spotify |
| `src/convertDocs.js` | Word document (.docx) to Markdown conversion |
| `src/initArtists.js` | Legacy: generate v4 `content/artists.json` (`--init-artists`) |
| `src/initContent.js` | Scaffold content folders for all artists |
| `src/elasticstage.js` | ElasticStage on-demand vinyl/CD link sync |
| `src/cleanup.js` | Data quality audit and orphan detection |
