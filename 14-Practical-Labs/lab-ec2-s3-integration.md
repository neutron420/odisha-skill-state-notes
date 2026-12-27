# Practical 3: Connect EC2 with S3 Using IAM Roles (No Access Keys)

> **End-to-End Architecture & Lab**: Securely granting an EC2 instance permission to read/write an encrypted Amazon S3 bucket via **IAM Role + IAM Instance Profile + STS temporary credentials**, verifying identity (`aws sts get-caller-identity`), testing allowed vs denied operations, and troubleshooting IAM/S3 errors.

---

## 1. Architecture & Credential Flow

```mermaid
flowchart LR
    EC2["Amazon EC2 Instance"] -->|"1. Query IMDSv2 (169.254.169.254)"| IP["IAM Instance Profile"]
    IP -->|"2. Maps 1:1 to"| Role["IAM Role (Trust: ec2.amazonaws.com)"]
    Role -->|"3. STS Short-Lived Auto-Rotated Tokens"| EC2
    EC2 -->|"4. AWS CLI / SDK uses Temp Creds + S3 Gateway Endpoint"| S3["Amazon S3 Bucket (SSE-S3 / SSE-KMS)"]
    Policy["IAM Least-Privilege Policy (PutObject, GetObject, ListBucket)"] -.->|"Attached to"| Role
```

### Why IAM Roles Beat Hardcoded Access Keys (`AKIA...`)
1. **Zero Secret Sprawl**: No `~/.aws/credentials` file stored on disk, so even if an AMI snapshot or Git commit leaks, no static access key is exposed.
2. **Automatic Hourly Rotation**: STS refreshes short-lived temporary credentials (`ASIA...`) automatically via Instance Metadata Service v2 (IMDSv2).
3. **Least Privilege & Auditing**: CloudTrail logs every S3 action tied directly to the EC2 instance's assumed-role session ID (`i-0123456789abcdef0`).

---

## 2. Step-by-Step Implementation (Steps 1–13)

### Step 1: Create Target S3 Bucket
```bash
export AWS_REGION="us-east-1"
export BUCKET_NAME="odisha-ec2-s3-lab-<COMPETITOR_ID>"

aws s3api create-bucket --bucket $BUCKET_NAME --region $AWS_REGION
aws s3api put-public-access-block --bucket $BUCKET_NAME \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket $BUCKET_NAME \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

### Step 2: Create Least-Privilege IAM Policy (`S3ReadWriteSpecificBucketPolicy`)
> Notice the deliberate omission of `s3:DeleteObject` so we can test both **allowed** (`Put`/`Get`/`List`) and **denied** (`Delete`) operations in Steps 12–13!

```bash
cat > ec2-s3-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::${BUCKET_NAME}"
    },
    {
      "Sid": "AllowReadWriteObjectsOnly",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::${BUCKET_NAME}/*"
    }
  ]
}
EOF

POLICY_ARN=$(aws iam create-policy \
  --policy-name EC2S3LabBucketPolicy \
  --policy-document file://ec2-s3-policy.json \
  --query 'Policy.Arn' --output text)
```

### Step 3–5: Create IAM Role (Trusted by EC2), Attach Policy, Create Instance Profile
- **Console note**: When creating an EC2 Role in the AWS Console (**IAM -> Roles -> Create role -> AWS service -> EC2**), AWS automatically creates an Instance Profile with the same name.
- **CLI note**: In AWS CLI, `create-role` and `create-instance-profile` are two separate calls!
  *(Competition note: If a rule says "No IAM changes beyond `LabRole`" or `game-ec2-profile` already exists, skip Steps 2–5 and attach the preconfigured profile!)*

```bash
# Trust Policy allowing EC2 service to assume this role
cat > ec2-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# 3. Create IAM Role
aws iam create-role --role-name EC2S3LabRole --assume-role-policy-document file://ec2-trust.json

# 4. Attach S3 policy (+ SSM managed policy for keyless Session Manager login!)
aws iam attach-role-policy --role-name EC2S3LabRole --policy-arn $POLICY_ARN
aws iam attach-role-policy --role-name EC2S3LabRole --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# 5. Create Instance Profile and add Role to it
aws iam create-instance-profile --instance-profile-name EC2S3LabInstanceProfile
aws iam add-role-to-instance-profile --instance-profile-name EC2S3LabInstanceProfile --role-name EC2S3LabRole
```

### Step 6: Attach IAM Instance Profile to EC2
- **Console**: EC2 Console -> select running/stopped instance -> **Actions** -> **Security** -> **Modify IAM role** -> select `EC2S3LabInstanceProfile` -> **Update IAM role**.
- **CLI**:
  ```bash
  aws ec2 associate-iam-instance-profile \
    --instance-id <INSTANCE_ID> \
    --iam-instance-profile Name=EC2S3LabInstanceProfile \
    --region $AWS_REGION
  ```
  *(Wait ~10–15 seconds for IMDSv2 propagation; if replacing an existing profile, use `replace-iam-instance-profile-association`.)*

### Step 7–13: Connect to EC2 & Run Verification + Positive/Negative Tests
Connect via SSH or SSM (`aws ssm start-session --target <INSTANCE_ID>`):

```bash
# 8. Verify IAM Identity (MUST show assumed-role/EC2S3LabRole/<INSTANCE_ID>, NEVER an IAM user!)
aws sts get-caller-identity
# Expected output:
# {
#   "UserId": "AROA...:i-0abc123def456",
#   "Account": "<ACCOUNT_ID>",
#   "Arn": "arn:aws:sts::<ACCOUNT_ID>:assumed-role/EC2S3LabRole/i-0abc123def456"
# }

# 9. Check AWS CLI version (preinstalled on Amazon Linux 2/2023; install via snap/curl on Ubuntu if missing)
aws --version

# 10. Upload a file from EC2 to S3 (SHOULD SUCCEED)
echo "Uploaded securely from EC2 using IAM Role" > file.txt
aws s3 cp file.txt s3://<BUCKET_NAME>/file.txt

# 11. List & Download from S3 to EC2 (SHOULD SUCCEED)
aws s3 ls s3://<BUCKET_NAME>/
aws s3 cp s3://<BUCKET_NAME>/file.txt ./downloaded.txt
cat ./downloaded.txt

# 12. Negative Test 1 — Attempt denied s3:DeleteObject (MUST FAIL with AccessDenied!)
aws s3 rm s3://<BUCKET_NAME>/file.txt
# Expected error: delete failed: s3://<BUCKET_NAME>/file.txt An error occurred (AccessDenied) when calling the DeleteObject operation: User: arn:aws:sts::.../i-... is not authorized to perform: s3:DeleteObject

# 13. Negative Test 2 — Attempt access to a different bucket (MUST FAIL with AccessDenied!)
aws s3 ls s3://<SOME_OTHER_BUCKET>/
```

---

## 3. Troubleshooting EC2-to-S3 Integration Errors (Step 14)

| Error / Symptom | Root Cause | Diagnostic Check | Fix |
|---|---|---|---|
| `Unable to locate credentials` on EC2 | No IAM Instance Profile attached, OR stale `~/.aws/credentials` override, OR IMDSv2 hop limit = 1 inside Docker container | `aws ec2 describe-iam-instance-profile-associations --filters Name=instance-id,Values=<ID>` | Attach Instance Profile; remove `~/.aws/credentials`; set `HttpPutResponseHopLimit=2` if inside container |
| `aws sts get-caller-identity` shows wrong user/role | Old `~/.aws/credentials` or `AWS_ACCESS_KEY_ID` env var overriding EC2 Role! | `env \| grep AWS` and `ls -la ~/.aws/` | Delete `~/.aws/credentials` and `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY` |
| `aws s3 ls` hangs / times out on private EC2 | Private subnet lacks NAT Gateway AND lacks **S3 Gateway VPC Endpoint** | Check VPC Route Table for `0.0.0.0/0 -> nat` or `pl-... -> vpce-...` | Create free **S3 Gateway Endpoint** (`com.amazonaws.us-east-1.s3`) on the subnet's Route Table! |
| `AccessDenied` on `s3:ListBucket` while `cp` works | Policy gave `arn:aws:s3:::bucket/*` only, omitting `arn:aws:s3:::bucket` | Inspect IAM policy JSON | Add `s3:ListBucket` on `"arn:aws:s3:::<BUCKET_NAME>"` |
| `AccessDenied` on `PutObject`/`GetObject` on KMS-encrypted bucket | IAM Role lacks `kms:GenerateDataKey` / `kms:Decrypt` | Check bucket default encryption (`get-bucket-encryption`) | Grant KMS permissions on the CMK in IAM Role & Key Policy |
