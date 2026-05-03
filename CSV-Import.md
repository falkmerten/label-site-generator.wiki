# CSV Import (Bandcamp Digital Export)

Import metadata from a Bandcamp digital catalog CSV export to fill UPC and ISRC gaps.

## Setup

1. In your Bandcamp backend, go to **Tools → Digital Catalog Report → Export**
2. Place the downloaded CSV file in `private/imports/`

The generator auto-detects `*_digital.csv` files during first run and prompts you.

## Modes

### Gap Analysis (read-only)

```bash
node generate.js --analyze-csv import/digital-catalog.csv
```

Writes a detailed markdown report to `import/reports/`.

### Gap Filling

```bash
node generate.js --fill-gaps import/digital-catalog.csv
```

Backfills missing UPC, catalog number, Bandcamp ID, release date, ISRC from CSV. Only writes to fields that are `null` or missing — existing enriched data is never overwritten.

### Full Import

```bash
node generate.js --import-csv import/digital-catalog.csv --roster-source cache
node generate.js --import-csv import/digital-catalog.csv --roster-source api
```

Bootstraps a new cache entirely from CSV.

## Flags

| Flag | Description |
|---|---|
| `--analyze-csv <path>` | Compare CSV against cache, print gap report |
| `--fill-gaps <path>` | Fill missing fields from CSV |
| `--import-csv <path>` | Bootstrap cache from CSV (requires `--roster-source`) |
| `--roster-source <cache\|api>` | Where to get the active artist roster |
| `--dry-run` | Preview changes without writing to cache |

## Typical Workflow

```bash
node generate.js --analyze-csv import/digital-catalog.csv
node generate.js --fill-gaps import/digital-catalog.csv --dry-run
node generate.js --fill-gaps import/digital-catalog.csv
node generate.js
```
