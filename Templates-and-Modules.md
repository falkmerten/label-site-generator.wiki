# Templates and Modules

## Templates

HTML templates live in `templates/` and use [Nunjucks](https://mozilla.github.io/nunjucks/).

| Template | Used for |
|---|---|
| `base.njk` | Shared layout: hero, sticky nav, footer |
| `index.njk` | Homepage: artists, latest releases, news, about |
| `artist.njk` | Artist page: hero photo, bio, gallery, streaming links, discography |
| `album.njk` | Album page: hero artwork, player, streaming links, physical release, videos |
| `releases.njk` | Full releases listing |
| `page.njk` | Static pages (Imprint, Contact, custom pages) |
| `news-list.njk` | News listing page with pagination |
| `news-article.njk` | Individual news article page |

## Source Modules

| Module | Description |
|---|---|
| `src/bandcamp.js` | Bandcamp HTML scraper |
| `src/scraper.js` | Orchestrates Bandcamp scraping for the full label roster |
| `src/refreshArtist.js` | Re-scrapes a single artist, preserving enrichment data |
| `src/bandcampApi.js` | Fetches label artist roster via Bandcamp OAuth2 API |
| `src/cache.js` | Reads/writes the JSON cache |
| `src/soundcharts.js` | Soundcharts API client |
| `src/spotify.js` | Spotify Web API (legacy mode) |
| `src/itunes.js` | iTunes/Apple Music API (gap-fill / legacy) |
| `src/deezer.js` | Deezer API (gap-fill / legacy) |
| `src/tidal.js` | Tidal API (gap-fill / legacy) |
| `src/discogs.js` | Discogs API: physical formats, labels, sell links |
| `src/enricher.js` | Orchestrates the full enrichment pipeline |
| `src/cleanup.js` | Reports orphaned content and data quality audit |
| `src/news.js` | Loads news articles from markdown files |
| `src/newsletterCampaign.js` | Auto-creates newsletter campaign drafts (Sendy/Listmonk/Keila) |
| `src/subscriberImport.js` | Subscriber CSV import: parsing, deduplication, provider dispatch, name normalization |
| `src/upcoming.js` | Loads upcoming releases from private Bandcamp links |
| `src/content.js` | Loads content overrides and discovers dynamic pages |
| `src/merger.js` | Merges scraped data with content overrides |
| `src/renderer.js` | Renders all HTML pages via Nunjucks |
| `src/assets.js` | Copies static assets, writes default stylesheet |
| `src/generator.js` | Top-level pipeline: cache → merge → render → assets |
| `src/importCsv.js` | Bandcamp CSV import |
