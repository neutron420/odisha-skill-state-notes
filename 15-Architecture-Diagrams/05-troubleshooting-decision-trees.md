# 05 — AWS Troubleshooting Decision Trees

## Decision Tree 1: EC2 Connection Timeout vs Permission Denied

```mermaid
flowchart TD
    Start["EC2 Connection Fails"] --> Type{"Error Type?"}
    Type -->|"Connection Timed Out"| T1{"Instance Running + 2/2 Checks?"}
    T1 -->|"No"| FixState["Wait / Start / Check Status Logs"]
    T1 -->|"Yes"| T2{"Public IP + Subnet RT -> IGW?"}
    T2 -->|"No"| FixRT["Attach IGW + Add 0.0.0.0/0 -> IGW (or Use SSM!)"]
    T2 -->|"Yes"| T3{"SG Allows TCP 22 from My IP AND NACL Allows 22 + 1024-65535?"}
    T3 -->|"No"| FixSG["Fix SG / NACL Rules"]
    T3 -->|"Yes"| FixLocal["ISP Blocks Port 22 -> Use SSM Session Manager"]
    Type -->|"Permission Denied (publickey)"| P1{"Correct Username (ec2-user vs ubuntu)?"}
    P1 -->|"No"| FixUser["Use ec2-user (AL2/AL2023) or ubuntu (Ubuntu)"]
    P1 -->|"Yes"| P2{"Matching .pem Key + chmod 400 / icacls?"}
    P2 -->|"No"| FixKey["Fix Private Key File / Permissions"]
    P2 -->|"Yes"| FixAuth["Inspect ~/.ssh/authorized_keys via SSM / Serial Console"]
```

## Decision Tree 2: S3 / CloudFront `403 AccessDenied`

```mermaid
flowchart TD
    CF403["403 AccessDenied"] --> Path{"Origin Type?"}
    Path -->|"CloudFront + Private S3"| CF1{"Origin Uses S3 REST Endpoint + OAC?"}
    CF1 -->|"No"| FixOrigin["Switch from Website Endpoint to REST + Attach OAC"]
    CF1 -->|"Yes"| CF2{"Bucket Policy Allows cloudfront.amazonaws.com + AWS:SourceArn?"}
    CF2 -->|"No"| FixPolicy["Apply Exact Distribution SourceArn Policy"]
    CF2 -->|"Yes"| CF3{"Root / Fails Only? Or KMS Key?"}
    CF3 -->|"Root / Fails"| FixRoot["Set DefaultRootObject = index.html"]
    CF3 -->|"SSE-KMS"| FixKMS["Grant cloudfront.amazonaws.com kms:Decrypt in Key Policy"]
    Path -->|"Direct S3 Bucket API / Static"| S31["Check Explicit Deny, Block Public Access, IAM + Bucket Policy, KMS"]
```
