# Utility Scripts

Standalone scripts in `scripts/` for tasks outside the main generation pipeline.

## SEO Check

Validates the generated site for SEO basics.

```bash
node scripts/check-seo.js
```

Checks all `dist/` pages for:
- Meta description
- Open Graph tags (og:title, og:description, og:image)
- Twitter Card meta tags
- Canonical URL
- JSON-LD structured data
- HTML lang attribute
- Sitemap.xml URL count
- Robots.txt sitemap reference

## Update LSG Website

Parses `CHANGELOG.md` and updates the changelog section on the gh-pages landing page.

```bash
node scripts/update-lsg-site.js
```

Handles branch switching, stashing, commit and push automatically. Only needed by project maintainers.
