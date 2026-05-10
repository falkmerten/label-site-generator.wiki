# Workflow

## First Run

```bash
node generate.js
```

The generator auto-detects your setup, asks a few questions (theme, extra artists), scrapes Bandcamp, generates `content/config.json`, and builds the site.

Use `--yes` to skip prompts (non-interactive mode).

## Enrich Streaming Links

```bash
node generate.js --enrich
```

Adds Spotify, Apple Music, Deezer, YouTube Music, Amazon Music links. Fetches artist bios and tags from Last.fm. Incremental — only fetches what's missing. Safe to re-run.

## Re-scrape a Single Artist

```bash
node generate.js --scrape --artist "Artist Name"
```

Preserves all existing enrichment data. Bandcamp description, credits, and track changes are picked up.

## Re-scrape and Enrich in One Run

```bash
node generate.js --scrape --enrich --artist "Artist Name"
```

## New Release Workflow

When a new album is released on Bandcamp:

```bash
# 1. Re-scrape and enrich
node generate.js --scrape --enrich --artist "Artist Name"

# 2. (Optional) Sync YouTube videos
node generate.js --sync-youtube --artist "Artist Name"

# 3. Deploy
node generate.js --deploy
```

## Deploy

```bash
node generate.js --deploy
```

Generates the site, syncs to S3, invalidates CloudFront.

## Workspace Sync

Sync your workspace data (cache, content, config) to S3 for backup or multi-machine workflows:

```bash
node generate.js --sync-up      # Upload workspace to S3
node generate.js --sync-down    # Download workspace from S3
```

Requires `STORAGE_S3_BUCKET` in `.env`. This is separate from the deployment bucket (`AWS_S3_BUCKET`).

## Migrate from v4

```bash
node generate.js --migrate
```

Converts legacy config files (`artists.json`, `extra-artists.txt`, `youtube.json`, `compilations.json`) into a single `content/config.json`.

## CLI Flags

| Flag | Description |
|---|---|
| `--scrape` | Re-scrape from Bandcamp |
| `--enrich` | Run enrichment pipeline (Spotify + Last.fm + Discogs) |
| `--enrich-lastfm` | Run only Last.fm enrichment (bios, tags, listeners, similar) |
| `--force` | Re-enrich already-enriched albums (with `--enrich`) |
| `--artist "Name"` | Filter to one artist |
| `--deploy` | Generate + sync to S3 + CloudFront invalidation |
| `--sync-up` | Upload workspace (cache, content, config) to S3 |
| `--sync-down` | Download workspace from S3 |
| `--migrate` | Convert v4 config to v5 format |
| `--sync-youtube` | Sync YouTube videos |
| `--cleanup` | Report data quality issues |
| `--rollback` | Restore the latest cache backup |
| `--yes` | Skip all interactive prompts |
