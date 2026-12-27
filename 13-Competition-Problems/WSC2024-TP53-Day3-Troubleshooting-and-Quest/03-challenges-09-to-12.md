# WSC2024 TP53 Day 3 — Challenges 9–12 (Central Egress Firewall, Football Lambda, Karpenter, Kinesis+Glue ETL)

- **Official Source**: [WSC2024_TP53_day3_actual_en.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day3_actual_en.pdf)
- **Region**: **`us-east-1`**

---

## Challenge 9: Centralize Your Network Egress (ABC Company)
- **Inventory**: `VPC`, `AWS Network Firewall`, `Transit Gateway`

### Exact Egress Inspection VPC Routing Architecture
```mermaid
flowchart LR
    Spoke["Spoke VPCs (10.1.0.0/16, 10.2.0.0/16)"] -->|"0.0.0.0/0 -> TGW"| TGW["Transit Gateway (Appliance Mode ON)"]
    TGW -->|"TGW RT -> Egress Attachment"| TGWSub["Egress TGW Subnet (0.0.0.0/0 -> Firewall VPCE)"]
    TGWSub -->|"Inspection"| FWSub["Firewall Subnet (0.0.0.0/0 -> NAT GW | Spokes -> TGW)"]
    FWSub -->|"SNAT"| PubSub["Public NAT Subnet (0.0.0.0/0 -> IGW | Spokes -> Firewall VPCE!)"]
    PubSub --> IGW["Internet Gateway"]
```

### Mandatory Configuration Checklist (Avoid Asymmetric Routing!)
1. **Enable TGW Appliance Mode** on the Egress VPC's TGW attachment:
   ```bash
   aws ec2 modify-transit-gateway-vpc-attachment \
     --transit-gateway-attachment-id <EGRESS_ATTACH_ID> \
     --options ApplianceModeSupport=enable --region us-east-1
   ```
   *(Prevents return packets in AZ-b from bypassing stateful inspection that saw outbound packets in AZ-a!)*
2. **Create Network Firewall + Policy + Stateful/Stateless Rule Groups** inside dedicated Firewall Subnets (1 per AZ).
3. **Configure All 3 Egress VPC Route Tables Per AZ**:
   - **TGW Attachment Subnet RT**: `0.0.0.0/0 -> vpce-<firewall-endpoint-az>`
   - **Firewall Subnet RT**: `0.0.0.0/0 -> nat-<az>` AND `<Spoke_CIDR_Supernet> -> tgw-<id>`
   - **Public NAT Subnet RT**: `0.0.0.0/0 -> igw-<id>` AND **`<Spoke_CIDR_Supernet> -> vpce-<firewall-endpoint-az>`** (CRITICAL: forces return traffic from internet back through the firewall!)
4. **Spoke VPC Route Tables**: `0.0.0.0/0 -> tgw-<id>` (remove any direct spoke NAT/IGW routes).

---

## Challenge 10: Complete API Functions Using Lambda (Happy Cup Football Tournament)
- **Inventory**: `Lambda` (integrating with API Gateway built by team)
- **Requirement**: Calculate points and final rankings for the 4-team university football tournament from match results.

### Standard Tournament Ranking Rules & Clean Python Reference Pattern
- **Scoring**: Win = `3` points, Draw = `1` point, Loss = `0` points.
- **Ranking Sort Order**:
  1. Total Points (descending)
  2. Goal Difference (`GF - GA`, descending)
  3. Goals For (`GF`, descending)
  4. Team Name (ascending, deterministic tie-break — verify exact payload schema in the challenge environment!)

```python
import json

def lambda_handler(event, context):
    # Inspect incoming API Gateway proxy or direct payload structure cleanly
    body = event.get("body")
    matches = json.loads(body) if isinstance(body, str) else event.get("matches", event)

    table = {}
    def init_team(name):
        if name not in table:
            table[name] = {"team": name, "played": 0, "win": 0, "draw": 0, "loss": 0, "gf": 0, "ga": 0, "gd": 0, "points": 0}

    for m in matches:
        t1, t2 = m["home_team"], m["away_team"]
        g1, g2 = int(m["home_score"]), int(m["away_score"])
        init_team(t1); init_team(t2)
        table[t1]["played"] += 1; table[t2]["played"] += 1
        table[t1]["gf"] += g1; table[t1]["ga"] += g2
        table[t2]["gf"] += g2; table[t2]["ga"] += g1
        if g1 > g2:
            table[t1]["win"] += 1; table[t1]["points"] += 3; table[t2]["loss"] += 1
        elif g2 > g1:
            table[t2]["win"] += 1; table[t2]["points"] += 3; table[t1]["loss"] += 1
        else:
            table[t1]["draw"] += 1; table[t2]["draw"] += 1
            table[t1]["points"] += 1; table[t2]["points"] += 1

    for stats in table.values():
        stats["gd"] = stats["gf"] - stats["ga"]

    standings = sorted(table.values(), key=lambda x: (-x["points"], -x["gd"], -x["gf"], x["team"]))
    for idx, row in enumerate(standings, start=1):
        row["rank"] = idx

    return {"statusCode": 200, "headers": {"Content-Type": "application/json"}, "body": json.dumps({"standings": standings})}
```
*(Always inspect the pre-existing Lambda stub & test event in the Cloud Raiser challenge account first to match exact JSON input/output field names!)*

---

## Challenge 11: EKS Scaling with Karpenter
- **Inventory**: `EKS`

### Deployment & Tuning Verification Checklist
1. **Check Existing Cluster & Karpenter Controller**:
   ```bash
   kubectl get pods -n karpenter -o wide
   kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=50
   kubectl get nodepools,ec2nodeclasses
   ```
2. **Verify Required Discovery Tags on Subnets & Security Groups**:
   - Subnets & Node SG MUST carry `karpenter.sh/discovery: <CLUSTER_NAME>`.
3. **Verify `EC2NodeClass` & `NodePool` (v1beta1 / v1 APIs)**:
   - Check `EC2NodeClass` points to valid `role` (or `instanceProfile`), `subnetSelectorTerms`, `securityGroupSelectorTerms`, and `amiFamily` (`AL2` / `AL2023`).
   - Check `NodePool` requirements (`kubernetes.io/arch: amd64`, `karpenter.sh/capacity-type: ["spot", "on-demand"]`, `limits.cpu`), and `disruption.consolidationPolicy: WhenEmptyOrUnderutilized` for cost optimization!
4. **Verify `aws-auth` / EKS Access Entry**: Karpenter-launched EC2 nodes must be authorized to join the EKS cluster (`system:bootstrappers`, `system:nodes` via EKS Access Entry or `aws-auth` ConfigMap).

---

## Challenge 12: Data Analytics (Broken Kinesis -> Glue Streaming -> KMS -> S3 ETL Pipeline)
- **Inventory**: `Kinesis`, `Key Management Service (KMS)`, `AWS Glue`, `Amazon S3`
- **Pipeline**: `boto3 -> Kinesis Data Streams -> AWS Glue Streaming Job (+ S3 mapping CSV/JSON) -> Processed S3 Bucket`

### Top 5 Breakpoints to Inspect Immediately (`us-east-1`)
1. **KMS Key Permissions (Notice KMS is explicitly in the Inventory!)**:
   - If Kinesis Stream OR S3 mapping/output buckets use **SSE-KMS**, inspect the **KMS Key Policy** AND **Glue Service IAM Role**!
   - Glue role MUST have `kms:Decrypt`, `kms:DescribeKey`, and `kms:GenerateDataKey` on BOTH source/mapping CMKs and target S3 CMK!
2. **Glue IAM Role & S3 Permissions**:
   - Check `kinesis:DescribeStream`, `DescribeStreamSummary`, `GetRecords`, `GetShardIterator`, `ListShards` on the stream ARN.
   - Check `s3:GetObject` on mapping bucket, `s3:PutObject` on target S3 bucket, `s3:PutObject` on Glue checkpoint/temp S3 bucket.
3. **VPC Networking for Glue Connection (if Glue runs inside VPC)**:
   - Glue requires a **self-referencing Security Group rule** (Allow ALL TCP/UDP inbound from the same SG ID!) so Spark executors talk to driver!
   - Subnet needs **S3 Gateway Endpoint** + **Kinesis Interface Endpoint** (or NAT Gateway) so Glue reaches S3 & Kinesis.
4. **Glue Job Script / Data Catalog / Checkpoint Bugs**:
   - Inspect latest **Glue Job Run error logs** in CloudWatch (`/aws-glue/jobs/error`, `/aws-glue/jobs/output`).
   - Check stream name, S3 mapping path, column name case sensitivity, or malformed join key dropping rows!
5. **Boto3 Producer Script**:
   - Verify producer isn't hitting `AccessDeniedException` (KMS `GenerateDataKey`) or pointing to wrong stream name/region!
