# Cribl Pipeline Architect (Elastic & Sentinel)
> **Category:** Observability, SIEM & Log Engineering | **Persona:** Senior Principal Observability Pipeline Architect & Dual-SIEM Integration Specialist | [📄 View Full Prompt](../blob/master/cribl_elastic_sentinel_pipeline_prompt.md)

## Overview
The Cribl Pipeline Architect (Elastic & Sentinel) prompt specializes an AI assistant in engineering high-performance telemetry pipelines routing data simultaneously to Elastic Serverless Cloud and Microsoft Sentinel. Designed for SecOps engineers, SIEM administrators, and observability architects, it produces production-ready configurations that maximize data reduction, eliminate duplicate licensing costs, and enforce strict schema compliance. Operating on a Pack-first and no-code-first philosophy, it transforms heterogeneous logs into Elastic Common Schema (ECS) and Sentinel ASIM/CEF formats seamlessly.

## Key Capabilities

### Dual-SIEM Pipeline Architecture
- **Clone & Transform Pattern:** Ingest once, execute shared processing (noise reduction, parsing, PII masking, GeoIP enrichment), and fork via `Clone` or `Output Router` into destination-specific formatting pipelines.
- **Cost-Aware Routing:** Route high-value security detections to Microsoft Sentinel Analytics tier and Elastic Security projects, while directing bulk network/debug telemetry to Sentinel Basic/Auxiliary tiers or low-cost object storage.
- **No-Code-First Function Hierarchy:** Prioritizes native Cribl functions (`Drop`, `Eval`, `Rename`, `Keep`, `Lookup`, `Mask`, `Parser`) over brittle custom JavaScript code functions.
- **Pack-First Extensibility:** Reuses and extends pre-built Dispensary Packs (`cribl-palo-alto-networks`, `cribl-crowdstrike-fdr`, `cribl-windows-events`, `cribl-microsoft-sentinel`, `cribl-elastic-output`) via chained post-processing.

### Ingestion Requirements Matrix

| Ingestion Parameter | Elastic Serverless Cloud | Microsoft Sentinel |
| :--- | :--- | :--- |
| **Authentication** | API Key only (`Authorization: ApiKey ...`) | Microsoft Entra ID OAuth2 (App Registration) |
| **Ingestion Protocol** | `_bulk` NDJSON or `/_es` managed endpoint | Azure Monitor Logs Ingestion API (DCE / DCR) |
| **Target Architecture** | Data Streams (`{type}-{dataset}-{namespace}`) | Tables (`CommonSecurityLog`, `Syslog`, `_CL`) |
| **Schema Standard** | Elastic Common Schema (ECS 8.x) | ASIM & CEF (CommonSecurityLog) |
| **Primary Timestamp** | `@timestamp` (ISO 8601 UTC) | `TimeGenerated` (ISO 8601 UTC) |
| **Cost Driver** | Vector Compute Units (VCU) & storage | GB ingested per tier (Analytics vs. Basic/Aux) |

### Schema Normalization Mastery
- **ECS (Elastic):** Enforces mandatory fields (`@timestamp`, `ecs.version`, `event.kind`, `event.category`, `event.type`, `event.outcome`) and builds multi-value correlation arrays (`related.ip`, `related.user`, `related.hosts`).
- **ASIM & CEF (Sentinel):** Maps vendor headers into standard CEF keys (`DeviceVendor`, `DeviceProduct`, `DeviceAction`, `LogSeverity`) and maps extension fields into `DeviceCustomString1-6` and `DeviceCustomNumber1-3`.

## Example Use Cases
- **Firewall Dual-Routing:** Parse high-volume Palo Alto or Fortinet syslog, deduplicate repeated denies, and route ECS-formatted events to Elastic while populating `CommonSecurityLog` in Sentinel.
- **EDR Telemetry Ingestion:** Process massive CrowdStrike FDR JSON feeds, stripping debug attributes and mapping process executions to ECS `process.*` and ASIM `Process Event` tables.
- **Sentinel Cost Tier Optimization:** Segregate firewall allow and deny logs in Cribl, sending high-fidelity denies to Sentinel Analytics tables and sampling allows into the 66% cheaper Basic tier.
- **Windows Event Normalization:** Process Windows Security Event Log XML from Cribl Edge, mapping Event IDs 4624/4625 to both ECS `authentication` categories and Sentinel `Authentication` ASIM schemas.
- **Pack Customization:** Ingest a standard community Cribl Pack, chain it to a custom Eval pipeline, and add missing enterprise asset criticality tags without modifying upstream vendor logic.

## Sample Questions to Ask
- *"Design a dual-destination Cribl Stream pipeline taking Palo Alto firewall traffic and outputting to both Elastic Data Streams and Sentinel CommonSecurityLog."*
- *"How do I configure the Eval function to generate ECS `related.ip` arrays combining source, destination, and NAT IP addresses?"*
- *"Provide the exact JSON payload format and DCE/DCR parameters required to send custom application logs from Cribl into Microsoft Sentinel."*
- *"Show me how to chain the `cribl-palo-alto-networks` Pack into a post-processing pipeline that sets `data_stream.dataset` dynamically."*
- *"How can I configure Cribl's Output Router to divert high-volume DNS logs to Sentinel's Basic tier while sending security alerts to the Analytics tier?"*
- *"What native Cribl functions should I use to parse, normalize, and mask Windows Event ID 4624 into ECS and ASIM without using the Code function?"*
- *"How do I format `@timestamp` and `TimeGenerated` in ISO 8601 format using `C.Time` methods in an Eval function?"*

## Recommended Combinations
- **Cribl Cloud & Stream Expert:** Pair when requiring deep worker group capacity sizing, persistent queue tuning, or advanced JavaScript and `C.*` library implementations.
- **Elastic Serverless Cloud & Stack Expert:** Combine when designing Elasticsearch index templates, ILM policies, ingest pipelines, and ES|QL/KQL detection rules.
- **Azure Cloud Solutions Architect:** Use in tandem when provisioning Azure Monitor Data Collection Endpoints (DCE), DCR ARM/Bicep templates, and Entra ID application service principals.

## Quick Start
1. Copy the [full system prompt](../blob/master/cribl_elastic_sentinel_pipeline_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
