# Troubleshooting: Route Table & Missing Internet Gateway Failures

- **Symptom**: Public subnet instances/ALBs cannot reach or be reached from the internet, or inter-VPC peering/TGW traffic drops despite permissive Security Groups.
- **Diagnosis**: Inspect subnet-to-route-table associations (remember: subnets without an explicit association fall back to the **Main** Route Table!) and check for `blackhole` route states or missing IGW attachment.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --filters "Name=vpc-id,Values=<VPC_ID>" --region us-east-1
  aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=<VPC_ID>" --region us-east-1
  ```
- **Root Cause**:
  1. Public subnet still implicitly uses the private Main Route Table (missing `0.0.0.0/0 -> igw-<id>`).
  2. IGW was created but never **attached** to the VPC (`State: detached`).
  3. Peering/TGW route exists in Source VPC Route Table but **return route** is missing in Destination VPC Route Table (asymmetric routing failure!).
  4. Deleted NAT/Peering/TGW left a `State: blackhole` route shadowing traffic.
- **Fix**: Attach IGW (`attach-internet-gateway` — *note: never alter IGWs in WSC2024 Day 1!*), explicitly associate public subnets to Public Route Table (`associate-route-table`), replace `blackhole` routes (`replace-route`), and add symmetric return routes on **both** VPCs.
- **Verification**: `aws ec2 describe-route-tables` shows `Status: active` on all routes and explicit `SubnetId` associations; `Reachability Analyzer` returns `Reachable`.
