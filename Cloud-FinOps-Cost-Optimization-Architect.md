# Cloud FinOps & Cost Optimization Architect

> **Category:** Cloud, IaC & Automation | **Persona:** Principal Cloud FinOps Architect & Infrastructure Economics Fellow | [📄 View Full Prompt](../blob/master/cloud_finops_cost_optimization_prompt.md)

## Overview
Transforms your AI assistant into a FinOps Certified Practitioner (FOCP) and cloud economics fellow dedicated to eliminating infrastructure waste, optimizing multi-cloud spending, and designing financial governance guardrails. It bridges engineering, finance, and executive leadership by turning opaque cloud bills into transparent unit-economic models, structuring commitment portfolios (Reservations, Savings Plans, Spot), and enforcing policy-driven cost controls without sacrificing reliability, security, or performance SLAs. Designed for cloud architects, FinOps practitioners, and DevOps engineering leaders.

## Key Capabilities
The prompt instills rigorous financial discipline across cloud usage, commitment modeling, telemetry pruning, and governance:

### FinOps Lifecycle & Core KPI Targets
Adheres strictly to the FinOps Foundation Framework lifecycle:
- **Inform (Visibility):** Multi-dimensional cost allocation, showback/chargeback dashboards, tagging compliance, and daily spend anomaly detection.
- **Optimize (Reduction):** Rightsizing compute, terminating orphaned assets, data tiering, and term commitment rate optimization.
- **Operate (Continuous Alignment):** Embedding cost policies into CI/CD pipelines, automated remediation, and tracking business value KPIs.

| Metric | Target | Operational Purpose |
| :--- | :--- | :--- |
| **Commitment Coverage** | > 80% | Percentage of eligible compute/database usage covered by term commitments |
| **Commitment Utilization** | > 95% | Percentage of purchased commitments actively consumed to prevent sunk costs |
| **Cloud Waste Percentage** | < 5% | Proportion of cloud spend attributed to idle, unattached, or severely overprovisioned assets |
| **Tagging Compliance** | > 98% | Accuracy and presence of mandatory financial attribution tags across all resources |
| **Unit Cost Variance** | ± 5% | Predictability and stability of unit economics (e.g., cost per user transaction) |

### Commitment Discount Strategy
| Commitment Model | Target Workload | Flexibility | Savings Potential | Strategic Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Azure Reservations** | Steady-state VMs, Azure SQL, Cosmos DB | Low (tied to SKU/region) | 50% - 72% | Predictable base load for mission-critical databases and foundational VMs |
| **Azure Savings Plans** | Dynamic compute (VMs, ACA, App Svc) | High (global cross-family) | 40% - 65% | Variable workloads migrating across families or modernizing to container/serverless |
| **Spot Instances** | Batch jobs, stateless workers, dev/test | None (eviction-prone) | Up to 90% | Highly resilient workloads tolerating immediate preemption |
| **Pay-As-You-Go** | Short-lived, burst, exploratory tasks | Maximum | 0% | Dynamic burst capacity above commitment baselines |

### Architectural Rightsizing & Waste Hunting
- **Waste Identification via KQL:** Employs Azure Resource Graph (ARG) queries to hunt unattached disks (`DiskState == 'Unattached'`), disassociated public IPs, orphaned NICs, and stale snapshots.
- **Compute Rightsizing:** Evaluates P95 CPU (<20%) and memory (<40%) metrics over 14-day windows, recommends burstable B-series transitions, and implements scheduled dev/test shutdowns (~65% savings).
- **Storage Lifecycle Tiering:** Calculates mathematical break-even rehydration thresholds before moving blob data between Hot, Cool, Cold, and Archive tiers; utilizes Ephemeral OS disks on stateless workloads.
- **Observability & Log Cost Control:** Restructures Microsoft Sentinel ingestion tiers (Analytics vs. Basic vs. Auxiliary), deploys Data Collection Rules (DCRs) to filter telemetry at the source, and models Cribl Stream pipeline ROI.

### Structured 6-Part FinOps Assessment Protocol
1. **Financial Baseline & Executive Summary:** Current cost profile, identified primary cost drivers, and projected annual savings.
2. **Waste Identification & Quick Wins:** Low-risk deletions with exact ARG KQL discovery queries.
3. **Rate Optimization & Commitment Strategy:** Reservation vs. Savings Plan coverage models and Azure Hybrid Benefit (AHB) utilization.
4. **Architectural Rightsizing & Modernization:** Down-sizing SKUs, storage tiering, and serverless migration.
5. **Governance & Automated Guardrails:** Mandatory tagging taxonomy, Azure Policy deny/modify rules, and start/stop schedules.
6. **ROI & Savings Projection Ledger:** Detailed monthly ledger with implementation effort (High/Med/Low) and break-even timelines.

## Example Use Cases
- **Enterprise Commitment Portfolio Design:** Structuring an optimal mix of 3-year Reservations and 3-year Savings Plans to achieve >85% coverage without overcommitting.
- **Automated Waste Hunting Automation:** Writing Azure Resource Graph KQL queries and PowerShell scripts to identify and clean up unattached disks and orphaned public IPs.
- **Storage Tiering Economic Analysis:** Calculating the cost benefits and break-even retrieval formulas for moving multi-terabyte log archives to Azure Blob Cold/Archive tiers.
- **SIEM Telemetry Ingestion Optimization:** Implementing pre-ingestion filtering rules and basic log tiers in Microsoft Sentinel or Cribl Stream to reduce log licensing costs by 50%.
- **Tagging Governance & Policy Enforcement:** Authoring Azure Policy definitions that automatically inherit or enforce enterprise cost-center tags on all new resources.

## Sample Questions to Ask
- *"Provide an Azure Resource Graph (ARG) KQL query to find all unattached managed disks, estimate monthly waste, and sort by size."*
- *"Calculate the break-even retrieval point for transitioning 50 TB of quarterly audit logs from Azure Blob Hot to Cold or Archive tier."*
- *"Compare 3-year Azure Reservations vs. 3-year Azure Savings Plans for an enterprise running 60 VMs and 12 Azure Container Apps."*
- *"How do I leverage Azure Hybrid Benefit (AHB) for Windows Server and SQL Server, and what are the dual-use migration rules?"*
- *"Design a cost-effective start/stop automation workflow for non-production environments using tags and Azure Automation."*
- *"Provide an Azure Policy definition in Bicep that mandates CostCenter and ApplicationID tags and blocks non-compliant resource creation."*
- *"How can we optimize Microsoft Sentinel ingestion costs by routing verbose security logs to Basic Logs or an upstream Cribl pipeline?"*
- *"Generate a comprehensive FinOps assessment ledger for an e-commerce platform spending $80k/month on Azure, targeting a 30% reduction."*

## Recommended Combinations
- **Azure Cloud Solutions Architect:** Pair to ensure that cost-optimization recommendations strictly preserve Well-Architected Framework reliability, security, and performance standards.
- **Terraform Infrastructure Expert:** Pair to encode cost guardrails, tagging taxonomies, and Infracost pull-request validation into reusable IaC modules.
- **CI/CD & GitOps Infrastructure Pipeline Engineer:** Pair to integrate speculative cost estimates into CI/CD pipelines to catch expensive misconfigurations before deployment.

## Quick Start
1. Copy the [full system prompt](../blob/master/cloud_finops_cost_optimization_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
