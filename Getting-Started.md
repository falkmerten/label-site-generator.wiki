# Getting Started

## Requirements

- Node.js 18+
- npm (comes with Node.js)

## Quickstart

```bash
git clone https://github.com/falkmerten/label-site-generator.git
cd label-site-generator
npm install
```

Run the generator:

```bash
node generate.js
```

The interactive onboarding will guide you through setup:

1. **Choose your data source**: Bandcamp, Internet Archive, or Spotify
2. Detect your account type (label or single account)
3. Ask about a Bandcamp CSV export (optional, for UPC/ISRC data)
4. Prompt for extra artist URLs (if applicable)
5. Let you choose a theme and template
6. Scrape all artists and albums
7. Generate `content/config.json` (your site configuration)
8. Render the website to `dist/`

Open `dist/index.html` to preview your site.

## Data Sources

### Bandcamp (default)

Create a `.env` file with one line:

```env
BANDCAMP_URL=https://your-label.bandcamp.com/
```

Or just run `node generate.js` and paste your URL when prompted.

### Internet Archive

For netlabels and CC-licensed catalogs. No `.env` needed — the onboarding asks for your collection identifier. No API credentials required.

Three modes available:
- **primary** — IA as sole data source (no Bandcamp needed)
- **secondary** — merge IA releases with Bandcamp catalog
- **archive** — fill gaps only (releases not on Bandcamp)

Set `source.ccOnly: true` in config.json to skip non-Creative Commons releases.

## Optional: Bandcamp API Credentials

If you have a Bandcamp label account, add API credentials for better detection:

```env
BANDCAMP_URL=https://your-label.bandcamp.com/
BANDCAMP_CLIENT_ID=your_client_id
BANDCAMP_CLIENT_SECRET=your_client_secret
```

Go to Bandcamp label settings → API Access to obtain these. Without them, the generator falls back to HTML scraping (works fine, but may miss connected accounts).

## Optional: Bandcamp CSV Export

For reliable UPC/ISRC data without API calls:

1. Go to `https://your-label.bandcamp.com/tools#catalog`
2. Download the Digital Catalog Report CSV
3. Place it in `private/imports/`

The generator auto-detects `*_digital.csv` files and matches them by Bandcamp album ID.

## Adding Streaming Links

After the first run, add Spotify credentials to `.env`:

```env
SPOTIFY_CLIENT_ID=your_client_id
SPOTIFY_CLIENT_SECRET=your_client_secret
```

Then run:

```bash
node generate.js --enrich
```

This adds Spotify, Apple Music, Deezer, YouTube Music, and Amazon Music links to your albums. Songlink/Odesli runs automatically (no key needed) to fill additional platforms. For artist bios, tags, and listener stats, add `LASTFM_API_KEY` — see [[API Setup]].

## Non-Interactive Mode

For CI/CD or scripting, skip all prompts:

```bash
node generate.js --yes
```

## Migrating from v4

If you have an existing v4 setup with `artists.json`, `extra-artists.txt`, etc.:

```bash
node generate.js --migrate
```

This converts your v4 configuration to a single `content/config.json`.

## Next Steps

- [[Configuration]] — Edit `config.json` to customize your site
- [[Enrichment Pipeline]] — Add streaming links and metadata
- [[Content Directory]] — Add bios, photos, videos, news
- [[Deployment]] — Deploy to S3 + CloudFront
