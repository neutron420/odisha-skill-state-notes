# IndiaSkills 2025 — State Level Module 2: Problem, Requirements & URL Derivation

- **Official Source PDF**: [State-Level-Module-2.pdf](../00-Source-Documents/IndiaSkills-2025/State-Level-Module-2.pdf)
- **Task Type**: Hands-On Amazon S3 Static Website Build & Storage Hygiene

---

## 1. Exact Requirements Checklist

| # | Official Requirement | Exact Value / Rule |
|---|---|---|
| **1** | **AWS Region** | `us-east-1` (`N. Virginia`) — strictly mandatory |
| **2** | **IAM Constraint** | **Console / CLI only — NO IAM changes beyond the provided `LabRole`** |
| **3** | **Source Package Hints** | Region: `us-east-1`, Bucket pattern: `public-assets-<org>`, Folder: `mywebsite`, Object base: `package`, Type: `.zip` |
| **4** | **URL Format** | Reconstruct using **standard S3 path-style URL format** |
| **5** | **Personalization** | Replace `COMPETITOR_ID_HERE` inside HTML file with your actual competitor ID |
| **6** | **Target Bucket Name** | `state-static-<competitor-id>` (exact lowercase string) |
| **7** | **Static Website Hosting** | Enable S3 Static Website Hosting: Index = `index.html`, Error = `error.html` |
| **8** | **Content & MIME Types** | Upload modified HTML, CSS, images, and assets with valid `Content-Type` headers so CSS & images render properly |
| **9** | **Public Access & Policy** | Configure Block Public Access + Bucket Policy safely for public static website hosting |
| **10** | **Default Encryption** | `SSE-S3` (`AES256`) enabled |
| **11** | **Versioning** | Enabled |
| **12** | **Lifecycle Rule** | Transition objects under prefix **`assets/`** to **Infrequent Access (`STANDARD_IA`)** after **`30` days** |
| **13** | **Mandatory Bucket Tags** | `env=state-level`, `owner=<competitor-id>` |
| **14** | **Final Submission** | Public **S3 static website URL** rendering the modified page + runbook of commands used |

---

## 2. Step-by-Step Source URL Derivation

Given pieces:
- Region hint: `us-east-1`
- Bucket pattern hint: `public-assets-<org>` *(replace `<org>` with the organization string given in your competition environment/brief, e.g., `indiskills` or `odisha`)*
- Folder: `mywebsite`
- Object base name: `package`
- Archive type: `.zip`

**Standard S3 Regional Path-Style URL**:
```text
https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip
```
*(Note: Legacy global path-style for `us-east-1` is `https://s3.amazonaws.com/public-assets-<org>/mywebsite/package.zip`. Notice that path-style puts the bucket name AFTER the domain slash `/`, unlike virtual-hosted style `https://<bucket>.s3.us-east-1.amazonaws.com/...`!)*

**Target Static Website URL (Submitted Answer)**:
```text
http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com
```
*(Notice **`http://`** and **`.s3-website-us-east-1.amazonaws.com`** — S3 Static Website Hosting endpoints do NOT support HTTPS directly without CloudFront!)*

## Next Documents
- [02 — Console & CLI Complete Implementation Runbook](./02-console-and-cli-implementation.md)
- [03 — Verification & Troubleshooting](./03-verification-and-troubleshooting.md)
