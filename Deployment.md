# Deployment (S3 + CloudFront)

## Generate and Deploy

```bash
node generate.js --deploy
```

This generates the site into `dist/`, syncs to S3, and invalidates CloudFront.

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
| `AWS_S3_BUCKET` | S3 bucket name |
| `AWS_S3_REGION` | S3 bucket region (optional) |
| `AWS_CLOUDFRONT_DISTRIBUTION_ID` | CloudFront distribution ID for cache invalidation |

AWS CLI must be configured with appropriate credentials.
