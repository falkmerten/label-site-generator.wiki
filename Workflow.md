# Workflow

## First Run

```bash
node generate.js
```

## Set Up Artist Config

```bash
node generate.js --init-artists
```

Review `content/artists.json` and fix any `null` entries manually.

## Enrich Streaming Links

```bash
node generate.js --enrich
```

The enricher is incremental — only fetches what's missing. Safe to re-run.

## Re-scrape a Single Artist

```bash
node generate.js --scrape --artist "Artist Name"
```

Preserves all existing enrichment data. Bandcamp description, credits, and track changes are picked up.

## Re-scrape and Enrich in One Run

```bash
node generate.js --scrape --enrich --artist "Artist Name"
```

## Scaffold Content Folders

```bash
node generate.js --init-content
```

Creates `content/{artist-slug}/` folders with README.txt instructions.

## Content Cleanup

```bash
node generate.js --cleanup
```

Reports orphaned content folders and data quality issues. Dry-run only.

## New Release Workflow

When a new album is released on Bandcamp and/or streaming platforms:

```bash
# 1. Re-scrape and enrich
node generate.js --scrape --enrich --artist "Artist Name"

# 2. (Optional) Sync YouTube videos
node generate.js --sync-youtube --artist "Artist Name"

# 3. Regenerate and deploy
node generate.js --deploy
```

## Typical Ongoing Workflow

```bash
node generate.js --scrape --enrich --artist "Artist Name"
node generate.js --deploy
```

## CLI Flags

| Flag | Description |
|---|---|
| `--scrape` | Re-scrape from Bandcamp |
| `--enrich` | Run enrichment pipeline |
| `--force` | Re-enrich already-enriched albums (with `--enrich`) |
| `--artist "Name"` | Filter to one artist |
| `--deploy` | Generate + sync to S3 + CloudFront invalidation |
| `--init-artists` | Auto-generate `content/artists.json` |
| `--init-content` | Scaffold content folders |
| `--sync-youtube` | Sync YouTube videos |
| `--cleanup` | Report orphaned content and data quality issues |
| `--rollback` | Restore the latest cache backup |
