# Category B — AWS Networking (Highest Priority)

> Networking is the backbone of almost every cloud architecture and troubleshooting task in Odisha State, IndiaSkills, and WorldSkills Cloud Computing.

## Start Here
- **[00 — Complete Networking Connection Handbook](./00-networking-connection-handbook.md)** — Exact creation order, bidirectional traffic flows, route table & SG rules, connectivity verification, and end-to-end CLI sequences.

## Individual Service & Component Guides

### Core VPC Building Blocks
1. [Amazon VPC](./amazon-vpc.md) — Virtual private cloud design, DNS hostnames/resolution, tenancy, competition naming rules
2. [CIDR and Subnetting](./cidr-and-subnetting.md) — IPv4/IPv6 CIDR math, reserved AWS IPs (5 per subnet), avoiding peering/TGW overlaps
3. [Subnets (Public & Private)](./subnets-public-and-private.md) — Public, Private App, and Private DB tiers across Multi-AZ
4. [Route Tables](./route-tables.md) — Longest-prefix match, `local` route, `0.0.0.0/0` IGW/NAT/TGW/Firewall targets
5. [Internet Gateway](./internet-gateway.md) — Horizontal VPC edge for IPv4/IPv6 public ingress & egress
6. [NAT Gateway](./nat-gateway.md) — Managed private-subnet egress, Regional vs Zonal, centralized shared-services NAT
7. [Elastic IP](./elastic-ip.md) — Static public IPv4 allocation, NAT/NLB/EC2 association, idle EIP charges

### Perimeter, Instance & Subnet Firewalls
8. [Security Groups](./security-groups.md) — Stateful allow-only ENI firewalls, SG-to-SG chaining, zero-`0.0.0.0/0` SSH compliance
9. [Network ACLs](./network-acl.md) — Stateless subnet firewalls, numbered rule order, ephemeral port `1024-65535` traps

### Multi-VPC, Private Access & Inspection
10. [VPC Peering](./vpc-peering.md) — 1:1 non-transitive private connectivity, DNS resolution, non-overlapping CIDRs
11. [AWS Transit Gateway](./aws-transit-gateway.md) — Hub-and-spoke routing, TGW route tables, Appliance Mode, Peering migration
12. [VPC Endpoints](./vpc-endpoints.md) — S3/DynamoDB Gateway Endpoints vs Interface Endpoints (ECR/SSM/Logs/KMS)
13. [AWS PrivateLink](./aws-privatelink.md) — Private consumer/provider NLB endpoint services across VPCs/accounts
14. [AWS Network Firewall](./aws-network-firewall.md) — Centralized egress inspection, stateless/stateful Suricata rules, firewall endpoints
15. [VPC Flow Logs](./vpc-flow-logs.md) — `ACCEPT`/`REJECT` diagnostics, CloudWatch Logs/S3 export, WSC2024 reliability marks

### DNS, Load Balancing & Hybrid Connectivity
16. [Amazon Route 53](./amazon-route-53.md) — Public/Private hosted zones, Alias records, Weighted/Failover routing, Health Checks
17. [Route 53 Resolver](./route-53-resolver.md) — Hybrid DNS forwarding with Inbound/Outbound endpoints and rules
18. [Elastic Load Balancing (Overview)](./elastic-load-balancing.md) — Target groups, health checks, cross-zone load balancing, connection draining
19. [Application Load Balancer (ALB)](./application-load-balancer.md) — Layer 7 HTTP/HTTPS routing, TLS termination, WAF, S3 Access Logs
20. [Network Load Balancer (NLB)](./network-load-balancer.md) — Ultra-low-latency Layer 4 TCP/UDP/TLS, static IPs, source IP preservation
21. [Gateway Load Balancer (GWLB)](./gateway-load-balancer.md) — Layer 3 GENEVE (`6081`) inline virtual appliance scaling
22. [AWS Global Accelerator](./aws-global-accelerator.md) — Global Anycast static IPs over AWS backbone to ALBs/NLBs/EC2
23. [AWS VPN](./aws-vpn.md) — Site-to-Site IPsec/BGP VPN and AWS Client VPN
24. [AWS Direct Connect](./aws-direct-connect.md) — Dedicated fiber circuits, Private/Public/Transit VIFs, Direct Connect Gateway

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Connection Matrix](../CONNECTION-MATRIX.md) | [Master README](../README.md)
