# Deployment (S3 + CloudFront)

## Generate and Deploy

```bash
node generate.js --deploy
```

This generates the site into `dist/`, runs the SEO check, syncs to S3, and invalidates CloudFront (if `AWS_CLOUDFRONT_DISTRIBUTION_ID` is set). Add `--check-seo` to abort the deploy when SEO issues are found.

Cache headers are set per file type: images and fonts 1 year (immutable), CSS/JS 1 week, XML/TXT/webmanifest 1 day, HTML no-cache. Files no longer in `dist/` are deleted from the bucket.

## Workspace Sync (separate from deployment)

For backing up your workspace data (cache, content, config) or working across multiple machines:

```bash
node generate.js --sync-up      # Upload workspace
node generate.js --sync-down    # Download workspace
```

Backends:

| Setting | Backend |
|---|---|
| `SYNC_BUCKET` (+ optional `SYNC_PREFIX`, `SYNC_REGION`) | S3 bucket — use a different bucket from `AWS_S3_BUCKET` (the website) |
| `SYNC_DIR` | Local or network folder |
| `sync` section in `config.json` | e.g. `{ "backend": "s3", "bucket": "...", "prefix": "", "region": "eu-central-1" }` or `{ "backend": "local", "dir": "..." }` — takes priority over env vars |

When a backend is configured, every run pulls the latest workspace first.

## Manual Deploy

```bash
node generate.js
aws s3 sync dist/ s3://your-bucket-name/ --delete
```

## S3 Bucket Settings

- Enable **Static website hosting**
- Index document: `index.html`
- Error document: `404.html`

## CloudFront Settings

- Origin: your S3 bucket website endpoint
- Default root object: `index.html`
- Custom error response: 404 → `/404.html`

## Required Env Vars

| Variable | Description |
|---|---|
| `AWS_S3_BUCKET` | S3 bucket name (website deployment) |
| `AWS_S3_REGION` | S3 bucket region (optional) |
| `AWS_CLOUDFRONT_DISTRIBUTION_ID` | CloudFront distribution ID for cache invalidation (optional) |
| `SYNC_BUCKET` / `SYNC_DIR` | Workspace sync backend (optional, separate from website) |

AWS CLI must be configured with appropriate credentials.
