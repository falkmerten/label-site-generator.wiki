# Enrichment Pipeline

Run `node generate.js --enrich`. The pipeline uses Spotify + Songlink + Last.fm + Discogs as the default enrichment stack.

## Pipeline Order

1. **Spotify** — fetches the artist's releases, matches them to Bandcamp albums, extracts streaming links. The Spotify artist URL is saved to `config.json`.
2. **Songlink / Odesli** (automatic, no key) — resolves Spotify URLs to YouTube Music, Amazon Music, SoundCloud, Pandora, Napster
3. **YouTube Music** (automatic, no key) — search fallback for albums not found via Songlink
4. **Last.fm** — artist bios, listener stats, genre tags, similar artists (needs `LASTFM_API_KEY`)
5. **Gap-fill** — iTunes, Deezer, Tidal (needs credentials), MusicFetch (needs `MUSICFETCH_RAPIDAPI_KEY`) for links not yet resolved
6. **Discogs** — physical formats, sell links, per-label URLs (only if "discogs" is in `stores` and `DISCOGS_TOKEN` is set)

**Bandsintown** is not part of `--enrich`: events are fetched on every build for artists with a `bandsintown.json` (see [[API Setup]]).

Budget: ~3-5 Spotify calls per artist + 1 Last.fm call per artist. Songlink: 10 req/min (~18 min for 183 albums on first run). Discogs: 1-3 calls per album with physical releases.

## Choosing Services

Run a single service:

```bash
node generate.js --enrich --spotify
node generate.js --enrich --discogs
node generate.js --enrich-lastfm
node generate.js --tidal-only
```

To permanently limit which services run, set `source.enrichment` in `config.json`:

```json
"source": {
  "primary": "bandcamp",
  "enrichment": ["spotify", "songlink", "lastfm", "discogs"]
}
```

Allowed values: `spotify`, `songlink`, `youtubeMusic`, `lastfm`, `itunes`, `deezer`, `tidal`, `discogs`. Default: all for Bandcamp sites, Last.fm only for Internet Archive sites.

## No-Key Enrichment

Songlink/Odesli and YouTube Music search require no API credentials. They run automatically during `--enrich` for any album that has a Spotify URL. This means even with just a Spotify API key, you get links for YouTube Music, Amazon Music, SoundCloud, Pandora, and Napster for free.

## Single-Artist Enrichment

```bash
node generate.js --enrich --artist "Artist Name"
node generate.js --enrich --force --artist "Artist Name"    # force re-enrich
node generate.js --scrape --enrich --artist "Artist Name"   # re-scrape + enrich
```

## Enrichment Caching

Albums not found on external services are marked to avoid repeated API calls:

- `discogsChecked: true` — album searched on Discogs, not found
- `enrichmentChecked: { appleMusic: true, deezer: true, songlink: true, ... }` — per-platform skip
- Bandcamp-only albums (no Spotify, no UPC) skip gap-fill entirely
- `--force` clears all checked flags for re-querying
- Discogs sell URLs verified against marketplace `num_for_sale` on every `--enrich` run

## Enrichment Tiers

| Tier | APIs | What you get |
|------|------|-------------|
| None | — | Complete website with Bandcamp links only |
| Basic | Spotify | + Spotify, Apple Music, Deezer, YouTube Music, Amazon Music (via Songlink) |
| Recommended | Spotify + Last.fm + Discogs + Tidal | + All streaming links, bios, tags, listener stats, physical formats |

Songlink (YouTube Music, Amazon Music, SoundCloud, Pandora, Napster) runs automatically at all tiers when a Spotify URL is present — no API key needed. Bandsintown events are fetched on every build when configured.

## Re-scraping Keeps Enrichment

`--scrape` (all artists or `--artist`) keeps everything enrichment added: streaming links, UPCs, Discogs and Last.fm data, release dates and page slugs. If Bandcamp now lists physical packages for an album, physical formats are re-derived from Bandcamp.
