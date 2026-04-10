# Utility Scripts

Standalone scripts in `scripts/` for tasks outside the main generation pipeline.

## Label Copy Export

Generates formatted release metadata (label copy) for distribution to stores, press, and partners.

```bash
# Export all artists from cache (no API calls)
node scripts/export-label-copy.js

# Export a single artist
node scripts/export-label-copy.js --artist "Artist Name"

# Export a single release
node scripts/export-label-copy.js --artist "Artist Name" --release "Album Title"

# Use Spotify/Soundcharts as source (live API calls)
node scripts/export-label-copy.js --artist "Artist Name" --source api

# Custom output directory
node scripts/export-label-copy.js --output ./my-exports
```

Output is written to `label-copy/` (one Markdown file per artist). Includes tracklist with ISRCs, UPC, catalog number, label, release date, and credits.

### Files

| File | Purpose |
|---|---|
| `scripts/export-label-copy.js` | CLI entry point, orchestrates export |
| `scripts/labelCopyFormatter.js` | Formats album data as Markdown label copy |
| `scripts/soundcharts.js` | Soundcharts API client (used for `--source api`) |
| `scripts/spotifyTracks.js` | Spotify track fetcher with ISRCs (used for `--source api`) |

### Flags

| Flag | Description |
|---|---|
| `--artist "Name"` | Filter to one artist |
| `--release "Title"` | Filter to one release (requires `--artist`) |
| `--source cache\|api` | Data source: `cache` (default, no API calls) or `api` (live Spotify/Soundcharts) |
| `--output <dir>` | Output directory (default: `label-copy/`, env: `LABEL_COPY_DIR`) |

## SEO Check

Validates the generated site for SEO basics.

```bash
node scripts/check-seo.js
```

Checks all `dist/` pages for:
- Meta description
- Open Graph tags (og:title, og:description, og:image)
- Twitter Card meta tags
- Canonical URL
- JSON-LD structured data
- HTML lang attribute
- Sitemap.xml URL count
- Robots.txt sitemap reference

## Newsletter Migration (Sendy → Listmonk)

Migrates subscribers from a Sendy CSV export to Listmonk.

```bash
# Preview (no changes)
node scripts/migrate-sendy-to-listmonk.js export.csv --dry-run

# Execute migration
node scripts/migrate-sendy-to-listmonk.js export.csv
```

### Setup

1. Export subscribers from Sendy Dashboard (View list → Export)
2. Save as CSV file
3. Configure `.env`:

```env
LISTMONK_URL=https://mail.example.com
LISTMONK_API_USER=admin
LISTMONK_API_TOKEN=your-token
LISTMONK_LIST_ID=1
```

4. Run with `--dry-run` first to verify
