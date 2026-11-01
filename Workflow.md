# Workflow

## First Run

```bash
node generate.js
```

The generator asks a few questions (data source if `BANDCAMP_URL` is not set, Bandcamp CSV export, extra artists), scrapes Bandcamp, shows the detected setup for confirmation, asks for a theme, generates `content/config.json`, and builds the site. See [[Getting Started]] for the full prompt sequence.

- `--yes` / `-y` skips all prompts (non-interactive mode).
- `--theme <standard|dark|bandcamp>` skips only the theme prompt.

## Build from Cache

```bash
node generate.js
```

After the first run, this renders the site from `cache.json` without scraping Bandcamp. Bandsintown events are refreshed on every build.

## Enrich Streaming Links

```bash
node generate.js --enrich
```

Adds Spotify, Apple Music, Deezer, Tidal, YouTube Music, Amazon Music and more links. Fetches artist bios and tags from Last.fm. Incremental — only fetches what's missing. Safe to re-run. See [[Enrichment Pipeline]].

## Re-scrape from Bandcamp

```bash
node generate.js --scrape                          # all artists
node generate.js --scrape --artist "Artist Name"   # one artist (updates cache only, no build)
```

Picks up new releases, description, credit and track changes. **Enrichment data is kept**: streaming links, UPCs, Discogs and Last.fm data, release dates set by enrichment, and established page slugs. Albums are recognised by their Bandcamp release ID, so this works even if Bandcamp changed an album's URL or title. The cache is backed up before every scrape.

### Page URLs

Once an album has a page URL (slug), it keeps it — even if the title changes later. When several new releases share a title, the release with the most tracks gets the plain URL; the others get `-single` or `-ep` (by track count and length), or `-2` as a last resort.

`--scrape` needs `BANDCAMP_URL` in `.env`.

## Re-scrape and Enrich in One Run

```bash
node generate.js --scrape --enrich                         # all artists
node generate.js --scrape --enrich --artist "Artist Name"  # one artist
```

Runs in the order scrape → enrich → build.

## New Release Workflow

When a new album is released on Bandcamp:

```bash
# 1. Re-scrape and enrich
node generate.js --scrape --enrich --artist "Artist Name"

# 2. (Optional) Sync YouTube videos
node generate.js --sync-youtube --artist "Artist Name"

# 3. Build and deploy
node generate.js --deploy
```

## Deploy

```bash
node generate.js --deploy
```

Builds the site, runs the SEO check, syncs `dist/` to S3 and invalidates CloudFront. Add `--check-seo` to abort the deploy when SEO issues are found. See [[Deployment]].

## Cache Backups and Rollback

`--scrape`, `--enrich`, `--fill-gaps` and `--import-csv` write a timestamped backup (`cache.backup.<timestamp>.json`) before changing the cache. The 5 most recent backups are kept.

```bash
node generate.js --rollback    # restore the newest backup
```

## Workspace Sync

Sync your workspace (cache + content) for backup or multi-machine workflows:

```bash
node generate.js --sync-up      # Upload workspace
node generate.js --sync-down    # Download workspace
```

Configure a backend with `SYNC_BUCKET` (S3) or `SYNC_DIR` (local/network folder) in `.env`, or a `sync` section in `config.json`. When sync is configured, every run first pulls the latest state automatically. This is separate from the deployment bucket (`AWS_S3_BUCKET`). See [[Deployment]].

## Migrate from v4

```bash
node generate.js --migrate
```

Converts legacy config files (`artists.json`, `extra-artists.txt`, `youtube.json`, `compilations.json`) into a single `content/config.json`.

## CLI Flags

| Flag | Description |
|---|---|
| `--scrape` | Re-scrape from Bandcamp (keeps enrichment data) |
| `--enrich` | Run enrichment pipeline (Spotify, Songlink, Last.fm, Discogs, …) |
| `--spotify` / `--discogs` | Limit `--enrich` to one service |
| `--enrich-lastfm` | Run only Last.fm enrichment (bios, tags, listeners, similar) |
| `--force` | Re-enrich already-enriched albums (with `--enrich`) |
| `--tidal-only` | Re-check Tidal links only |
| `--artist "Name"` | Filter to one artist (name or slug) |
| `--deploy` | Build + SEO check + sync to S3 + CloudFront invalidation |
| `--check-seo` | Run the SEO check (with `--deploy`: abort on issues) |
| `--clean` | Delete stale HTML in `dist/` before building |
| `--download-artwork` | Download remote artwork to `content/` |
| `--upgrade-artwork` | Re-download all artwork in hi-res (1200×1200) |
| `--sync-youtube` | Search YouTube and create `videos.json` files |
| `--resolve-youtube` | Resolve @handle entries in `youtube.json` |
| `--sync-elasticstage` | Sync ElasticStage release links |
| `--create-campaigns` | Create newsletter campaign drafts for new news articles (runs even when `autoCampaign` is off) |
| `--analyze-csv` / `--fill-gaps` / `--import-csv` | Bandcamp CSV tools, see [[CSV Import]] |
| `--sync-up` / `--sync-down` | Workspace sync |
| `--migrate` | Convert v4 config to v5 format |
| `--init-content` | Scaffold `content/{artist}/` folders |
| `--cleanup` | Report orphaned content folders and audit the cache |
| `--rollback` | Restore the latest cache backup |
| `--output <dir>` / `--content <dir>` / `--cache <file>` | Override default paths |
| `--yes`, `-y` | Skip all interactive prompts |
| `--theme <name>` | Theme for the first run |
| `--help` | Show all options |
