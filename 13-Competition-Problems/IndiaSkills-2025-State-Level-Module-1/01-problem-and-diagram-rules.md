# IndiaSkills 2025 — State Level Module 1: Problem, Diagram Rules & Deliverables

- **Official Source PDF**: [State-Level-Module-1.pdf](../00-Source-Documents/IndiaSkills-2025/State-Level-Module-1.pdf)
- **Format**: 25 Scenario + Architecture Diagram Questions (`S1-01`–`S1-25`) + Mandatory Architecture Deliverables

---

## 1. Mandatory Pre-Deployment Diagramming Rules (From Page 3)

Before deploying ANY Test Project in the State Level competition, you **MUST** fulfill these rules:

1. **Official AWS Icons**: Use the official **AWS Architecture Icons Library**.
2. **Approved Tools**: AWS Architecture Diagram Tool, Lucidchart, **Draw.io (`diagrams.net`)**, or AWS Console Architecture Designer with AWS stencils. *(See ready-to-open `.drawio` templates in [15-Architecture-Diagrams](../../15-Architecture-Diagrams/)!)*
3. **Well-Architected Framework Alignment**: Explicitly address all 6 pillars:
   - Operational Excellence
   - Security
   - Reliability
   - Performance Efficiency
   - Cost Optimization
   - Sustainability *(where applicable)*
4. **Logical Layer Separation**: Visually separate **Network**, **Compute**, **Data**, and **Application** layers.
5. **Consistent Labeling**: Every component box must list: **Service Name**, **Region** (e.g., `us-east-1`), **Environment** (e.g., `Prod`/`State`), and **Function**.
6. **Official Service Names Only**: Write **`Amazon S3`** (NOT "S3 bucket"), **`Amazon EC2`** (NOT "EC2 instance" alone), **`Amazon RDS`**, **`AWS Lambda`**, **`Amazon CloudFront`**.
7. **Network Boundaries**: Explicitly draw **VPC boundaries**, **Subnets (`Public` / `Private`)**, **Security Groups**, and **Availability Zones**.

---

## 2. Four Required Diagram Types (From Page 4)

| Diagram Type | Purpose | Detail Level |
|---|---|---|
| **Conceptual** | Show system purpose and high-level interactions | Minimal |
| **Logical** | Show service relationships and data flows | Medium |
| **Physical** | Include Region, AZs, Subnets, and infrastructure specifics | High |
| **Deployment** | Show CI/CD, automation pipelines, and runtime behavior | High |

## 3. Mandatory Deliverables Checklist
- [ ] AWS architecture diagram exported as **`SVG`** or **`PNG`** (plus source `.drawio`).
- [ ] **Layer-wise explanation** (`1–2` crisp lines per layer: Edge/Network, Compute, Application, Data, Security/Observability).
- [ ] **Assumptions document** listing every inferred detail (Region, CIDR plan, instance family, RPO/RTO, traffic pattern).
