# Enrichment Pipeline

Run `node generate.js --enrich`. The pipeline mode depends on which credentials are configured.

## Soundcharts Mode (recommended)

When `SOUNDCHARTS_APP_ID` and `SOUNDCHARTS_API_KEY` are set:

1. **Spotify** — builds the album catalog by matching Spotify releases to Bandcamp albums by title
2. **Bandcamp verification** — for Spotify-only albums, constructs Bandcamp URLs and verifies they exist
3. **Soundcharts** — resolves artist by Spotify ID, fetches all streaming links, social media, metadata, and events (~2 API calls per album)
4. **Gap-fill** — iTunes, Deezer, Tidal, MusicFetch called only for links Soundcharts didn't return
5. **Discogs** — physical formats, sell links, per-label URLs

Budget: ~62 Spotify + ~434 Soundcharts calls for 18 artists / 206 albums (initial run). Incremental runs only process new/changed albums.

## Legacy Mode (fallback)

When Soundcharts credentials are absent:

1. **Spotify** — fetches all releases, matches to Bandcamp albums, extracts UPCs
2. **iTunes/Apple Music** — UPC lookup, title search fallback
3. **Deezer** — UPC lookup, title search fallback
4. **Tidal** — UPC lookup (requires credentials)
5. **Discogs** — UPC lookup, artist+title search, physical formats, sell links
6. **MusicFetch** — optional, fills Amazon Music and other gaps

## Single-Artist Enrichment

```bash
node generate.js --enrich --artist "Artist Name"
node generate.js --enrich --force --artist "Artist Name"    # force re-enrich
node generate.js --scrape --enrich --artist "Artist Name"   # re-scrape + enrich
```

## Enrichment Caching

Albums not found on external services are marked to avoid repeated API calls:

- `discogsChecked: true` — album searched on Discogs, not found
- `enrichmentChecked: { appleMusic: true, deezer: true, ... }` — per-platform skip
- Bandcamp-only albums (no Spotify, no UPC) skip gap-fill entirely
- `--force` clears all checked flags for re-querying
- Discogs sell URLs verified against marketplace `num_for_sale` on every `--enrich` run
