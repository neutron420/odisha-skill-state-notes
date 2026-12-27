# WSC2024 TP53 Day 3 — Module 2 Quest: Security Chaos

- **Official Source**: [WSC2024_TP53_day3_actual_en.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day3_actual_en.pdf) (Page 11) + `CIS Marking Scheme Import` (`C3`, `E3`, `F3`, `G4`)
- **Region**: **`us-east-1`**

---

## 1. Quest Objectives
ABC Company launched an **Amazon EC2 POC web application**. Because Quest presents all tasks simultaneously and grades via **ScoreEvents** + automated checks (`Task 1` Sustainability, `Task 2` Performance Efficiency, `Task 3` Security), execute all 3 pillars cleanly:

```mermaid
flowchart LR
    User["Client / Scorer"] -->|"HTTPS / HTTP"| ALB_or_CF["ALB / CloudFront + WAF (If Applicable)"]
    ALB_or_CF -->|"Restricted App Port Only"| EC2["Hardened EC2 Instance (IMDSv2 + Encrypted EBS + SSM)"]
    EC2 -->|"Unified CW Agent"| CWLogs["CloudWatch Logs (App + System + Auth)"]
    VPC["VPC Flow Logs"] --> CWLogs
    CT["AWS CloudTrail"] --> S3["Encrypted S3 Audit Bucket"]
    CWLogs --> Alarms["CloudWatch Alarms (Availability / 5XX / StatusCheck)"] --> SNS["Amazon SNS"]
```

---

## 2. Hardening, Logging & Availability Runbook

### Pillar 1: Security Hardening (Task 3 / `C3`)
1. **Audit Security Groups**:
   - Remove ANY **`0.0.0.0/0` SSH (`22`)** or broad management port rules (`3389`, `3306`, `5432`)!
   - Restrict EC2 SG inbound strictly to the Load Balancer SG (or required web port) and manage EC2 via **AWS Systems Manager Session Manager** (`AmazonSSMManagedInstanceCore`).
2. **Enforce IMDSv2 on EC2**:
   ```bash
   aws ec2 modify-instance-metadata-options --instance-id <EC2_ID> --http-tokens required --http-endpoint enabled --region us-east-1
   ```
3. **Verify EBS Volume Encryption & Default EBS Encryption**:
   ```bash
   aws ec2 enable-ebs-encryption-by-default --region us-east-1
   ```
   *(If root/data EBS volume is unencrypted, snapshot -> copy encrypted snapshot -> replace volume/AMI if needed by Quest task).*
4. **Apply Least-Privilege IAM Role** (remove `AdministratorAccess` or wildcard `*` policies if a broad role was attached!).
5. **Enable AWS CloudTrail + VPC Flow Logs + GuardDuty** (verify S3 bucket encryption + Block Public Access).

### Pillar 2: Extensive Logging (OS, Web, VPC, API Audit)
1. **VPC Flow Logs**: Enable `ALL` traffic Flow Logs for the POC VPC -> CloudWatch Logs group (`/vpc/quest-flow-logs`).
2. **CloudWatch Unified Agent on EC2** (install & stream `/var/log/messages`, `/var/log/secure`, web server `access_log` & `error_log` + Memory & Disk metrics to CloudWatch).
3. **CloudTrail**: Ensure multi-region trail with log file validation is active and writing to an encrypted S3 bucket.

### Pillar 3: Availability Monitoring, Performance & Sustainability (`Task 1` & `Task 2`)
1. **CloudWatch Alarms + SNS**:
   - Alarm 1: `StatusCheckFailed >= 1` for 1 period -> SNS notification.
   - Alarm 2: `CPUUtilization > 80%` (or ALB `HTTPCode_Target_5XX_Count` / `UnHealthyHostCount`) -> SNS notification.
   - Alarm 3: CloudWatch Logs Metric Filter on HTTP `500`/`502`/`503` errors -> Alarm!
2. **Availability & Performance Fixes**:
   - Ensure web service (`nginx`/`httpd`/app) is `systemctl enable --now`, binds `0.0.0.0`, passes health checks rapidly (`ScoreEvents`), and uses right-sized `gp3` storage / S3 lifecycle / ALB or CloudFront caching where applicable.
