# Label Site Generator

**v5.2.2** — Generates a complete static website for a Bandcamp music label or artist. One env var, one command — the generator detects your setup, scrapes data, enriches with streaming links, and renders a branded HTML site.

**Project page:** [lsg.aenaos-records.com](https://lsg.aenaos-records.com)

> **Maintenance mode**: v5.2.2 is the final feature release of the GPL edition. This project continues to receive bugfixes and security patches. New features are developed in a commercial version — see the project page for details.

## Features

- **One-command onboarding**: `BANDCAMP_URL` + `node generate.js` — interactive setup, auto-detection, config generation
- **Multiple data sources**: Bandcamp (default), Internet Archive (CC-licensed catalogs)
- **Three site scenarios**: Label with label account, label with artist account (regrouping), single band
- **Auto-detection**: Account type, site mode, connected accounts — with override option
- **Built-in theme system**: standard (light), dark, and bandcamp (auto-colors from your Bandcamp page)
- **Unified config**: `content/config.json` as single source of truth (direct read, no process.env propagation)
- Odesli/Songlink gap-fill — YouTube Music, Amazon Music, SoundCloud, Pandora, Napster (automatic, no key)
- Last.fm enrichment — artist bios, listener stats, genre tags, similar artists (free, unlimited)
- Lightweight Spotify enrichment — streaming links only, no metadata overhead
- Physical release data via Discogs API — gated on stores config, only when needed
- Internet Archive integration — primary, secondary, or archive mode for CC-licensed catalogs
- Bandcamp CSV import for reliable UPC/ISRC data (matched by album ID)
- Content overrides: artist bios, photos, gallery images, album artwork, videos, reviews
- Upcoming releases with "Coming Soon" badges (three-tier: announce, preview, full)
- News section from Markdown/Word files or Ghost CMS, with RSS feed and auto newsletter campaigns
- Newsletter integration with Sendy, Listmonk, and Keila (signup forms, campaign drafts)
- Bandsintown fan engagement (events, follow, email signup — no API key needed)
- Workspace sync via S3 (`--sync-up` / `--sync-down` for backup and multi-machine workflows)
- Dynamic static pages from `content/pages/`
- Custom CSS override or full theme customization via `content/global/`

## Wiki Contents

- [[Getting Started]] — Requirements, setup, first run
- [[Configuration]] — All `.env` variables explained
- [[Workflow]] — Day-to-day usage, new releases, re-scraping
- [[Enrichment Pipeline]] — Default mode (Spotify + Last.fm + Discogs + Bandsintown)
- [[Content Directory]] — Bios, photos, videos, stores, tour dates, news, pages
- [[Utility Scripts]] — Label copy export, SEO check, newsletter migration
- [[CSV Import]] — Bandcamp digital catalog import

- [[Deployment]] — S3 + CloudFront setup
- [[Templates and Modules]] — Nunjucks templates, source modules, theme system
- [[Template Blueprint]] — Custom theme creation guide for designers
- [[API Setup]] — Credential setup for all external services
- [[Security]] — Security policy and vulnerability reporting
- [[FAQ]] — Common questions and troubleshooting
