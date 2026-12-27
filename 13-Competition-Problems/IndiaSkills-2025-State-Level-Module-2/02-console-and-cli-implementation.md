# IndiaSkills 2025 — State Level Module 2: Console & CLI Complete Implementation

> Follow EITHER the AWS Console steps OR the complete AWS CLI runbook (and save your executed commands as your competition runbook!).

---

## 1. Architecture Diagram

```mermaid
flowchart LR
    Src["Source S3 Path-Style URL (public-assets-<org>/mywebsite/package.zip)"] -->|"1. curl / Invoke-WebRequest"| Local["Local Workstation (Extract & Replace COMPETITOR_ID_HERE)"]
    Local -->|"2. aws s3 sync (Content-Type Preserved)"| Target["Target S3 Bucket: state-static-<competitor-id> (us-east-1)"]
    Target -->|"SSE-S3 + Versioning + Lifecycle assets/->IA 30d + Tags"| Config["Hygiene Controls"]
    Viewer["Jury / Public Browser"] -->|"HTTP GET http://state-static-<id>.s3-website-us-east-1.amazonaws.com"| Target
```

---

## 2. Complete AWS CLI Runbook (Recommended Fastest Path)

> **Remember**: Do NOT touch IAM! Run using your existing AWS CLI session / CloudShell / EC2 `LabRole` in `us-east-1`.

```bash
# ==========================================
# VARIABLES (EDIT THESE TWO LINES ONLY!)
# ==========================================
export COMP_ID="<YOUR_COMPETITOR_ID>"        # e.g., odisha01 (lowercase, DNS-safe!)
export ORG="<YOUR_GIVEN_ORG_HINT>"           # e.g., given <org> in prompt/brief
export AWS_REGION="us-east-1"
export BUCKET="state-static-${COMP_ID}"

# 1. Reconstruct Path-Style Source URL, Download & Extract
SRC_URL="https://s3.${AWS_REGION}.amazonaws.com/public-assets-${ORG}/mywebsite/package.zip"
mkdir -p ./site-build && cd ./site-build
curl -fSL "$SRC_URL" -o package.zip
unzip -o package.zip

# 2. Replace COMPETITOR_ID_HERE in HTML files (verify exact filenames first!)
ls -la
grep -rn "COMPETITOR_ID_HERE" .
find . -type f -name "*.html" -exec sed -i "s/COMPETITOR_ID_HERE/${COMP_ID}/g" {} +
# Verify replacement succeeded (zero remaining placeholders):
grep -rn "COMPETITOR_ID_HERE" . || echo "Replacement verified!"

# 3. Create Target Bucket in us-east-1
aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION"

# 4. Enforce BucketOwnerEnforced (ACLs disabled) & Safe Block Public Access for Website Hosting
# Note: Static website hosting needs public Bucket Policy READ; keep ACL blocks TRUE!
aws s3api put-bucket-ownership-controls --bucket "$BUCKET" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'

aws s3api put-public-access-block --bucket "$BUCKET" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false"

# 5. Enable Default Encryption (SSE-S3 / AES256)
aws s3api put-bucket-encryption --bucket "$BUCKET" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

# 6. Enable Versioning
aws s3api put-bucket-versioning --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled

# 7. Configure Lifecycle Rule: Transition "assets/" to STANDARD_IA after 30 days
cat > lifecycle.json << 'EOF'
{
  "Rules": [
    {
      "ID": "AssetsToStandardIA30Days",
      "Filter": { "Prefix": "assets/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" }
      ]
    }
  ]
}
EOF
aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET" \
  --lifecycle-configuration file://lifecycle.json

# 8. Add Mandatory Tags (env=state-level, owner=<competitor-id>)
aws s3api put-bucket-tagging --bucket "$BUCKET" \
  --tagging "TagSet=[{Key=env,Value=state-level},{Key=owner,Value=${COMP_ID}}]"

# 9. Enable Static Website Hosting (index.html / error.html)
aws s3 website "s3://${BUCKET}/" --index-document index.html --error-document error.html

# 10. Upload Website Files (Exclude local package.zip/lifecycle.json!)
# aws s3 sync auto-detects MIME Content-Type for .html, .css, .js, .png, .jpg, .svg
aws s3 sync . "s3://${BUCKET}/" --exclude "package.zip" --exclude "lifecycle.json" --exclude "policy.json"

# 11. Apply Least-Privilege Public Read Bucket Policy (s3:GetObject ONLY!)
cat > policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObjectForStaticWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET}/*"
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://policy.json

# 12. Print Exact Website Endpoint URL for Submission
echo "SUBMIT URL: http://${BUCKET}.s3-website-${AWS_REGION}.amazonaws.com"
```

### Windows PowerShell Equivalent for Steps 1–2 (Download, Unzip & Replace)
```powershell
$CompId = "<YOUR_COMPETITOR_ID>"
$Org = "<YOUR_GIVEN_ORG_HINT>"
$SrcUrl = "https://s3.us-east-1.amazonaws.com/public-assets-$Org/mywebsite/package.zip"

New-Item -ItemType Directory -Force -Path ".\site-build" | Out-Null
Set-Location ".\site-build"
Invoke-WebRequest -Uri $SrcUrl -OutFile "package.zip"
Expand-Archive -Path "package.zip" -DestinationPath "." -Force

Get-ChildItem -Filter "*.html" -Recurse | ForEach-Object {
    (Get-Content $_.FullName -Raw) -replace 'COMPETITOR_ID_HERE', $CompId | Set-Content $_.FullName -NoNewline
}
```

---

## 3. Complete AWS Console Step-by-Step Guide

1. Download `https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip` in your browser/terminal, extract it locally, open `index.html` (and any other `.html` files) in a text editor, replace `COMPETITOR_ID_HERE` with `<competitor-id>`, and save.
2. Open **AWS Console** -> verify Region **`N. Virginia (us-east-1)`** -> search **S3** -> **Create bucket**.
3. Bucket name: **`state-static-<competitor-id>`**; Region: **`us-east-1`**.
4. **Object Ownership**: Keep **ACLs disabled (recommended)**.
5. **Block Public Access**: Uncheck **Block all public access**, keep the top two ACL boxes checked, and **uncheck** ONLY the two Bucket Policy boxes (`Block public access ... through new public bucket policies` and `... any public bucket policies`). Check the acknowledgment box.
6. **Bucket Versioning**: Select **Enable**.
7. **Tags**: Click **Add tag** twice: `env` = `state-level`, and `owner` = `<competitor-id>`.
8. **Default encryption**: Keep **Amazon S3 managed keys (`SSE-S3`)** enabled -> **Create bucket**.
9. Open the bucket -> **Properties** tab -> scroll to **Static website hosting** -> **Edit** -> **Enable** -> Hosting type: **Host a static website** -> Index document: **`index.html`**, Error document: **`error.html`** -> **Save changes**. Copy the **Bucket website endpoint** (`http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com`).
10. Open **Permissions** tab -> **Bucket policy** -> **Edit** -> paste the `s3:GetObject` policy for `arn:aws:s3:::state-static-<competitor-id>/*` -> **Save changes**.
11. Open **Management** tab -> **Create lifecycle rule** -> Rule name: `assets-to-ia-30d` -> **Limit the scope** -> Prefix: **`assets/`** -> Check **Transition current versions of objects between storage classes** -> **Standard-IA** after **`30`** days -> **Create rule**.
12. Open **Objects** tab -> **Upload** -> drag all extracted folders/files (`index.html`, `error.html`, `assets/`, CSS, images — NOT `package.zip`!) -> **Upload**.
13. Verify MIME `Content-Type` on `index.html` (`text/html`), `.css` (`text/css`), `.png`/`.jpg` (`image/png`/`image/jpeg`) under Object **Properties** -> **Metadata**.
