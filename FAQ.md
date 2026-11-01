# FAQ

## General

**Q: Do I need a Bandcamp API key?**
A: Recommended but not required. Without API credentials the generator falls back to HTML scraping, which is less reliable and may miss some albums.

**Q: How much does it cost to run?**
A: The generator itself is free (GPL-3.0). API costs depend on your setup:
- Spotify, Last.fm, Discogs, iTunes, Deezer: free
- Tidal: free developer account
- Hosting: S3 + CloudFront costs a few cents/month for a typical label site

**Q: Will there be new features?**
A: No. Label Site Generator stays on version 5 and receives bugfixes and security fixes only.

## Content

**Q: Where do I put artist bios?**
A: `content/{artist-slug}/bio.md` (Markdown) or `bio.docx` (Word, auto-converted). See [[Content Directory]].

**Q: How do I add YouTube videos to an album?**
A: Create `content/{artist-slug}/{album-slug}/videos.json` with an array of `{ "url": "...", "title": "..." }` objects.

**Q: How do I add a new static page?**
A: Drop a `.md` or `.docx` file in `content/pages/`. The filename becomes the URL slug and a footer link is added automatically.

**Q: Can I use Word documents instead of Markdown?**
A: Yes, for artist bios (`bio.docx`), static pages (`content/pages/*.docx`) and news articles. They're converted to `.md` on every run when the `.docx` is newer than the `.md`. Album `reviews.md` and `notes.md` must be Markdown.

## Enrichment

**Q: The enricher found wrong streaming links for an album. How do I fix it?**
A: The enricher uses title matching which can produce false positives for generic titles. You can manually set correct links in the cache, or use `--force` to re-enrich after fixing the source data.

**Q: Why are some albums showing "Bandcamp only" with no streaming links?**
A: Albums without a Spotify URL and without a UPC are classified as Bandcamp-only and skip the gap-fill pipeline. If the album is on Spotify, make sure `config.json` has the correct Spotify artist URL under `artists[slug].links.spotify`.

**Q: Does `--scrape` overwrite my streaming links?**
A: No. Re-scraping (all artists or `--artist`) keeps streaming links, UPCs, Discogs and Last.fm data, enrichment release dates and page slugs. The cache is backed up before each scrape.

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

**Q: `--scrape` fails with "BANDCAMP_URL is required"**
A: Set `BANDCAMP_URL=https://your-label.bandcamp.com/` in `.env`. It is needed for every scrape, not just the first run. Bandcamp API credentials are optional — without them the generator uses HTML scraping.

**Q: The scrape stops with "Bandcamp anti-bot challenge"**
A: Bandcamp temporarily blocked your IP after many requests. The generator retries with backoff 3 times, then stops. Wait a while (often 30–60 minutes) and run again, or re-scrape single artists with `--artist`.

**Q: The cache is corrupted / I want to start fresh**
A: Use `node generate.js --rollback` to restore the latest backup (the last 5 are kept). To start fresh, delete `cache.json` and run `node generate.js` — note this also drops all enrichment data, so run `--enrich` afterwards.

**Q: Discogs sell links point to unavailable items**
A: Run `node generate.js --enrich` — sell URLs are verified against marketplace availability on every enrichment run. Albums with zero active listings have their sell URLs cleared automatically.
