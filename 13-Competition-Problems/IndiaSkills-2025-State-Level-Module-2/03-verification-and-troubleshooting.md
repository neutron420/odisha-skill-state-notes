# IndiaSkills 2025 — State Level Module 2: Verification & Troubleshooting

## 1. Automated Jury Pre-Check Script (Run Before Submitting!)

```bash
export BUCKET="state-static-<YOUR_COMPETITOR_ID>"
export AWS_REGION="us-east-1"

echo "=== 1. Tags ==="
aws s3api get-bucket-tagging --bucket "$BUCKET"

echo "=== 2. Encryption ==="
aws s3api get-bucket-encryption --bucket "$BUCKET"

echo "=== 3. Versioning ==="
aws s3api get-bucket-versioning --bucket "$BUCKET"

echo "=== 4. Lifecycle ==="
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET"

echo "=== 5. Public Access Block & Policy ==="
aws s3api get-public-access-block --bucket "$BUCKET"
aws s3api get-bucket-policy --bucket "$BUCKET"

echo "=== 6. Static Website Config ==="
aws s3api get-bucket-website --bucket "$BUCKET"

echo "=== 7. Content-Type Headers ==="
aws s3api head-object --bucket "$BUCKET" --key index.html --query '{ContentType:ContentType,SSE:ServerSideEncryption}'

echo "=== 8. Live HTTP Verification ==="
URL="http://${BUCKET}.s3-website-${AWS_REGION}.amazonaws.com"
curl -sI "$URL"
curl -s "$URL" | grep -i "<YOUR_COMPETITOR_ID>"
```

---

## 2. Final Evaluation Checklist (Exact Jury Items from Page 4)
- [ ] **Bucket name**: Exactly `state-static-<competitor-id>` in `us-east-1`
- [ ] **Tags**: `env=state-level` AND `owner=<competitor-id>`
- [ ] **Default encryption**: `SSE-S3` (`AES256`) enabled
- [ ] **Versioning**: `Status: Enabled`
- [ ] **Lifecycle rule**: Prefix `assets/` transitions to `STANDARD_IA` at `30` days
- [ ] **Block Public Access**: ACLs blocked; Bucket Policy allowed for static site
- [ ] **Bucket Policy**: Allows `s3:GetObject` on `arn:aws:s3:::state-static-<competitor-id>/*`
- [ ] **Website Endpoint**: `http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com` returns `200 OK`, CSS/images render (`Content-Type` valid), `error.html` works on missing path, and modified HTML shows `<competitor-id>`
- [ ] **Zero IAM changes** made beyond `LabRole`

---

## 3. Common Troubleshooting
| Symptom | Root Cause | Fix |
|---|---|---|
| Browser downloads `index.html` or CSS fails to style page | `Content-Type` set to `binary/octet-stream` instead of `text/html` / `text/css` | Re-upload with `--content-type text/css --metadata-directive REPLACE` or fix Metadata in S3 Console |
| `403 Forbidden` when opening website URL | `BlockPublicPolicy` still `true`, OR Bucket Policy `Resource` lacks `/*`, OR `index.html` is inside a subfolder (`mywebsite/index.html`)! | Check `aws s3 ls s3://$BUCKET/` — `index.html` must be at **root** of bucket! Fix BPA policy flags & `/*` resource ARN |
| `404 Not Found` on `package.zip` download | Wrong `<org>` value or virtual-hosted vs path-style mismatch | Confirm exact `<org>` string and path-style `https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip` |
| `https://...s3-website...` fails TLS handshake | S3 Website Endpoints only speak **HTTP** (`http://`), not HTTPS | Submit `http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com` |
