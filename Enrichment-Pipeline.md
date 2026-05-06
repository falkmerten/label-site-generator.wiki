# Enrichment Pipeline

Run `node generate.js --enrich`. The pipeline uses Spotify + Last.fm + Discogs as the default enrichment stack.

## Default Mode (Spotify + Last.fm + Discogs)

1. **Spotify** — fetches all releases, matches to Bandcamp albums, extracts streaming links (Apple Music, Deezer via UPC lookup)
2. **Last.fm** — artist bios, listener stats, genre tags, similar artists (free, unlimited)
3. **Gap-fill** — iTunes, Deezer, Tidal, MusicFetch called for links not yet resolved
4. **Discogs** — physical formats, sell links, per-label URLs (only if "discogs" in stores config)

Budget: ~3-5 Spotify calls per artist + 1 Last.fm call per artist. Discogs: 1-3 calls per album with physical releases.

## Soundcharts Mode (Pro only — paid subscription)

> **Not available in the free/GPL version.** Requires a paid Soundcharts subscription. The one-time trial of 1,000 credits does not reset.

When `SOUNDCHARTS_APP_ID` and `SOUNDCHARTS_API_KEY` are set:

1. **Spotify** — builds the album catalog by matching Spotify releases to Bandcamp albums by title
2. **Bandcamp verification** — for Spotify-only albums, constructs Bandcamp URLs and verifies they exist
3. **Soundcharts** — resolves artist by Spotify ID, fetches all streaming links, social media, metadata, and events (~2 API calls per album)
4. **Gap-fill** — iTunes, Deezer, Tidal, MusicFetch called only for links Soundcharts didn't return
5. **Discogs** — physical formats, sell links, per-label URLs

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
