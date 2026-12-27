# Preparation & Build Roadmap

## Part 1: Repository Construction Phases (13-Phase Plan)

| Phase | Scope | Status | Verification Gate |
|---|---|---|---|
| **Phase 1** | Inspect workspace, import PDFs/XLSX, extract requirements & scoring math | **Done** | [00-Competition-Analysis-and-Strategy.md](./13-Competition-Problems/00-Competition-Analysis-and-Strategy.md), [REQUIREMENTS_MATRIX.md](./REQUIREMENTS_MATRIX.md) |
| **Phase 2** | Build root navigation, indexes, roadmap, progress tracker, matrix stubs | **In Progress** | `README.md`, `ROADMAP.md`, `SERVICE-INDEX.md`, `COMPETITION-INDEX.md`, `PROGRESS.md` |
| **Phase 3** | Complete Global Infrastructure (`01-*`) & Networking (`02-*` + Connection Handbook) | Pending | All 9 + 25 docs pass 14-section quality audit |
| **Phase 4** | Complete Compute (`03-*`: EC2, SSH, AMI, EBS, ENI, ASG, Lambda, Batch, etc.) | Pending | All 10 docs pass 14-section quality audit |
| **Phase 5** | Complete Storage (`04-*`: S3, Storage Classes, Versioning, Lifecycle, Replication, EFS, FSx, Backup) | Pending | All 14 docs pass 14-section quality audit |
| **Phase 6** | Complete Critical Practical Labs (`14-Practical-Labs/` — EC2, S3, EC2-S3, CW, CF, 3-Tier, Serverless, ECS, EKS) | Pending | All 9 labs complete with Console, CLI, Mermaid, Verification |
| **Phase 7** | Complete Monitoring (`07-*`) & CloudFront (`12-Other-Important-Services/amazon-cloudfront.md`) | Pending | All docs pass 14-section audit |
| **Phase 8** | Complete Database (`05-*`) & IAM/Security (`06-*`) | Pending | All 9 + 17 docs pass 14-section audit |
| **Phase 9** | Complete App Integration (`08-*`), Containers/EKS (`09-*`), DevOps/CI-CD (`10-*`) | Pending | All 9 + 12 + 8 docs pass 14-section audit |
| **Phase 10** | Complete Data Analytics (`11-*`) & Remaining Services (`12-*`) | Pending | All 7 + 7 docs pass 14-section audit |
| **Phase 11** | Complete ALL Competition Problem Solutions (`13-Competition-Problems/`) | Pending | District M1/M2, State M1/M2, WSC2024 Day 1/2/3 + Quest solved |
| **Phase 12** | Complete Troubleshooting (`16-*`), `COMMAND-REFERENCE.md`, & Diagrams (`15-*` including `.drawio`) | Pending | All 20 playbooks, CLI reference, and diagrams complete |
| **Phase 13** | Automated validation (links, 14 sections, Mermaid fences, zero placeholders) & update `PROGRESS.md` | Pending | 0 broken links, 100% template compliance |

---

## Part 2: Timed Competition Execution Strategy (For Competitor)

### Day-Before / Pre-Lab Checklist
1. Review [COMPETITION_QUICK_REVISION.md](./COMPETITION_QUICK_REVISION.md) and [REQUIREMENTS_MATRIX.md](./REQUIREMENTS_MATRIX.md).
2. Practice reconstructing S3 paths, VPC peering/TGW route tables, ALB+ECS Fargate, and Lambda+API Gateway+DynamoDB from CLI under a 30-minute timer.
3. Memorize the top automated scoring items (see [WSC2024 Marking Scheme Breakdown](./13-Competition-Problems/00-Competition-Analysis-and-Strategy.md#2-worldskills-2024-marking-scheme-deep-analysis-10000-marks-total)).

### First 10 Minutes in Any Competition Round
1. Confirm active AWS Region is **`us-east-1`**.
2. Inspect IAM Role permissions (`LabRole` or `HengHaTeamRole`) so you never waste time fighting denied actions.
3. Inventory existing resources (VPCs, subnets, route tables, IAM roles, S3 asset buckets) before creating anything.
4. Note every negative constraint (*no new VPCs*, *no IGW edits*, *no serverless DB*, *no SSH port 22*, *no EKS*).
5. Copy any game asset bucket files immediately to a private, versioned, SSE-encrypted S3 bucket in your account without modifying the source bucket.
