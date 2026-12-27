# Troubleshooting: CloudFront `403`, `404`, and Stale Cache Issues

- **Symptom**: CloudFront returns `403 AccessDenied`, `404 NotFound` on SPA routes, or serves outdated HTML/JS after uploading new files to S3.
- **Diagnosis**: Inspect Origin domain format (REST vs Website!), Origin Access Control (OAC) attachment, `DefaultRootObject`, S3 Bucket Policy `AWS:SourceArn`, SSE-KMS policy, and `X-Cache` response headers.
- **Diagnostic Commands**:
  ```bash
  aws cloudfront get-distribution --id <DIST_ID> --query "Distribution.{Status:Status,Domain:DomainName,DefaultRoot:DistributionConfig.DefaultRootObject,Origins:DistributionConfig.Origins.Items}"
  aws s3api get-bucket-policy --bucket <BUCKET>
  curl -sI "https://<DIST_DOMAIN>/"
  ```
- **Root Causes & Fixes**:
  1. **`403` on root `/` only (`/index.html` works)**: `DefaultRootObject` is empty -> set `DefaultRootObject` to `index.html`.
  2. **`403` across all files**: Origin mistakenly points to S3 **Website Endpoint** (incompatible with OAC!) OR Bucket Policy omits `cloudfront.amazonaws.com` + `AWS:SourceArn` OR objects encrypted with **SSE-KMS** without granting `cloudfront.amazonaws.com` `kms:Decrypt` in CMK Key Policy!
  3. **`403`/`404` on React/Angular/Vue SPA sub-paths**: S3 returns `403` when key doesn't exist (since OAC lacks `s3:ListBucket`) -> configure CloudFront **Custom Error Responses** mapping `403` and `404` -> `/index.html` (`200 OK`).
  4. **Stale content (`X-Cache: Hit from cloudfront`)**: Run `aws cloudfront create-invalidation --distribution-id <DIST_ID> --paths "/*"` (or version filenames).
- **Verification**: `curl -sI https://<DIST_DOMAIN>/` returns `HTTP/2 200`, while direct S3 URL `https://<BUCKET>.s3.us-east-1.amazonaws.com/index.html` remains `403 AccessDenied`.
