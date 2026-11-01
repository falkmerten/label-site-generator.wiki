# Template Blueprint for Designers

This document describes how to create custom themes for Label Site Generator. You can override templates and CSS without modifying the generator code.

## How Themes Work

Since v4.11.0, the generator includes a built-in theme system with three themes:

| Theme | Description |
|---|---|
| `standard` | Light theme with warm neutrals (default) |
| `dark` | Dark background with gold accents |
| `bandcamp` | Auto-derived colors from your Bandcamp page |

Set the theme via `site.theme` in `content/config.json`. The `bandcamp` theme uses `standard.css` as a base and appends CSS custom property overrides from your Bandcamp page colors.

## Custom CSS Override

Place a custom `style.css` in `content/global/style.css` — it replaces the theme CSS entirely. This takes absolute precedence over the theme system.

## Custom Template Folder

For your own templates, create a folder in `templates/` (e.g. `templates/my-label/`) and set `"template": "my-label"` under `site` in `config.json`.

- Templates are looked up in your folder first, then in the mode folder (`label/` or `artist/`), then in `shared/`. Override only the files you need, e.g. just `base.njk` or `album.njk`.
- A `style.css` in your template folder replaces the theme CSS (unless `content/global/style.css` exists).

## Template Directory Structure

```
templates/
  label/              # Label mode templates (multi-artist)
    base.njk          # Shared layout: head, hero, nav, footer, scripts
    index.njk         # Homepage: artists, releases, news, events, about
    artist.njk        # Artist page: hero, bio, gallery, events, discography
    album.njk         # Album/release page: artwork, streaming, physical, tracklist
    releases.njk      # Full release listing
    news-list.njk     # News listing with pagination
    news-article.njk  # Individual news article
    page.njk          # Static pages (imprint, contact, custom)
  artist/             # Artist mode templates (single band)
    base.njk          # Single-artist layout
    index.njk         # Homepage: bio hero + discography + shows
    album.njk         # Album page at /releases/{slug}/
    releases.njk      # Full discography
    news-list.njk     # News listing
    news-article.njk  # Individual news article
    page.njk          # Static pages
  shared/             # Reusable partials (both modes)
    release-card.njk
    artist-card.njk
    event-row.njk
    streaming-links.njk
    physical-release.njk
    newsletter-form.njk
    nav-mobile.njk
  themes/             # CSS theme files
    standard.css
    dark.css
    bandcamp.css

content/global/
  style.css           # Custom CSS (replaces theme entirely)
```

The renderer loads templates from the custom template folder (if set), the active mode directory (`label/` or `artist/`) and the `shared/` directory. Partials in `shared/` can be included from any mode template. SEO meta tags, Open Graph and JSON-LD live in each mode's `base.njk` as blocks (below).

## Template Blocks (base.njk)

Override these in child templates:

| Block | Purpose |
|---|---|
| `title` | Page `<title>` |
| `metaDescription` | Meta description |
| `ogType`, `ogTitle`, `ogDescription`, `ogImage` | Open Graph |
| `twitterTitle`, `twitterDescription`, `twitterImage` | Twitter Card |
| `jsonLd` | JSON-LD structured data |
| `hero` | Hero section (banner + logo) |
| `content` | Main page content |

## Available Variables (baseCtx)

These are available in every template:

### Site Identity

| Variable | Type | Source |
|---|---|---|
| `labelName` | string | `config.json site.name` |
| `siteUrl` | string | `config.json site.url` (with trailing slash) |
| `labelEmail` | string | `SITE_EMAIL` |
| `labelAddress` | string | `SITE_ADDRESS` |
| `labelVatId` | string | `SITE_VAT_ID` |
| `siteTagline` | string | `config.json site.tagline` (fallback `SITE_TAGLINE`) |
| `labelBandcampUrl` | string | `BANDCAMP_URL` |
| `currentYear` | number | Current year |

### Content Flags

| Variable | Type | Description |
|---|---|---|
| `hasBanner` | boolean | `assets/banner.jpg` exists |
| `hasLogo` | boolean | `assets/logo-round.png` exists |
| `hasNews` | boolean | News articles available |
| `hasEvents` | boolean | Upcoming events available |
| `showOtherLabels` | boolean | `config.json site.otherLabelContent` |

### Data Collections

| Variable | Type | Description |
|---|---|---|
| `artists` | array | All artists (sorted A-Z, no Various Artists) |
| `latestReleases` | array | Latest 16 releases for homepage |
| `totalReleases` | number | Total release count |
| `newsArticles` | array | Latest 10 news articles |
| `totalNews` | number | Total news count |
| `allEvents` | array | Next 10 upcoming events |
| `newsletter` | object | Newsletter config (provider, actionUrl, etc.) |
| `social` | object | Social media URLs |
| `extraPages` | array | Custom pages from content/pages/ |
| `mainNavPages` | array | Pages with menu: main |
| `footerNavPages` | array | Pages for footer nav |

### Social Object

```
social.bandcamp       # site.social.bandcamp, fallback BANDCAMP_URL
social.spotify
social.soundcloud
social.youtube
social.instagram
social.facebook
social.tiktok
social.twitter
social.discogs
```

All except `bandcamp` come from `site.social` in `config.json`.

### Newsletter Object

```
newsletter.provider    # "sendy", "listmonk", "keila", or ""
newsletter.actionUrl   # Server URL
newsletter.listId      # List identifier
newsletter.formId      # Keila form ID
newsletter.doubleOptIn # boolean
```

## Artist Object

Available in `artists` array and as `artist` on artist/album pages:

```
artist.name           # Display name
artist.slug           # URL slug
artist.location       # City, Country (or null)
artist.description    # Bio text from Bandcamp
artist.photo          # Photo filename (or null)
artist.coverImage     # Cover image URL
artist.topTags        # Array of top 3 genre tags (normalized)
artist.albums         # Array of album objects
artist.events         # Array of event objects
artist.streamingLinks # { spotify, appleMusic, bandcamp, ... }
artist.bandLinks      # Array of { name, url }
artist.eventLinks     # { bandsintown }
```

## Album Object

Available in `latestReleases`, `allAlbums`, and as `album` on album pages:

```
album.title           # Album title
album.slug            # URL slug
album.url             # Bandcamp URL (null for Spotify-only)
album.artwork         # Artwork path or URL
album.releaseDate     # ISO date string
album.description     # Album description
album.credits         # Credits text
album.tags            # Array of { name } tag objects
album.tracks          # Array of { name, duration, isrc }
album.videos          # Array of { url, title }
album.streamingLinks  # { spotify, appleMusic, deezer, tidal, ... }
album.physicalFormats # ["Vinyl", "CD", "Cassette"]
album.labelName       # Label name
album.upc             # UPC barcode
album.catalogNumber   # Catalog number
album.upcoming        # boolean
album.tier            # "announce", "preview", "full"
album.presaveUrl      # Pre-save link (or null)
album.albumId         # Bandcamp album ID (for embed player)
album.itemType        # "album" or "track"
```

## Event Object

```
event.date            # ISO date string
event.name            # Event/festival name
event.venueName       # Venue name
event.cityName        # City
event.countryName     # Country
event.type            # "concert" or "festival"
event.eventUrl        # Ticket/event URL
event.artistName      # Artist name (homepage events)
event.artistSlug      # Artist slug (homepage events)
```

## Custom Filters

| Filter | Usage | Description |
|---|---|---|
| `formatDate` | `{{ date \| formatDate }}` | "1 November 2026" |
| `isFuture` | `{{ date \| isFuture }}` | true if date is in the future |
| `isLocal` | `{{ url \| isLocal }}` | true if not http/https |
| `toWebp` | `{{ img \| toWebp }}` | .jpg/.png to .webp |
| `toMobileWebp` | `{{ img \| toMobileWebp }}` | .jpg to -mobile.webp |
| `urlencode` | `{{ str \| urlencode }}` | URL-encode |
| `youtubeId` | `{{ url \| youtubeId }}` | Extract YouTube video ID |
| `availableFormats` | `{{ album \| availableFormats }}` | "Vinyl, CD, Digital — Label" |
| `storeUrl` | `{{ tpl \| storeUrl(artist, album) }}` | Replace {artist}/{album} |
| `extraStoreSearchUrl` | `{{ store \| extraStoreSearchUrl(artist, album) }}` | Search URL for `content/stores.json` stores |
| `dateFormat` | `{{ date \| dateFormat }}` | Alias of `formatDate` |
| `localeNumber` | `{{ n \| localeNumber }}` | Number with thousands separators |
| `formatCredits` | `{{ album.credits \| formatCredits }}` | Normalize credits text (slashes → dashes, whitespace) |

## CSS Variables (Theme System)

All themes use CSS custom properties. Override these in `content/global/style.css`:

```css
:root {
  --page: #f4f1ea;          /* Page background */
  --body: #ffffff;          /* Content area background */
  --text: #242220;          /* Primary text color */
  --secondary: #68635d;    /* Muted text color */
  --link: #7c4e21;          /* Link and accent color */
  --nav: #efe6d3;           /* Navigation background */
  --panel: #ffffff;         /* Card/panel background */
  --panel-strong: #f1eadf; /* Highlighted panel */
  --line: #d8d0c3;          /* Border color */
  --line-strong: #bfb5a6;  /* Strong border */
  --button: #242220;        /* Button background */
  --button-text: #ffffff;   /* Button text */
  --muted-block: #ebe3d6;  /* Muted section background */
  --max-width: 1200px;     /* Content max width */
}
```

When `site.theme` is set to `bandcamp` in config.json, Bandcamp page colors override `--page`, `--text`, `--link`, etc. automatically. Manual `THEME_COLOR_*` env vars take precedence over auto-detected colors.

## Tips

- Start by copying one of the theme files from `templates/themes/` as your base
- Use browser DevTools to inspect class names on the live site
- All images have `loading="lazy"` — no need to handle lazy loading
- The `rootPath` variable handles relative URLs (use `{{ rootPath }}style.css`)
- Test with `npx serve dist` after `node generate.js`
- Custom `content/global/style.css` takes absolute precedence — the theme system is bypassed entirely
