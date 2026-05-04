# FAQ

## General

**Q: Do I need a Bandcamp API key?**
A: Recommended but not required. Without API credentials the generator falls back to HTML scraping, which is less reliable and may miss some albums.

**Q: How much does it cost to run?**
A: The generator itself is free (GPL-3.0). API costs depend on your setup:
- Soundcharts: free tier has 1,000 credits/month (enough for ~2 full enrichment runs of a 20-artist label)
- Spotify, Discogs, iTunes, Deezer: free
- Tidal: free developer account
- Hosting: S3 + CloudFront costs a few cents/month for a typical label site

**Q: Can I use this without Soundcharts?**
A: Yes. The legacy enrichment mode uses Spotify + iTunes + Deezer + Tidal + Discogs directly. Soundcharts is recommended because it consolidates everything into fewer API calls.

## Content

**Q: Where do I put artist bios?**
A: `content/{artist-slug}/bio.md` (Markdown) or `bio.docx` (Word, auto-converted). See [[Content Directory]].

**Q: How do I add YouTube videos to an album?**
A: Create `content/{artist-slug}/{album-slug}/videos.json` with an array of `{ "url": "...", "title": "..." }` objects.

**Q: How do I add a new static page?**
A: Drop a `.md` or `.docx` file in `content/pages/`. The filename becomes the URL slug and a footer link is added automatically.

**Q: Can I use Word documents instead of Markdown?**
A: Yes. Drop `.docx` files anywhere the system expects `.md`. They're auto-converted on every generate run.

## Enrichment

**Q: The enricher found wrong streaming links for an album. How do I fix it?**
A: The enricher uses title matching which can produce false positives for generic titles. You can manually set correct links in the cache, or use `--force` to re-enrich after fixing the source data.

**Q: Why are some albums showing "Bandcamp only" with no streaming links?**
A: Albums without a Spotify URL and without a UPC are classified as Bandcamp-only and skip the gap-fill pipeline. If the album is on Spotify, make sure `config.json` has the correct Spotify artist URL under `artists[slug].links.spotify`.

**Q: How do I re-enrich a single artist?**
A: `node generate.js --enrich --artist "Artist Name"`. Add `--force` to re-enrich already-processed albums.

## Deployment

**Q: Can I deploy to something other than S3?**
A: Yes. The `dist/` folder is a standard static site. Deploy it to Netlify, Vercel, GitHub Pages, or any static host. The `--deploy` flag is S3-specific.

**Q: How do I set up CloudFront?**
A: See [[Deployment]] for the full setup guide.

## Newsletter

**Q: Which newsletter providers are supported?**
A: Sendy, Listmonk, and Keila. Set `newsletter.provider` in `config.json` to `sendy`, `listmonk`, or `keila`. Keila is recommended for new setups.

**Q: Does the auto-campaign feature send emails automatically?**
A: No. It creates campaign drafts only. You review and send manually.

## Troubleshooting

**Q: `node generate.js` fails with "BANDCAMP_CLIENT_ID not set"**
A: Copy `.env.example` to `.env` and fill in your Bandcamp API credentials. The generator warns but continues without them (falls back to HTML scraping).

**Q: The cache is corrupted / I want to start fresh**
A: Delete `cache.json` and run `node generate.js` to re-scrape everything. Or use `node generate.js --rollback` to restore the latest backup.

**Q: Discogs sell links point to unavailable items**
A: Run `node generate.js --enrich` — sell URLs are verified against marketplace availability on every enrichment run. Albums with zero active listings have their sell URLs cleared automatically.
