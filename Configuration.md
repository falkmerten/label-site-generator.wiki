# Configuration

All site-specific settings live in `.env` (gitignored, never committed).

## Site Identity

| Variable | Description |
|---|---|
| `SITE_NAME` | Display name shown in header, titles, footer |
| `BANDCAMP_URL` | Your Bandcamp page URL (label or artist/band — auto-detected) |
| `SITE_URL` | Full site URL with trailing slash — used for canonical URLs, sitemap, OG tags |
| `SITE_EMAIL` | Contact email |
| `SITE_ADDRESS` | Postal address for Imprint |
| `SITE_VAT_ID` | VAT ID for Imprint |
| `SITE_TAGLINE` | Optional tagline shown below site name |
| `LABEL_ALIASES` | Alternative label names for enrichment matching (comma-separated) |

Legacy `LABEL_NAME`, `LABEL_EMAIL`, `LABEL_ADDRESS`, `LABEL_VAT_ID` still work as fallbacks. `BANDCAMP_LABEL_URL` is now `BANDCAMP_URL` (unified — auto-detects label vs. artist account).

## Theme & Mode

| Variable | Description |
|---|---|
| `SITE_THEME` | CSS theme: `standard` (light, default), `dark`, or `bandcamp` (auto-colors from Bandcamp page) |
| `SITE_MODE` | Site mode: `label` (multi-artist roster, default) or `artist` (single band website) |
| `THEME_COLOR_BACKGROUND` | Override theme background color (hex, e.g. `#1a1a2e`) |
| `THEME_COLOR_TEXT` | Override theme text color (hex) |
| `THEME_COLOR_LINK` | Override theme link/accent color (hex) |

The `bandcamp` theme uses `standard.css` as a base and appends CSS custom property overrides derived from your Bandcamp page colors. Manual `THEME_COLOR_*` env vars take precedence over auto-detected colors.

A custom `content/global/style.css` always takes absolute precedence over the theme system — it replaces the generated CSS entirely.

## Label Identity

| Variable | Description |
|---|---|
| `EXTRA_ARTIST_URLS` | Comma-separated extra Bandcamp artist URLs not on the label account |
| `HOMEPAGE_LABELS` | Comma-separated label names — filter which releases appear on homepage |
| `OTHER_LABEL_CONTENT` | Set to `true` to show content from other labels in the roster |

## Bandcamp API (optional)

| Variable | Description |
|---|---|
| `BANDCAMP_CLIENT_ID` | Bandcamp API client ID (Settings → API Access) |
| `BANDCAMP_CLIENT_SECRET` | Bandcamp API client secret |

API access is only available to Bandcamp label accounts. Without credentials the generator falls back to HTML scraping.

## Enrichment APIs

| Variable | Description |
|---|---|
| `SOUNDCHARTS_APP_ID` | Soundcharts API app ID |
| `SOUNDCHARTS_API_KEY` | Soundcharts API key (free tier: 1,000 credits/month) |
| `SPOTIFY_CLIENT_ID` | Spotify app client ID |
| `SPOTIFY_CLIENT_SECRET` | Spotify app client secret |
| `DISCOGS_TOKEN` | Discogs personal access token |
| `TIDAL_CLIENT_ID` | Tidal API client ID |
| `TIDAL_CLIENT_SECRET` | Tidal API client secret |
| `MUSICFETCH_RAPIDAPI_KEY` | MusicFetch API key via RapidAPI |
| `YOUTUBE_API_KEY` | YouTube Data API v3 key |

## Social Links (footer)

| Variable | Description |
|---|---|
| `LABEL_SPOTIFY_URL` | Spotify profile URL |
| `LABEL_SOUNDCLOUD_URL` | SoundCloud URL |
| `LABEL_YOUTUBE_URL` | YouTube channel URL |
| `LABEL_INSTAGRAM_URL` | Instagram profile URL |
| `LABEL_FACEBOOK_URL` | Facebook page URL |
| `LABEL_TIKTOK_URL` | TikTok profile URL |
| `LABEL_TWITTER_URL` | X / Twitter profile URL |

## Newsletter

| Variable | Description |
|---|---|
| `NEWSLETTER_PROVIDER` | `sendy`, `listmonk`, or `keila` (defaults to `sendy` if `NEWSLETTER_ACTION_URL` is set) |
| `NEWSLETTER_ACTION_URL` | Newsletter installation URL (without `/subscribe`) |
| `NEWSLETTER_API_TOKEN` | Sendy API key / Listmonk API token / Keila Bearer token |
| `NEWSLETTER_LIST_ID` | Mailing list ID |
| `NEWSLETTER_DOUBLE_OPTIN` | `true` for GDPR double opt-in |
| `NEWSLETTER_AUTO_CAMPAIGN` | `true` to auto-create campaign drafts from new news articles |
| `NEWSLETTER_FROM_NAME` | Campaign sender name (defaults to `SITE_NAME`) |
| `NEWSLETTER_FROM_EMAIL` | Campaign sender email (defaults to `SITE_EMAIL`) |
| `NEWSLETTER_REPLY_TO` | Campaign reply-to email |
| `NEWSLETTER_BRAND_ID` | Sendy brand ID (default: `1`) |
| `NEWSLETTER_API_USER` | Listmonk API username |
| `NEWSLETTER_KEILA_FORM_ID` | Keila form ID for signup (e.g. `nfrm_xxxxx`) |
| `NEWSLETTER_KEILA_SENDER_ID` | Keila sender identity for campaigns (e.g. `nms_xxxxx`) |

## Ghost CMS (optional)

| Variable | Description |
|---|---|
| `GHOST_URL` | Ghost instance URL (no trailing slash) |
| `GHOST_CONTENT_API_KEY` | Content API key from Ghost Admin (26-character hex string) |

When both are set, Ghost is the exclusive news source. Local `content/news/` files are used as fallback only.

## Physical Stores

| Variable | Description |
|---|---|
| `PHYSICAL_STORES` | Comma-separated store IDs in display order (default: `bandcamp,discogs`) |
| `ELASTICSTAGE_LABEL_URL` | ElasticStage label page URL |
| `STORE_{ID}_URL` | Custom store search URL template (`{artist}` and `{album}` placeholders) |
| `STORE_{ID}_LABEL` | Custom store display label |
| `STORE_{ID}_ICON` | Custom store Font Awesome icon class |

## Deployment

| Variable | Description |
|---|---|
| `AWS_S3_BUCKET` | S3 bucket name for `--deploy` |
| `AWS_S3_REGION` | S3 bucket region |
| `AWS_CLOUDFRONT_DISTRIBUTION_ID` | CloudFront distribution ID for cache invalidation |
| `GA_MEASUREMENT_ID` | Google Analytics 4 measurement ID |
