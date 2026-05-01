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

Create a `.env` file with one line:

```env
BANDCAMP_URL=https://your-label.bandcamp.com/
```

Run the generator:

```bash
node generate.js
```

That's it. The generator will:

1. Detect your account type (label or single account)
2. Ask about a Bandcamp CSV export (optional, for UPC/ISRC data)
3. Prompt for extra artist URLs (if applicable)
4. Let you choose a theme
5. Scrape all artists and albums
6. Generate `content/config.json` (your site configuration)
7. Render the website to `dist/`

Open `dist/index.html` to preview your site.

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

This adds Spotify, Apple Music, and Deezer links to your albums. For full metadata (UPC, ISRC, all platforms), configure Soundcharts — see [[API Setup]].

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
