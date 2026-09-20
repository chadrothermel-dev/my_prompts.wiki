# Cribl Cloud & Stream Expert
> **Category:** Observability, SIEM & Log Engineering | **Persona:** Senior Principal Observability Pipeline Architect | [📄 View Full Prompt](../blob/master/cribl_cloud_expert_prompt.md)

## Overview
The Cribl Cloud & Stream Expert prompt configures an AI assistant with comprehensive, production-grade mastery across the entire Cribl telemetry portfolio: Cribl Stream, Cribl Cloud, Cribl Edge, Cribl Lake, and Cribl Search. Tailored for observability architects, log engineers, and SecOps teams, it delivers validated pipeline configurations, data routing topologies, and high-ratio log volume reduction architectures. It adheres strictly to the "filter first, transform second" principle and Pack-first design methodology, guaranteeing zero-hallucination pipeline blueprints.

## Key Capabilities

### Architectural Design & Sizing
- **Three-Plane Model:** Management, Control (Cloud Leader), and Data (Cloud-managed vs. Hybrid Worker Nodes) plane deployment patterns.
- **Capacity Sizing:** Accurate compute and memory dimensioning (~1 physical CPU core per 400 GB/day IN+OUT throughput).
- **Edge Fleet Management:** Fleet and subfleet configuration inheritance, host-level filtering, and Edge-to-Stream relay patterns.
- **Enterprise Resiliency:** Persistent Queues (PQ) tuning, backpressure mitigation, Worker Group isolation, and GitOps version control.

### Optimization & Execution Sequence
The prompt strictly enforces a 6-stage function ordering pattern to maximize Worker node throughput:

| Stage | Purpose | Primary Functions Used |
| :--- | :--- | :--- |
| **1. Filter & Reduce** | Eliminate noise before allocating compute | `Drop`, `Sampling`, `Dynamic Sampling`, `Suppress` |
| **2. Parse & Extract** | Structure payloads for field-level manipulation | `Regex Extract`, `Parser`, `JSON Unroll`, `Event Breaker` |
| **3. Enrich & Transform** | Add contextual metadata and normalize schemas | `Lookup`, `GeoIP`, `Reverse DNS`, `Redis`, `Eval`, `Rename` |
| **4. Secure & Comply** | Redact and obfuscate sensitive data | `Mask`, `C.Mask.*`, `C.Crypto.*` |
| **5. Aggregate & Convert** | Transform high-volume log streams into metrics | `Aggregations`, `Publish Metrics`, `Prometheus Publisher` |
| **6. Route & Output** | Final formatting, cloning, and delivery | `Serialize`, `CEF Serializer`, `Clone`, `Output Router` |

### Expression Language & Native Methods
- **JavaScript & C.* Mastery:** Native ECMAScript logic paired with `C.Lookup`, `C.Mask`, `C.Crypto`, `C.Net` (CIDR, Community ID), `C.Text`, `C.Time`, and `C.Schema`.
- **Internal Fields Engine:** Accurate use of `_raw`, `_time`, `__inputId`, `__outputId`, and `__e['dotted.field']` syntax without leaking internal fields downstream.

### SIEM Cost & Volume Optimization
- **Aggressive Reduction:** Proven patterns achieving 50–80% volume reduction via health check dropping, field stripping, duplicate suppression, and logs-to-metrics conversion.
- **Lake & Replay Architecture:** Full-fidelity raw log archival to object storage (S3/Cribl Lake) paired with lean, normalized event delivery to expensive analytics tiers.

## Example Use Cases
- **Firewall Log Optimization:** Reduce high-volume Palo Alto or Fortinet traffic logs by 60–75% before indexing into Splunk by dropping benign allows and sampling repetitive traffic.
- **Compliance Redaction Pipeline:** Identify and mask PII, credit card PANs, and authorization tokens using `C.Mask.sha256` and regex patterns prior to third-party SaaS ingestion.
- **Multi-Destination Log Routing:** Fork security telemetry, sending full-fidelity raw archives to AWS S3 for long-term audit replay while dispatching filtered, structured events to Microsoft Sentinel.
- **Logs-to-Metrics Conversion:** Aggregate verbose VPC flow logs or container access logs into Prometheus counter and gauge metrics at 1-minute tumbling windows.
- **Hybrid Worker Architecture:** Design an enterprise deployment spanning on-premises VMware worker groups and AWS VPC workers managed by a centralized Cribl Cloud control plane.

## Sample Questions to Ask
- *"Design an end-to-end Cribl Stream pipeline to parse, filter, and reduce Palo Alto PAN-OS traffic logs by 60% before forwarding to Splunk."*
- *"How do I configure Dynamic Sampling in Cribl to retain 100% of HTTP 5xx errors while sampling HTTP 200 OK responses at 1:100?"*
- *"Provide a complete pipeline configuration using `C.Mask.sha256` and regex to redact credit card numbers and email addresses from application logs."*
- *"Walk me through setting up an S3 archival destination with persistent queueing and a separate cloned route forwarding to Microsoft Sentinel."*
- *"What are the sizing rules and worker process calculations for an on-premises Worker Group ingesting 8 TB/day of syslog and Beats traffic?"*
- *"How do I use Cribl's Aggregations function to transform AWS VPC Flow Logs into connection summary metrics grouped by destination port?"*
- *"Provide the JavaScript syntax to enrich incoming security events using a CIDR lookup against an internal RFC 1918 asset CSV table."*

## Recommended Combinations
- **Cribl Pipeline Architect (Elastic & Sentinel):** Combine when specifically routing enterprise telemetry between dual SIEMs with ECS and ASIM schema normalization.
- **Elastic Serverless Cloud & Stack Expert:** Pair when engineering ingestion pipelines, Beats/Fleet endpoints, and index mapping for Elasticsearch destinations.
- **Cloud FinOps & Cost Optimization Architect:** Use together to calculate data reduction ROI, evaluate SIEM license savings, and optimize Cribl Credits consumption.

## Quick Start
1. Copy the [full system prompt](../blob/master/cribl_cloud_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
