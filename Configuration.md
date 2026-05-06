# Configuration

In v5, site configuration lives in `content/config.json` (generated on first run).
The `.env` file is only for API credentials and deployment secrets.

## config.json Structure

```json
{
  "site": {
    "name": "Your Label",
    "url": "https://your-site.com/",
    "mode": "label",
    "theme": "standard",
    "template": null
  },
  "source": {
    "primary": "bandcamp",
    "url": "https://your-label.bandcamp.com/",
    "accountType": "label",
    "detection": "api_member_bands",
    "confidence": "high"
  },
  "artists": {
    "artist-slug": {
      "name": "Artist Name",
      "enabled": true,
      "source": "bandcamp",
      "exclude": false,
      "excludeAlbums": [],
      "bandcampUrl": "https://artist.bandcamp.com/",
      "links": {
        "spotify": null,
        "bandcamp": "https://artist.bandcamp.com/",
        "youtube": null,
        "instagram": null,
        "facebook": null,
        "website": null
      }
    }
  },
  "compilations": {
    "various-artists": {
      "album-slug": "https://open.spotify.com/album/XXXXX"
    }
  },
  "stores": ["bandcamp"],
  "newsletter": {
    "provider": null,
    "actionUrl": null,
    "formId": null,
    "listId": null
  }
}
```

## site

| Field | Description |
|-------|-------------|
| `name` | Display name (header, titles, footer) — auto-detected from Bandcamp page title |
| `url` | Full site URL for canonical URLs, sitemap, OG tags |
| `mode` | `label` (multi-artist roster) or `artist` (single band) — auto-detected |
| `theme` | `standard` (light), `dark`, or `bandcamp` (auto-colors) |
| `template` | Custom template name (for artist-specific designs) |
| `labelFilter` | Array of label names shown on homepage/releases page |
| `labelAliases` | Array of alternative label names for enrichment matching |
| `social` | Object with footer social links (see below) |

### site.social

Social links shown as icons in the site footer:

```json
"social": {
  "bandcamp": "https://your-label.bandcamp.com/",
  "spotify": "https://open.spotify.com/user/...",
  "soundcloud": "https://soundcloud.com/...",
  "youtube": "https://www.youtube.com/...",
  "instagram": "https://www.instagram.com/...",
  "facebook": "https://www.facebook.com/...",
  "discogs": "https://www.discogs.com/seller/...",
  "tiktok": null,
  "twitter": null
}
```

Set to `null` or omit to hide a link.

## source

Written once during first run. Documents how the site was detected:

| Field | Values | Description |
|-------|--------|-------------|
| `primary` | `bandcamp`, `spotify`, `archive` | Primary data source |
| `url` | URL | Source URL used for scraping |
| `accountType` | `label`, `artist` | Detected Bandcamp account type |
| `detection` | `api_member_bands`, `html_artists_page`, `html_regrouping` | Detection method |
| `confidence` | `high`, `medium`, `low` | Detection confidence |

## artists

Each artist is keyed by slug. Fields:

| Field | Description |
|-------|-------------|
| `name` | Display name |
| `enabled` | `false` to hide from website (e.g. connected accounts) |
| `source` | `bandcamp`, `spotify`, or `archive` |
| `exclude` | `true` to completely exclude |
| `excludeAlbums` | Array of album slugs to hide |
| `bandcampUrl` | Artist's Bandcamp page (used for scraping) |
| `relationship` | `member_band` or `connected_account` |
| `links` | Social/streaming links (Spotify URLs auto-filled during enrichment) |

## compilations

Object keyed by compilation artist slug. Values are album-slug → Spotify URL mappings:

```json
"compilations": {
  "various-artists": {
    "compilation-album": "https://open.spotify.com/album/XXXXX"
  }
}
```

Compilation albums are not auto-matched via Spotify search (too error-prone). Add Spotify URLs manually by copying the link from the Spotify app.

## stores

Controls which purchase/store links appear on album pages:

```json
"stores": ["bandcamp", "discogs"]
```

- `"bandcamp"` — Bandcamp purchase link (always available)
- `"discogs"` — Discogs Marketplace sell links (requires `DISCOGS_TOKEN`)
- Custom: `{ "id": "store-id", "label": "Store Name", "url": "https://..." }`

Default: `["bandcamp"]`. Discogs enrichment only runs if "discogs" is in this array.

## newsletter

| Field | Description |
|-------|-------------|
| `provider` | `sendy`, `listmonk`, or `keila` |
| `actionUrl` | Newsletter installation URL |
| `formId` | Keila form ID |
| `listId` | Mailing list ID |

---

## .env (Secrets Only)

The `.env` file contains only API credentials and deployment secrets:

```env
# Required for first run (generates config.json, then no longer needed)
BANDCAMP_URL=https://your-label.bandcamp.com/

# Optional: Bandcamp API
BANDCAMP_CLIENT_ID=
BANDCAMP_CLIENT_SECRET=

# Optional: Spotify
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=

# Optional: Last.fm (recommended free enrichment)
LASTFM_API_KEY=

# Optional: Soundcharts (Pro only — requires paid subscription)
SOUNDCHARTS_APP_ID=
SOUNDCHARTS_API_KEY=

# Optional: Discogs
DISCOGS_TOKEN=

# Optional: Tidal
TIDAL_CLIENT_ID=
TIDAL_CLIENT_SECRET=

# Optional: YouTube
YOUTUBE_API_KEY=

# Optional: Deployment
AWS_S3_BUCKET=
AWS_S3_REGION=
AWS_CLOUDFRONT_DISTRIBUTION_ID=

# Optional: Ghost CMS
GHOST_URL=
GHOST_CONTENT_API_KEY=

# Optional: Newsletter
NEWSLETTER_API_TOKEN=
NEWSLETTER_AUTO_CAMPAIGN=true
```

## Theme Overrides (env)

These env vars override auto-detected Bandcamp colors:

| Variable | Description |
|----------|-------------|
| `THEME_COLOR_BACKGROUND` | Override background color (hex) |
| `THEME_COLOR_TEXT` | Override text color (hex) |
| `THEME_COLOR_LINK` | Override link/accent color (hex) |

A custom `content/global/style.css` takes absolute precedence over the theme system.
