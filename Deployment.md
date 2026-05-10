# Deployment (S3 + CloudFront)

## Generate and Deploy

```bash
node generate.js --deploy
```

This generates the site into `dist/`, syncs to S3, and invalidates CloudFront.

## Workspace Sync (separate from deployment)

For backing up your workspace data (cache, content, config) or working across multiple machines:

```bash
node generate.js --sync-up      # Upload workspace to S3
node generate.js --sync-down    # Download workspace from S3
```

Requires `STORAGE_S3_BUCKET` in `.env`. This is a different bucket from `AWS_S3_BUCKET` (which is for the website).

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
| `AWS_CLOUDFRONT_DISTRIBUTION_ID` | CloudFront distribution ID for cache invalidation |
| `STORAGE_S3_BUCKET` | S3 bucket for workspace sync (separate from website) |

AWS CLI must be configured with appropriate credentials.
