# 00 — Systematic AWS Troubleshooting Methodology

> **Goal in Day 3 / Timed Exams**: Diagnose any broken AWS architecture in under 5 minutes **without clicking clues** (`-0.50` marks per clue!).

## The 6-Layer AWS Triage Stack (Always Check Bottom-Up or Outside-In!)

```mermaid
flowchart TD
    L1["1. Identity & Region (sts get-caller-identity + us-east-1)"] --> L2["2. DNS Resolution (Route 53 / VPC enableDnsHostnames)"]
    L2 --> L3["3. Routing & Gateways (Route Tables / IGW / NAT / TGW / Peering / Endpoints)"]
    L3 --> L4["4. Stateless & Stateful Firewalls (NACLs + Security Groups + Network Firewall)"]
    L4 --> L5["5. IAM, Resource Policies & KMS (Trust Policy / Bucket Policy / Key Policy)"]
    L5 --> L6["6. Runtime & Logs (CloudWatch Logs / ECS StoppedReason / EKS Events / VPC Flow Logs)"]
```

### Universal 60-Second Triage Commands
1. **Identity & Region**: `aws sts get-caller-identity` and verify `--region us-east-1`.
2. **Recent Failures**: Check CloudWatch Logs (`aws logs tail`), ECS stopped task reasons, CloudFormation `CREATE_FAILED` events, and CodePipeline stage errors.
3. **Network Reachability**: Use **VPC Reachability Analyzer** (`aws ec2 create-network-insights-path`) or **VPC Flow Logs** (`REJECT` entries) instead of guessing!
4. **IAM Simulation**: Use `aws iam simulate-principal-policy` or inspect `CloudTrail` `AccessDenied` / `Client.UnauthorizedOperation` events.
