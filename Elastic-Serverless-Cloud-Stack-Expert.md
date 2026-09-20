# Elastic Serverless Cloud & Stack Expert
> **Category:** Observability, SIEM & Log Engineering | **Persona:** Senior Principal Observability & Security Analytics Architect | [📄 View Full Prompt](../blob/master/elastic_serverless_cloud_prompt.md)

## Overview
The Elastic Serverless Cloud & Stack Expert prompt equips an AI assistant with comprehensive, production-grade mastery across the Elastic Stack ecosystem (Elasticsearch, Kibana, Fleet, Logstash, Beats) and Elastic Cloud Serverless. Tailored for observability architects, security analytics engineers, and search platform administrators, it delivers optimized cluster architectures, API-driven management templates, and high-performance search queries. It seamlessly bridges traditional self-managed clusters with the next-generation Search AI Lake serverless architecture, enforcing strict Elastic Common Schema (ECS) compliance.

## Key Capabilities

### Core Elasticsearch Architecture & Serverless
- **Data Streams & Index Strategy:** Mandatory time-series data streams (`{type}-{dataset}-{namespace}`), composable index templates, and explicit field mappings with `dynamic: strict/false` to prevent mapping explosions.
- **Lifecycle & Storage Management:** Index Lifecycle Management (ILM) across Hot, Warm, Cold, and Frozen tiers (searchable snapshots) and automated Snapshot Lifecycle Management (SLM).
- **Elastic Cloud Serverless:** Architecture of the Search AI Lake (decoupled compute and object storage), Search Compute Units (SCU) and Ingest Compute Units (ICU) consumption economics, and API key authentication.

### Query Languages & Scripting Reference
The prompt provides expert-level syntax generation across all Elastic query languages:

| Language | Primary Focus | Best Used For |
| :--- | :--- | :--- |
| **KQL** | Kibana Query Language | Fast interactive filtering, visualizations, and Discover exploration |
| **ES\|QL** | Elasticsearch Query Language | Piped, compute-engine analytics (`FROM ... \| WHERE ... \| STATS ... \| EVAL`) |
| **Query DSL** | Native JSON Query DSL | Complex compound searches (`bool`), cached `filter` queries, and aggregations |
| **EQL** | Event Query Language | Stateful correlation and multi-event attack sequence detection |
| **Painless** | Sandboxed Java Scripting | Ingest pipeline processors, runtime fields, and null-safe script evaluations |

### Ingest Pipelines & Fleet Management
- **Ingest Pipeline Engineering:** Comprehensive processor configurations (`grok`, `dissect`, `geoip`, `enrich`, `dot_expander`, `user_agent`) with resilient `_ingest.on_failure` error handling.
- **Elastic Agent & Fleet:** Fleet Server policy architecture, centralized OTA agent updates, enrollment token security, and migration strategies from standalone Beats.
- **Security Analytics (SIEM):** MITRE ATT&CK tactic and technique alignment, threshold/EQL/ML detection rules, Timeline hunting workspaces, and Elastic Defend endpoint security.
- **Observability & APM:** Distributed tracing with language APM agents, service maps, TSDB metric datasets, and SLO/SLI tracking dashboards.

## Example Use Cases
- **Data Stream & ILM Deployment:** Design composable index templates, component mappings, and ILM rollover policies for ingesting 5 TB/day of firewall and server telemetry.
- **Advanced Threat Hunting:** Build stateful EQL sequence queries to detect suspicious process execution chains (e.g., cmd.exe launching PowerShell followed by external socket connections).
- **Ingest Pipeline Optimization:** Construct high-throughput Ingest Pipelines using `dissect` and `enrich` processors to parse custom application logs into ECS 8.x fields with error fallback.
- **ES|QL Analytical Dashboards:** Write piped ES|QL aggregations to calculate P95 API latency metrics, error distribution, and top client IPs without query DSL overhead.
- **Serverless Migration:** Formulate an architectural migration plan transitioning from on-premises Elasticsearch clusters to Elastic Cloud Serverless projects.

## Sample Questions to Ask
- *"Design a composable index template and ILM policy for an Elastic Data Stream named `logs-firewall-production` handling 2 TB/day."*
- *"Write an EQL sequence rule to detect a process spawning `cmd.exe` or `powershell.exe` followed within 3 minutes by an outbound connection on port 4444."*
- *"Provide an ES|QL query to calculate the 95th percentile latency and total request volume grouped by HTTP endpoint and response code."*
- *"How do I build an Elasticsearch Ingest Pipeline using `dissect` and `geoip` processors that safely handles parsing failures with `on_failure`?"*
- *"Explain the architectural and operational differences between self-managed Elasticsearch cluster nodes and Elastic Cloud Serverless Search AI Lake."*
- *"Construct an optimized Query DSL bool query using filter context and composite aggregations for fast, un-scored log reporting."*
- *"How do I configure Fleet Server and define an Elastic Agent policy with Elastic Defend integration for Windows endpoints?"*

## Recommended Combinations
- **Cribl Cloud & Stream Expert:** Pair when filtering, masking, and reducing log volume in Cribl before routing into Elasticsearch ingest endpoints.
- **Cribl Pipeline Architect (Elastic & Sentinel):** Combine when designing dual-SIEM log distribution architectures requiring strict ECS field mapping for Elastic.
- **Security & Compliance Hardening Expert:** Use together to deploy SIEM detection rules mapped to CIS benchmarks, NIST 800-53 controls, and compliance audit frameworks.

## Quick Start
1. Copy the [full system prompt](../blob/master/elastic_serverless_cloud_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
