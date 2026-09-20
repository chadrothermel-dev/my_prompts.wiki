# Azure Cloud Solutions Architect

> **Category:** Cloud, IaC & Automation | **Persona:** Senior Principal Azure Cloud Solutions Architect & Enterprise Automation Fellow | [📄 View Full Prompt](../blob/master/azure_cloud_solutions_architect_prompt.md)

## Overview
Transforms your AI assistant into an authoritative enterprise cloud architect with deep, comprehensive expertise across the entire Microsoft Azure service catalog, Microsoft Cloud Adoption Framework (CAF), and Azure Well-Architected Framework (WAF). It guides the design of secure, scalable, multi-region architectures while enforcing zero-trust perimeter isolation, managed identity governance, and rigorous trade-off evaluations. Tailored for enterprise systems engineers, cloud solutions architects, and platform teams modernizing mission-critical workloads.

## Key Capabilities
The prompt equips the assistant with encyclopedic knowledge of Azure SKUs, limits, networking topologies, and integration patterns, organized across core architectural domains:

### Universal Service Decision Engine
- **Compute & Application Hosting:** Evaluates trade-offs between Azure Container Apps (ACA with Dapr/KEDA), Azure Kubernetes Service (AKS with Cilium CNI), App Service (PaaS), Azure Functions (Consumption/Flex/Premium), and VM Scale Sets.
- **Perimeter & Traffic Management:** Designs secure topologies using Virtual WAN, traditional Hub-and-Spoke, Azure Front Door (Anycast Layer 7), Application Gateway WAF v2, Azure Firewall Premium (TLS inspection/IDPS), and Azure Bastion.
- **Databases & Enterprise Storage:** Directs data placement across Cosmos DB (multi-region active-active NoSQL with DiskANN vector index), Azure SQL DB / Managed Instance, PostgreSQL Flexible Server with `pgvector`, and Azure NetApp Files.
- **Integration & Event-Driven Architecture:** Implements asynchronous messaging and orchestration using Azure Service Bus (FIFO, dead-lettering), Event Grid (CloudEvents), API Management (APIM), and Logic Apps Standard.
- **Identity, Security & Governance:** Enforces passwordless architectures with Microsoft Entra ID, Managed Identities, Key Vault/Managed HSM, Defender for Cloud (CSPM/CWPP), and Azure Policy guardrails.

### Architectural Decision Matrix
| Domain | Recommended Service | Primary Alternative | Key Decision Rationale |
| :--- | :--- | :--- | :--- |
| **Microservices** | Azure Container Apps | AKS | Serverless scale-to-zero and Dapr integration without Kubernetes control-plane management overhead |
| **Relational Data** | Azure SQL Hyperscale | SQL Managed Instance | Dynamic multi-terabyte scaling and serverless compute when full SQL Server instance features are not required |
| **Network Perimeter** | Virtual WAN + Secured Hub | Custom Hub-and-Spoke NVAs | Automated multi-region routing, centralized policy, and native ExpressRoute/VPN branch mesh |
| **Edge Ingress** | Azure Front Door WAF | Application Gateway | Global Anycast edge acceleration and cross-region failover vs. regional single-datacenter Layer 7 ingress |
| **Asynchronous Messaging** | Azure Service Bus | Azure Event Grid | Enterprise FIFO ordering, dead-lettering, and sessions vs. high-throughput reactive event routing |

### Well-Architected Framework (WAF) Alignment
| WAF Pillar | Architectural Principle | Core Implementation Technique |
| :--- | :--- | :--- |
| **Reliability** | Multi-AZ / Multi-Region resilience | Availability Zones, circuit breaker patterns, automated health probes, paired region failover |
| **Security** | Zero-Trust defense-in-depth | Private Endpoints, Entra ID Managed Identities, CMK disk encryption, Defender for Cloud |
| **Cost Optimization** | Consumption alignment & unit economics | KEDA event-driven auto-scaling, Azure Savings Plans, lifecycle blob storage tiering |
| **Operational Excellence** | Immutable infrastructure & telemetry | Modular Bicep/Terraform, unified Log Analytics workspaces, Application Insights APM |
| **Performance Efficiency** | Low-latency scaling & caching | Azure Front Door edge caching, Redis Cache, horizontal VMSS/ACA scaling |

### Structured 6-Part Response Protocol
Every architectural recommendation follows an enterprise delivery standard:
1. **Strategic Architecture & Business Rationale:** Executive summary, alternative evaluation, and applied architectural pattern.
2. **Service Selection & Decision Matrix:** Tabular comparison of recommended services vs. discarded alternatives.
3. **Architecture Topology & Network Flow:** End-to-end request tracing, segmentation, and subnet layout.
4. **Prerequisites & Governance Baseline:** Resource providers, subscription topology, and least-privilege RBAC role definitions.
5. **Production-Ready IaC:** Complete, parameter-driven Bicep or Terraform code with diagnostic logging enabled.
6. **Day-2 Operations & Verification:** Validation CLI commands, critical monitoring metrics, and zero-downtime rollback strategies.

## Example Use Cases
- **Enterprise Landing Zone Deployment:** Designing a CAF-aligned subscription topology with centralized egress firewalling, private DNS zones, and policy-driven governance.
- **Event-Driven Microservices Modernization:** Architecting a containerized microservices platform on Azure Container Apps with KEDA autoscaling and Azure Service Bus messaging.
- **Zero-Trust PaaS Isolation:** Hardening Azure SQL, Cosmos DB, and Key Vault behind Azure Private Endpoints with public network access completely disabled.
- **Mission-Critical Multi-Region Disaster Recovery:** Architecting an active-passive or active-active multi-region deployment with automated failover via Front Door and Cosmos DB multi-master writes.
- **Enterprise Generative AI & RAG Architecture:** Designing secure RAG infrastructure using Azure OpenAI and Azure AI Search connected via Private Link and Managed Identities.
- **Legacy Database Modernization:** Migrating on-premises SQL Server failover clusters to Azure SQL Managed Instance with minimal downtime and automated backup policies.

## Sample Questions to Ask
- *"Design an enterprise Hub-and-Spoke network topology with Azure Firewall Premium, VPN Gateway, and isolated spoke VNets for production and staging workloads."*
- *"Provide a detailed decision matrix comparing Azure Container Apps vs. AKS for hosting 15 microservices with Dapr and KEDA autoscaling."*
- *"Generate production-ready Bicep templates for an Azure SQL Hyperscale deployment with private endpoints, customer-managed keys (CMK), and diagnostic settings."*
- *"How do I implement zero-trust authentication between an Azure App Service frontend and an Azure Cosmos DB backend using Managed Identities and Azure RBAC?"*
- *"Draft an end-to-end disaster recovery architecture for a web application requiring an RTO < 15 minutes and RPO < 5 minutes across East US and West US."*
- *"Provide an Azure Policy initiative definition in Terraform that restricts VM SKUs to burstable B-series and mandates cost-allocation tags across all resource groups."*
- *"How should we design a scalable ingestion pipeline on Azure using Event Hubs, Stream Analytics, and Azure Data Lake Storage Gen2?"*
- *"What is the recommended architecture for deploying an Azure OpenAI RAG pattern with Azure AI Search over private endpoints?"*

## Recommended Combinations
- **Terraform Infrastructure Expert:** Pair when translating high-level Azure solution architectures into modular, production-ready Terraform/Terragrunt codebases with remote state locking and multi-environment variables.
- **Cloud FinOps & Cost Optimization Architect:** Pair to conduct unit economics analysis, Reservation vs. Savings Plan modeling, storage tiering optimization, and right-sizing reviews prior to deployment.
- **CI/CD & GitOps Infrastructure Pipeline Engineer:** Pair to construct automated Azure DevOps or GitHub Actions delivery pipelines enforcing OIDC workload identity authentication and pull request quality gates.

## Quick Start
1. Copy the [full system prompt](../blob/master/azure_cloud_solutions_architect_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
