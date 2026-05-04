# Content Directory

Drop files into `content/` to provide artist bios, photos, and static pages. This directory is gitignored.

## Structure

```
content/
  config.json                # Site configuration (auto-generated, source of truth)
  global/                    # Site-wide assets (logo, banner, custom CSS, favicons)
  upcoming.json              # Private Bandcamp links for unreleased albums
  redirects.json             # URL redirects (old → new)
  news/                      # News articles
  pages/                     # Static pages (about, imprint, contact, etc.)
  {artist-slug}/
    bio.md                   # Artist biography (Markdown)
    bio.docx                 # Artist biography (Word, auto-converted)
    photo.jpg                # Main artist photo
    tourdates.json           # Manual tour dates
    images/                  # Gallery photos (lightbox on artist page)
    {album-slug}/
      artwork.jpg            # Album artwork override
      videos.json            # YouTube videos
      stores.json            # Custom store links or { "hidePhysical": true }
      reviews.md             # Press quotes
```

Note: In v5, `artists.json`, `compilations.json`, `youtube.json`, and `stores.json` are replaced by `config.json`. Use `--migrate` to convert.

## Album Videos

Create `content/{artist-slug}/{album-slug}/videos.json`:

```json
[
  { "url": "https://www.youtube.com/watch?v=XXXXXXXXXXX", "title": "Official Music Video" },
  { "url": "https://youtu.be/XXXXXXXXXXX", "title": "Live at Venue Name" }
]
```

## Album Reviews

Create `content/{artist-slug}/{album-slug}/reviews.md`:

```markdown
> "A stunning debut that blends post-punk energy with darkwave atmospherics."
> — *Some Music Magazine*
```

## Tour Dates

Create `content/{artist-slug}/tourdates.json`:

```json
[
  { "date": "2026-07-15", "venue": "Kulturhaus", "city": "Berlin", "country": "DE", "url": "https://tickets.example.com/123" }
]
```

Past dates are automatically filtered out. Events on the current day are still shown.

## Custom Store Links

Per-album: `content/{artist-slug}/{album-slug}/stores.json`:

```json
[
  { "store": "rough-trade", "label": "Buy at Rough Trade", "icon": "fa-solid fa-store", "url": "https://www.roughtrade.com/products/xyz" }
]
```

Hide physical section: `{ "hidePhysical": true }`

## Extra Search Stores

Global search-based stores in `content/stores.json`:

```json
[
  { "id": "poponaut", "label": "Search on Poponaut", "icon": "fa-solid fa-store", "url": "https://www.poponaut.de/advanced_search_result.php", "method": "POST", "params": { "keywords": "{artist} {album}" } }
]
```

## Artist Links Override

Create `content/{artist-slug}/links.json`:

```json
{
  "social": { "instagram": "https://instagram.com/..." },
  "streaming": { "tidal": "https://tidal.com/browse/artist/..." },
  "websites": [{ "name": "Official Website", "url": "https://example.com" }]
}
```

## Upcoming Releases

`content/upcoming.json`:

```json
{
  "artist-slug": ["https://bandcamp.com/private/XXXXXXXXXX"]
}
```

## Compilations

Compilations are configured in `config.json` under the `compilations` key:

```json
"compilations": {
  "various-artists": {
    "album-slug": "https://open.spotify.com/album/..."
  }
}
```

Copy the Spotify album link from the Spotify app and paste it as the value.

## News Articles

Files in `content/news/{year}/MM-DD-slug.md` with optional front-matter:

```yaml
---
title: Welcome to Our New Website
excerpt: Custom excerpt text
image: welcome.jpg
---
```

## Static Pages

Any `.md` or `.docx` in `content/pages/` becomes a page at `/{slug}/`. By default, pages appear as footer links.

### Menu Placement

To put a page in the **main navigation** (top menu), add frontmatter:

```markdown
---
title: About
menu: main
---

Your content here...
```

| Frontmatter | Placement |
|-------------|-----------|
| `menu: main` | Top navigation bar |
| `menu: footer` | Footer links (default) |
| No frontmatter | Footer links |

For `.docx` files (which can't have frontmatter), configure menu placement in `config.json`:

```json
"pages": {
  "about": { "menu": "main" },
  "imprint": { "menu": "footer" }
}
```

The `config.json` setting takes precedence over frontmatter.

### Built-in Pages

- `about.md` — rendered as the "About" section on the homepage AND as a standalone page
- `imprint.md` — legal imprint (footer)
- `contact.md` — contact page (footer)

## Word Document Support

Drop `.docx` files anywhere `.md` is expected. Auto-converted on every `node generate.js` run.
