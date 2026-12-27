# Category F — IAM & Security Services

Complete documentation for AWS Identity & Access Management, cryptographic key management, secrets, parameter store/session manager, TLS certificates, perimeter DDoS/WAF protection, threat detection, continuous auditing, and vulnerability scanning.

## Documents in This Category

1. [IAM Users](./iam-users.md) — Human identities, MFA, why static IAM keys fail competition/production audits
2. [IAM Groups](./iam-groups.md) — Team permission bundling and RBAC scaling
3. [IAM Roles](./iam-roles.md) — STS temporary credentials, `LabRole`, `HengHaTeamRole`, `game-*` roles
4. [IAM Policies](./iam-policies.md) — JSON policy syntax, evaluation logic, Explicit Deny, Condition keys, Permission Boundaries
5. [IAM Instance Profiles](./iam-instance-profiles.md) — EC2 Role container, IMDSv2 credential flow, CLI vs Console differences
6. [IAM Trust Policies](./iam-trust-policies.md) — `AssumeRole` trust principals (Service, Account, OIDC, SAML), ExternalId, confused deputy
7. [AWS KMS](./aws-kms.md) — AWS-managed vs CMK keys, Key Policies, annual rotation, envelope encryption, `State M1 S1-14`
8. [AWS Secrets Manager](./aws-secrets-manager.md) — Automated RDS/Aurora credential rotation, ECS/Lambda retrieval
9. [AWS Systems Manager](./aws-systems-manager.md) — **Parameter Store** (Intelligent-Tiering `WSC2024 F1`!), **Session Manager** (replacing SSH!), Patch Manager
10. [AWS Certificate Manager (ACM)](./aws-certificate-manager.md) — Free managed TLS certs (`us-east-1` for CloudFront, regional for ALB/API Gateway)
11. [AWS WAF](./aws-waf.md) — Managed SQLi/XSS rule groups, rate limiting, false-positive tuning (`District M2 B26`, `WSC2024 C1`)
12. [AWS Shield](./aws-shield.md) — Standard (automatic L3/L4) vs Advanced DDoS mitigation & DRT
13. [Amazon GuardDuty](./amazon-guardduty.md) — Continuous threat detection, detector tagging & **S3 Finding Export (`WSC2024 F2` 2.00 marks!)**
14. [AWS Security Hub](./aws-security-hub.md) — Centralized CIS / FSBP compliance posture aggregation
15. [AWS CloudTrail](./aws-cloudtrail.md) — Management/Data events, **Org Trail + Log File Validation** (`District M2 B22`, `State M1 S1-22`)
16. [AWS Config](./aws-config.md) — Resource configuration history, managed compliance rules, auto-remediation
17. [Amazon Inspector](./aws-inspector.md) — Automated vulnerability scanning for EC2 (SSM), ECR container images, and Lambda

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Master README](../README.md)
