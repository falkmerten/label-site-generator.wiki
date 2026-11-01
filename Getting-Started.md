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

1. **Choose your data source** (only if `BANDCAMP_URL` is not set): Bandcamp or Internet Archive. Spotify is listed but not implemented yet.
2. Ask about a Bandcamp CSV export (optional, for UPC/ISRC data)
3. Prompt for extra artist URLs (optional)
4. Detect your account type (label or single account) and show a summary — confirm with `Y`, or `edit` to switch between label and artist mode
5. Scrape all artists and albums
6. Let you choose a theme (standard, dark, bandcamp)
7. Generate `content/config.json` (your site configuration)
8. Render the website to `dist/`

Use `--yes` to accept all defaults, or `--theme <name>` to skip only the theme prompt.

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
- **primary** — IA as sole data source (no Bandcamp needed). Chosen in onboarding; sets `source.primary: "archive.org"` and `source.collection`.
- **secondary** — merge IA releases with your Bandcamp catalog
- **archive** — fill gaps only (releases not on Bandcamp)

For secondary/archive, keep `source.primary: "bandcamp"` and add to `config.json`:

```json
"source": {
  "primary": "bandcamp",
  "collection": "your-collection-id",
  "archiveMode": "secondary"
}
```

`archiveMode` defaults to `secondary`. The collection is merged on every `--scrape`.

Set `source.ccOnly: true` in config.json to skip non-Creative Commons releases. IA onboarding offers a custom template folder as theme option 3 (see [[Template Blueprint]]).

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

The generator picks up the newest `*_digital.csv` file on every build and fills missing UPCs and catalog numbers, matched by Bandcamp album ID. For ISRCs and more fields, see [[CSV Import]].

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

This adds Spotify, Apple Music, Deezer, YouTube Music, and Amazon Music links to your albums (Tidal needs its own credentials). Songlink/Odesli runs automatically (no key needed) to fill additional platforms. For artist bios, tags, and listener stats, add `LASTFM_API_KEY` — see [[API Setup]].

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
