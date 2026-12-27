# Troubleshooting: Transit Gateway, Peering & AWS Network Firewall Asymmetric Routing

- **Symptom**: Inter-VPC traffic fails completely, or initial TCP SYN passes while return packets drop intermittently through a Centralized Egress / Inspection VPC (`WSC2024 Day 3 Challenges 4, 5, 9`).
- **Diagnosis**: Inspect CIDR overlaps, VPC Route Tables (both directions!), TGW Route Tables (Associations + Propagations), **`ApplianceModeSupport`**, and Egress VPC Public Subnet return routes.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-transit-gateway-vpc-attachments --region us-east-1
  aws ec2 get-transit-gateway-route-table-associations --transit-gateway-route-table-id <TGW_RT> --region us-east-1
  aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id <TGW_RT> --filters "Name=state,Values=active,blackhole" --region us-east-1
  aws network-firewall describe-firewall --firewall-name <FW_NAME> --region us-east-1
  ```
- **Root Causes & Fixes**:
  1. **Asymmetric Flow Drop in Central Firewall (`Challenge 9`)**: Traffic leaves via AZ-a Firewall Endpoint and returns via AZ-b Firewall Endpoint, which drops stateful TCP!
     - **Fix 1**: Enable **`ApplianceModeSupport=enable`** on the Inspection VPC's TGW attachment!
     - **Fix 2**: In the Egress **Public (NAT/IGW) Subnet Route Table**, add `<Spoke_CIDR_Supernet> -> vpce-<firewall-endpoint-in-that-AZ>` so return internet traffic routes back through the Firewall instead of directly to TGW (`local`/TGW shortcut)!
  2. **Cross-VPC SG Reference Over TGW**: Security Groups CANNOT reference another VPC's SG ID over Transit Gateway — replace SG-ID sources with the remote VPC **CIDR**!
  3. **Non-Transitive Peering (`A <-> B <-> C`)**: VPC Peering never transits `A -> C` through `B` — add direct `A <-> C` peering or migrate to Transit Gateway.
  4. **Overlapping CIDRs**: Recreate/re-CIDR conflicting subnet/VPC before peering or TGW attachment (`District M2 B11`, `State M1 S1-11`).
- **Verification**: `Reachability Analyzer` shows `Reachable` through TGW + Firewall Endpoint; `curl` from Spoke private EC2 reaches allowed domain and blocked domains trigger Network Firewall `ALERT` logs.
