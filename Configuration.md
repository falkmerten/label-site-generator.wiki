# Configuration

All label-specific settings live in `.env` (gitignored, never committed).

## Bandcamp (required)

| Variable | Description |
|---|---|
| `BANDCAMP_CLIENT_ID` | Bandcamp API client ID (Settings → API Access) |
| `BANDCAMP_CLIENT_SECRET` | Bandcamp API client secret |
| `BANDCAMP_LABEL_URL` | Label Bandcamp URL — used as fallback for artist roster |

## Label Identity

| Variable | Description |
|---|---|
| `LABEL_NAME` | Display name shown in header, titles, footer |
| `LABEL_EMAIL` | Contact email |
| `LABEL_ADDRESS` | Postal address for Imprint |
| `LABEL_VAT_ID` | VAT ID for Imprint |
| `SITE_URL` | Full site URL with trailing slash — used for canonical URLs, sitemap, OG tags |
| `EXTRA_ARTIST_URLS` | Comma-separated extra Bandcamp artist URLs not on the label account |
| `HOMEPAGE_LABELS` | Comma-separated label names — filter which releases appear on homepage |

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
| `LABEL_BANDCAMP_URL` | Label Bandcamp URL |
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
| `NEWSLETTER_API_KEY` | Sendy API key |
| `NEWSLETTER_LIST_ID` | Mailing list ID |
| `NEWSLETTER_DOUBLE_OPTIN` | `true` for GDPR double opt-in |
| `NEWSLETTER_AUTO_CAMPAIGN` | `true` to auto-create campaign drafts from new news articles |
| `NEWSLETTER_FROM_NAME` | Campaign sender name (defaults to `LABEL_NAME`) |
| `NEWSLETTER_FROM_EMAIL` | Campaign sender email (defaults to `LABEL_EMAIL`) |
| `NEWSLETTER_REPLY_TO` | Campaign reply-to email |
| `NEWSLETTER_BRAND_ID` | Sendy brand ID (default: `1`) |
| `NEWSLETTER_API_USER` | Listmonk API username |
| `NEWSLETTER_API_TOKEN` | Listmonk API token / Keila Bearer token |
| `NEWSLETTER_KEILA_FORM_ID` | Keila form ID for signup (e.g. `nfrm_xxxxx`) |
| `NEWSLETTER_KEILA_SENDER_ID` | Keila sender identity for campaigns (e.g. `nms_xxxxx`) |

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
