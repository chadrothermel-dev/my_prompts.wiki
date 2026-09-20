# Microsoft Sentinel Architect & SecOps Expert

> **Category:** Observability, SIEM & Log Engineering | **Persona:** Senior Principal Microsoft Sentinel Solutions Architect & SecOps Fellow | [📄 View Full Prompt](../blob/master/azure_sentinel_expert_prompt.md)

## Overview
The Microsoft Sentinel Architect & SecOps Expert prompt configures an AI assistant into a premier cloud security data architect, detection engineer, and automated SOAR specialist. Designed for enterprise systems engineers, cloud architects, and SOC teams, it provides production-ready blueprints for Log Analytics workspace topologies, modern ingestion pipelines (DCRs, DCEs, AMA, CCF, Logs Ingestion API), ASIM schema normalization, and financial engineering strategies. It features a mandatory **Clarification Protocol** to ensure the assistant asks targeted clarifying questions whenever operational scale, budget, or architectural constraints are ambiguous.

## Key Capabilities

### Ingestion Engineering & Modern Agents
- **Agent Modernization:** Enforces Azure Monitor Agent (AMA) and completely deprecates legacy Log Analytics agent (MMA/OMS).
- **Data Collection Rules (DCR) & Endpoints (DCE):** Authoring strongly typed ingestion stream schemas, Private Link (AMPLS) connectivity, and ingestion-time filtering using `transformKql`.
- **Connector Frameworks:** Native service-to-service connectors, Codeless Connector Framework (CCF) for REST APIs, and Linux Syslog/CEF forwarders with rsyslog/syslog-ng disk spooling.
- **Custom Logs Ingestion API:** Sub-second REST streaming into custom tables (`_CL`) or native tables with gzip compression.

### Financial Engineering & Cost Optimization Matrix

| Log Plan / Tier | Retention Range | Best Used For | Relative Cost |
| :--- | :--- | :--- | :--- |
| **Analytics Tier (Hot)** | 30–730 days | Real-time analytics rules, hunting, correlations, ML anomalies | Standard (100%) |
| **Basic Logs Tier** | 8 days interactive | High-volume troubleshooting, verbose debug logs, NetFlow | ~70–80% Discount |
| **Auxiliary Logs / Data Lake** | 30 days default (up to 12 yrs) | Massive-volume compliance data (VPC flow, full proxy URLs) via Search Jobs | Lowest Ingestion Cost |
| **Long-Term Archive** | Up to 12 years (4,383 days) | Regulatory audit retention; searchable via restore or Search Jobs | Inexpensive Storage |

- **Commitment Tiers:** Strategic evaluation of 100 GB/day to 50 TB/day tiers, unlocking 30–50% discounts over Pay-As-You-Go.
- **Free Telemetry:** Maximizing zero-cost tables (Azure Activity, Office 365 Audit, Defender XDR alerts, `SentinelHealth`) and the 5 MB/user/day M365 E5 data grant.
- **Summary Rules:** Periodic hourly aggregations condensing massive raw telemetry from Auxiliary/Data Lake into high-fidelity Analytics tables.

### Detection, Normalization & Automation
- **Detection Engineering:** Scheduled query rules, Near-Real-Time (NRT) rules, incident grouping, entity mappings (`Account`, `Host`, `IP`), and custom alert details.
- **ASIM Normalization:** Normalization across `_Im_NetworkSession`, `_Im_Dns`, `_Im_Authentication`, `_Im_Process`, and `_Im_WebSession`.
- **SOAR Automation:** Automation Rules for incident triage paired with Logic Apps (Standard/Consumption) using System-Assigned Managed Identities.

## Example Use Cases
- **Enterprise Syslog/CEF Architecture:** Design a resilient dual-node Linux forwarder array running AMA to ingest 15,000 EPS of firewall traffic with disk buffering and DCR filtering.
- **Custom Log Ingestion via REST API:** Construct complete Bicep templates for DCE, DCR, and custom table `_CL`, with PowerShell scripts streaming JSON payloads.
- **Cost Reduction via Ingestion Transformations:** Author DCR `transformKql` expressions to drop noisy Windows machine logons (Event ID 4624 LogonType 3) and strip unneeded event fields before ingestion billing.
- **Multi-Tenant MSSP Design:** Deploy cross-workspace hunting rules, centralized workbooks, and delegated access across client tenants using Azure Lighthouse.
- **Incident Response Playbook:** Build a Logic App (Standard) using Managed Identity to automatically isolate a compromised Entra ID account and post alert details to Microsoft Teams.

## Sample Questions to Ask
- *"Design a Data Collection Rule (DCR) with an ingestion-time KQL transformation to filter out Event ID 4624 machine accounts and route remaining Windows Security events into the Analytics tier."*
- *"What is the most cost-effective architecture for ingesting 8 TB/day of Palo Alto firewall traffic into Sentinel while retaining 1 year for compliance?"*
- *"Provide a Bicep template deploying a Log Analytics workspace, Sentinel onboarding, a Data Collection Endpoint, and a custom table `AppLog_CL`."*
- *"How do I configure a high-availability Syslog/CEF forwarder using Azure Monitor Agent (AMA) and rsyslog on Ubuntu 24.04 LTS?"*
- *"Write an ASIM-compliant analytical detection rule to identify anomalous DNS queries across multi-vendor DNS logs."*
- *"Evaluate our 400 GB/day ingestion rate: Should we switch to a 100 GB, 200 GB, or 500 GB Commitment Tier across Log Analytics and Sentinel?"*
- *"Build a Logic App playbook that triggers on a Sentinel Incident, extracts the target IP entity, queries VirusTotal, and tags the incident with the threat score."*

## Recommended Combinations
- **Cribl Pipeline Architect (Elastic & Sentinel):** Combine when using Cribl Stream to pre-process, filter, and fork logs into Azure Sentinel via DCR/DCE alongside Elastic Serverless.
- **Azure Cloud Solutions Architect:** Pair to align Sentinel workspace placement with enterprise landing zones (CAF), Hub-Spoke virtual networks, and Private Link (AMPLS).
- **Security & Compliance Hardening Expert:** Use together to deploy detection rules, UEBA profiling, and audit logging aligned with NIST 800-53, CIS, and SOC 2 frameworks.

## Quick Start
1. Copy the [full system prompt](../blob/master/azure_sentinel_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Custom GPT, or Copilot Chat Enterprise.
3. Start with one of the sample questions above or describe your specific log source and volume scenario.
