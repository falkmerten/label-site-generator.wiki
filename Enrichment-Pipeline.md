# Enrichment Pipeline

Run `node generate.js --enrich`. The pipeline uses Spotify + Songlink + Last.fm + Discogs as the default enrichment stack.

## Pipeline Order

1. **Spotify** — fetches all releases, matches to Bandcamp albums, extracts streaming links
2. **Songlink / Odesli** (automatic, no key) — resolves Spotify URLs to YouTube Music, Amazon Music, SoundCloud, Pandora, Napster
3. **YouTube Music** (automatic, no key) — search fallback for albums not found via Songlink
4. **Last.fm** — artist bios, listener stats, genre tags, similar artists (free, unlimited)
5. **Gap-fill** — iTunes, Deezer, Tidal, MusicFetch called for links not yet resolved
6. **Discogs** — physical formats, sell links, per-label URLs (only if "discogs" in stores config)
7. **Bandsintown** (automatic, no key) — live events, tour dates, fan engagement CTAs

Budget: ~3-5 Spotify calls per artist + 1 Last.fm call per artist. Songlink: 10 req/min (~18 min for 183 albums on first run). Discogs: 1-3 calls per album with physical releases. Bandsintown: 1-2 calls per artist.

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
| Recommended | Spotify + Last.fm + Discogs + Tidal | + All streaming links, bios, tags, listener stats, physical formats, live events |

Songlink (YouTube Music, Amazon Music, SoundCloud, Pandora, Napster) runs automatically at all tiers when a Spotify URL is present — no API key needed. Bandsintown events are fetched automatically when configured.
