# Label Site Generator

Generates a complete static website for a Bandcamp music label or artist. Scrapes artist and album data from Bandcamp, enriches it with streaming links and physical release data from multiple APIs, merges it with local content, and renders a branded HTML site.

**Live example:** [aenaos-records.com](https://aenaos-records.com)
**Project page:** [lsg.aenaos-records.com](https://lsg.aenaos-records.com)

## Features

- **Two site modes**: label (multi-artist roster) and artist (single band website)
- **Built-in theme system**: standard (light), dark, and bandcamp (auto-colors from your Bandcamp page)
- Fetches the label roster via the Bandcamp API (falls back to HTML scraping)
- Caches all scraped data — subsequent runs skip Bandcamp entirely
- Soundcharts enrichment — all streaming links, social media, events in ~2 API calls per album
- Legacy enrichment fallback via Spotify, iTunes, Deezer, Tidal, MusicFetch
- Physical release data via Discogs API — formats, catalog number, label, sell links
- Content overrides: artist bios, photos, gallery images, album artwork, videos, reviews
- Upcoming releases with "Coming Soon" badges (three-tier: announce, preview, full)
- News section from Markdown/Word files or Ghost CMS, with RSS feed and auto newsletter campaigns
- Newsletter integration with Sendy, Listmonk, and Keila (signup forms, campaign drafts)
- Bandsintown fan engagement (events, follow, email signup)
- Dynamic static pages from `content/pages/`
- Custom CSS override or full theme customization

## Wiki Contents

- [[Getting Started]] — Requirements, setup, first run
- [[Configuration]] — All `.env` variables explained
- [[Workflow]] — Day-to-day usage, new releases, re-scraping
- [[Enrichment Pipeline]] — Soundcharts mode, legacy mode, single-artist enrichment
- [[Content Directory]] — Bios, photos, videos, stores, tour dates, news, pages
- [[Utility Scripts]] — Label copy export, SEO check, newsletter migration
- [[CSV Import]] — Bandcamp digital catalog import

- [[Deployment]] — S3 + CloudFront setup
- [[Templates and Modules]] — Nunjucks templates, source modules, theme system
- [[Template Blueprint]] — Custom theme creation guide for designers
- [[API Setup]] — Credential setup for all external services
- [[Security]] — Security policy and vulnerability reporting
- [[FAQ]] — Common questions and troubleshooting
