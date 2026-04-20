# Subscriber Import

Import subscriber data from CSV files into your newsletter provider. Supports Sendy, Listmonk, and Keila.

## Overview

The importer uses a two-step approach:

1. **Bandcamp first** - Bandcamp mailing list CSVs (detected automatically by the `num purchases` column) are processed first as the primary data source
2. **Secondary sources** - Sendy, Listmonk, Keila, Mailchimp exports enrich and update existing contacts, and add new contacts (website subscribers)

## Usage

```bash
# Import all CSVs from a directory
node generate.js --import-subscribers content/newsletter/import/samples

# Import a single file
node generate.js --import-subscribers path/to/subscribers.csv

# Dry run (preview only, no API calls)
node generate.js --import-subscribers content/newsletter/import/samples --dry-run

# Split into subscriber/customer lists or segments
node generate.js --import-subscribers content/newsletter/import/samples --split-customers --create-list "Newsletter"
```

## CLI Flags

| Flag | Description |
|---|---|
| `--import-subscribers [path]` | Import CSV files. Default: `{contentDir}/newsletter/import/` |
| `--split-customers` | Split into subscriber/customer lists (Listmonk) or segments (Keila) |
| `--create-list <name>` | Auto-create list (Listmonk) or segment (Keila) |
| `--list <id>` | Target list/segment ID override |
| `--tag <tag>` | Tag contacts with a source label (Keila only) |
| `--active-only` | Only import active subscribers |
| `--dry-run` | Preview without API calls |

## Supported CSV Formats

The importer auto-detects columns from Bandcamp, Sendy, Listmonk, Keila, and Mailchimp exports. Customer detection uses Bandcamp's `num purchases` column or Sendy's `Kundennummer` column.

## Provider Behavior

### Listmonk
- Creates lists with double opt-in (for future signups)
- Imported subscribers are preconfirmed - no confirmation emails sent
- `--split-customers` creates two separate lists
- Bounced contacts marked as blocklisted

### Keila
- All contacts go into one pool
- `--split-customers` creates two segments with `data.source` tag filters
- Tags stored in contact `data.source` array
- Duplicate contacts get tags appended and status downgraded if more restrictive
- Names enriched on re-import (proper case normalization, longer names preferred)

### Sendy
- Sequential POST to `/subscribe` endpoint
- Unsubscribed contacts: subscribe then unsubscribe
- Bounced contacts skipped (Sendy manages bounces internally)

## Name Handling

- Proper case normalization: `john doe` -> `John Doe`, `JEAN-PIERRE` -> `Jean-Pierre`
- Spam bot names filtered (random strings, hash-like tokens)
- Only first names sent to Listmonk and Sendy
- On re-import: existing contacts get case-normalized and improved names

## Status Mapping

- **active** (subscribed, enabled, empty) - imported normally
- **unsubscribed** - preserved per provider
- **bounced** (blocklisted, unreachable) - preserved per provider
- **unconfirmed** - always skipped (no GDPR consent)

## Environment Variables

Uses the same `NEWSLETTER_*` env vars as the signup form. See [[Configuration]] for details.

## Testing

A Docker test stack is available:

```bash
docker compose -f docker-compose.newsletter-test.yml up -d
```

- Listmonk: http://localhost:9000
- Keila: http://localhost:4000
- Mailpit: http://localhost:8025
