# Getting Started

## Requirements

- Node.js 18+
- npm (comes with Node.js)

### Required

- **Bandcamp label account** with API access — go to your Bandcamp label settings → API Access to obtain `CLIENT_ID` and `CLIENT_SECRET`. Without API credentials the generator falls back to HTML scraping, which is less reliable.

### Recommended (Enrichment)

- **Soundcharts API** — all streaming links, social media, events in ~2 API calls per album. Free tier: 1,000 credits/month. [developers.soundcharts.com](https://developers.soundcharts.com)
- **Spotify API** — album catalog matching, UPC extraction. Required for legacy mode. [developer.spotify.com](https://developer.spotify.com/dashboard)
- **Discogs API** — physical release formats, label names, sell links. [discogs.com/settings/developers](https://www.discogs.com/settings/developers)

### Optional

- **Tidal API** — Tidal streaming links
- **YouTube Data API** — auto-sync YouTube videos (`--sync-youtube`)
- **MusicFetch API** — additional streaming links via RapidAPI
- **AWS S3 + CloudFront** — static site hosting with CDN
- **Sendy / Listmonk** — self-hosted newsletter integration

## Setup

```bash
git clone <your-repo-url>
cd <repo>
npm install
cp .env.example .env
```

Edit `.env` with your label's details (see [[Configuration]]).

Place brand images in `assets/`:
- `assets/logo-round.png` — round logo on the homepage hero
- `assets/banner.jpg` — wide banner image for the homepage

Both files are gitignored (label-specific).

## First Run

```bash
# Scrape everything and generate the site
node generate.js
```

The generated site is in `dist/`. Open `dist/index.html` to preview.

## Set Up Artist Config

```bash
# Auto-generate content/artists.json with Spotify artist URLs
node generate.js --init-artists
```

Review `content/artists.json` and fix any `null` entries manually. Then enrich:

```bash
node generate.js --enrich
```
