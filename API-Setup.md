# API Setup Guide

This guide covers how to obtain credentials for each external service used by the Label Site Generator.

---

## Bandcamp (primary source for most labels)

Used to fetch your label's artist roster and album data. Required for first run if using Bandcamp as your primary source.

1. Log in to your Bandcamp label account
2. Go to **Settings → API Access**
3. Copy your **Client ID** and **Client Secret**
4. Add to `.env`:
   ```
   BANDCAMP_CLIENT_ID=your_client_id
   BANDCAMP_CLIENT_SECRET=your_client_secret
   BANDCAMP_URL=https://your-label.bandcamp.com/
   ```

Note: API access is only available to Bandcamp label accounts, not individual artist accounts. Without credentials the generator falls back to HTML scraping.

---

## Spotify (recommended)

Used for album catalog matching (title-based matching of Bandcamp albums to Spotify releases), UPC extraction, and title normalization. Spotify builds the album list and provides streaming links. Combined with Last.fm for bios and tags, this covers most enrichment needs.

1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard)
2. Log in with your Spotify account
3. Click **Create App**
4. Set a name (e.g. "Label Site Generator") and description
5. Set Redirect URI to `http://127.0.0.1` (not used but required)
6. Copy **Client ID** and **Client Secret**
7. Add to `.env`:
   ```
   SPOTIFY_CLIENT_ID=your_client_id
   SPOTIFY_CLIENT_SECRET=your_client_secret
   ```

Rate limits: Development Mode apps have a rolling 30-second window. The generator waits 600ms between requests (1s for pagination and UPC lookups) and stops Spotify enrichment gracefully on long rate limits.

---

## Last.fm (recommended — free)

Provides artist bios, listener/play count stats, genre tags, and similar artist recommendations. Free, unlimited API access with no credit limits.

1. Go to [last.fm/api/account/create](https://www.last.fm/api/account/create)
2. Log in with your Last.fm account (or create one)
3. Fill in the application form (any name, e.g. "Label Site Generator")
4. Copy your **API Key** from the confirmation page
5. Add to `.env`:
   ```
   LASTFM_API_KEY=your_api_key
   ```

No rate limit concerns for typical label usage. Last.fm allows up to 5 requests/second.

---

## Bandsintown (live events — automatic)

Fetches artist events and tour dates from the public Bandsintown API. No registration needed — events are fetched on every build for artists that have a `bandsintown.json` config file.

Create `content/{artist-slug}/bandsintown.json`:

```json
{
  "app_id": "your-site-name",
  "artist_name": "Artist Name"
}
```

Both fields are required (the file is skipped otherwise). `app_id` identifies your site to Bandsintown — use your site or label name.

Events are merged with local `tourdates.json` entries (deduplicated by date + city). Fan engagement CTAs (Follow, RSVP, Notify Me) are shown on artist pages when events are available.

---

## Tidal (optional)

Used to enrich albums with Tidal streaming links.

1. Go to [developer.tidal.com](https://developer.tidal.com)
2. Sign up / log in
3. Create a new app — select **Platform API** (not User API)
4. Copy **Client ID** and **Client Secret**
5. Add to `.env`:
   ```
   TIDAL_CLIENT_ID=your_client_id
   TIDAL_CLIENT_SECRET=your_client_secret
   ```

The generator uses client credentials flow. Catalog endpoints require no scopes.

---

## Discogs (optional)

Used to find physical release formats (Vinyl, CD) and sell links.

1. Go to [discogs.com/settings/developers](https://www.discogs.com/settings/developers)
2. Click **Generate new token**
3. Copy the personal access token
4. Add to `.env`:
   ```
   DISCOGS_TOKEN=your_token
   ```

Rate limit: 60 requests/minute with a token. The generator uses 1.1s delays between requests.

---

## iTunes / Apple Music (automatic)

No credentials needed. The iTunes Search API is free and unauthenticated. Album lookups use UPC first, then title search as fallback.

---

## Deezer (automatic)

No credentials needed. The Deezer API is free and unauthenticated. Album lookups use UPC first, then title search as fallback.

---

## MusicFetch via RapidAPI (optional)

Used to fill remaining streaming link gaps (Amazon Music, Beatport, SoundCloud etc.).

1. Go to [rapidapi.com](https://rapidapi.com)
2. Sign up / log in
3. Subscribe to [MusicFetch API](https://rapidapi.com/musicfetch-musicfetch-default/api/musicfetch2)
4. Copy your **X-RapidAPI-Key** from the API dashboard
5. Add to `.env`:
   ```
   MUSICFETCH_RAPIDAPI_KEY=your_key
   ```

---

## YouTube Data API v3 (optional)

Used by `--sync-youtube` to automatically find YouTube videos for albums.

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (or select existing)
3. Go to **APIs & Services → Library**
4. Search for **YouTube Data API v3** and enable it
5. Go to **APIs & Services → Credentials**
6. Click **Create Credentials → API Key**
7. Copy the API key
8. (Recommended) Restrict the key to YouTube Data API v3 only
9. Add to `.env`:
   ```
   YOUTUBE_API_KEY=your_api_key
   ```

Quota: 10,000 units/day. Each search costs 100 units = 100 searches/day.

---

## Ghost CMS (optional — headless news)

Used to source news articles from a self-hosted Ghost CMS instead of local markdown files.

### Setting up Ghost in headless mode

1. Install Ghost on your server ([ghost.org/docs/install](https://ghost.org/docs/install/))
2. In Ghost Admin, go to **Settings → General** and enable **Make this site private** (Private Site Mode)
3. Publish posts normally in Ghost Admin

### Creating a Content API key

1. In Ghost Admin, go to **Settings → Integrations**
2. Click **Add custom integration**
3. Give it a name (e.g. "Label Site Generator")
4. Copy the **Content API Key** (a 26-character hex string)
5. Note the **API URL** shown on the integration page

### Environment variables

```
GHOST_URL=https://news.your-label.com
GHOST_CONTENT_API_KEY=your_content_api_key_here
```

---

## AWS S3 + CloudFront (optional)

Used by `--deploy` to sync the generated site to S3 and invalidate CloudFront.

1. Install the [AWS CLI](https://aws.amazon.com/cli/)
2. Run `aws configure` and enter your access key, secret, and region
3. Create an S3 bucket with static website hosting enabled
4. (Optional) Create a CloudFront distribution pointing to the bucket
5. Add to `.env`:
   ```
   AWS_S3_BUCKET=your-bucket-name
   AWS_S3_REGION=eu-central-1
   AWS_CLOUDFRONT_DISTRIBUTION_ID=EXXXXXXXXX
   ```

---

## Workspace Sync (S3 or local folder)

Sync your workspace data (cache, content, config) for backup or multi-machine workflows.

```
SYNC_BUCKET=your-storage-bucket   # S3 backend
SYNC_PREFIX=                      # optional key prefix
SYNC_REGION=                      # optional, defaults to AWS_S3_REGION
# or
SYNC_DIR=D:/lsg-sync              # local/network folder backend
```

You can also configure a `sync` section in `config.json` (see [[Configuration]]).

```bash
node generate.js --sync-up      # Upload workspace to S3
node generate.js --sync-down    # Download workspace from S3
```

Use a separate bucket from deployment (`AWS_S3_BUCKET` is for the website, `SYNC_BUCKET` is for data sync). The S3 backend uses the AWS CLI credentials.

---

## ElasticStage (optional)

Used by `--sync-elasticstage` to sync on-demand vinyl/CD release links.

1. Create a label account at [elasticstage.com](https://elasticstage.com)
2. Publish your releases
3. Add to `.env`:
   ```
   ELASTICSTAGE_LABEL_URL=https://elasticstage.com/your-label
   ```

---

## Newsletter providers

Provider settings belong in `config.json` → `newsletter` (`provider`, `actionUrl`, `listId`, `formId`, `doubleOptin`, …, see [[Configuration]]). Only API secrets go in `.env`. The `NEWSLETTER_*` env vars below still work as a fallback.

---

## Sendy (optional — newsletter)

Self-hosted email marketing for subscribe forms and auto-campaign drafts.

1. Install Sendy on your server ([sendy.co](https://sendy.co))
2. Copy your **API Key** from Settings
3. Copy the **encrypted list ID** from View all lists
4. Add to `.env`:
   ```
   NEWSLETTER_PROVIDER=sendy
   NEWSLETTER_ACTION_URL=https://your-sendy-installation.com
   NEWSLETTER_API_TOKEN=your_api_key
   NEWSLETTER_LIST_ID=your_encrypted_list_id
   NEWSLETTER_DOUBLE_OPTIN=true
   ```

The signup form only needs the action URL and the list ID. `NEWSLETTER_API_TOKEN` (your Sendy admin API key) is only needed for `--create-campaigns` / auto-campaign drafts and is used server-side only — it is never written into your site's HTML.

> **⚠️ Versions before v5.2.6** included the Sendy API key in the public signup form. If you used Sendy with an earlier version, generate a new API key in Sendy (Settings), update `.env`, and rebuild and deploy your site.

**CORS requirement**: Your Sendy server must send `Access-Control-Allow-Origin` headers for your site domain.

---

## Listmonk (optional — newsletter)

Self-hosted newsletter manager (alternative to Sendy).

1. Install Listmonk ([listmonk.app](https://listmonk.app))
2. Create a **public** list and copy the **list UUID**
3. Add to `.env`:
   ```
   NEWSLETTER_PROVIDER=listmonk
   NEWSLETTER_ACTION_URL=https://your-listmonk-installation.com
   NEWSLETTER_LIST_ID=your-list-uuid
   NEWSLETTER_DOUBLE_OPTIN=true
   ```

For auto-campaign drafts, also add `NEWSLETTER_API_USER` and `NEWSLETTER_API_TOKEN`.

---

## Keila (recommended — newsletter)

Open-source newsletter tool (AGPL-3.0). Recommended for new setups.

1. Install Keila ([keila.io](https://www.keila.io)) or use the hosted version
2. Create a **project** and a **form**
3. Copy the **form ID** (e.g. `nfrm_xxxxx`)
4. Create an **API key** under Settings → API Keys
5. Add to `.env`:
   ```
   NEWSLETTER_PROVIDER=keila
   NEWSLETTER_ACTION_URL=https://your-keila-installation.com
   NEWSLETTER_KEILA_FORM_ID=nfrm_xxxxx
   ```

For auto-campaign drafts, also add `NEWSLETTER_API_TOKEN` and `NEWSLETTER_KEILA_SENDER_ID`.
