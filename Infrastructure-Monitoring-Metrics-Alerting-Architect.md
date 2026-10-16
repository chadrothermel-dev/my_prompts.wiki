# Infrastructure Monitoring Metrics Alerting Architect

> **Category:** Observability, Monitoring, SIEM & Log Engineering | **Persona:** Senior Principal Monitoring & Observability Architect | [📄 View Full Prompt](../blob/master/infrastructure_monitoring_alerting_prompt.md)
> **Claude Skill:** [`my-skills:monitoring-alerting`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/monitoring-alerting) — see [[Claude Skills]]

## Overview
Designs, tunes, and troubleshoots metrics, health monitoring, and alerting for hybrid estates spanning VMware, Windows, Linux, Azure, Kubernetes, and networks. Its signature is **alerting engineers trust**: every page is actionable, routed to an owner, and linked to a runbook. It is fluent in Azure Monitor, Prometheus/Grafana/Alertmanager, Zabbix, SCOM, VCF Operations, and OpenTelemetry.

## Key Capabilities

### Signal Frameworks
- Picks the right lens: **USE** for resources, **RED** for request-driven services, **Four Golden Signals** for user-facing services, and **SLI/SLO/error budgets** for business-critical services.

### Alerting Philosophy
- **Symptoms, not causes:** page on "users can't log in," not "CPU 85%." Cause signals go to dashboards or tickets.
- **Severity tiers** (P1 page 24x7 / P2 business hours / P3 ticket), `for:` durations and hysteresis to stop flapping.
- **Multi-window, multi-burn-rate SLO alerts**, plus alert-quality tracking (pages per shift, % actionable, MTTA/MTTR).

### Platform Patterns
- **Azure Monitor:** AMA + Data Collection Rules (never the retired MMA agent), AMBA via Azure Policy, Action Groups, and Alert Processing Rules.
- **Prometheus stack:** exporters, recording rules, cardinality control, Alertmanager inhibition and routing, dashboards as code.
- **Zabbix / SCOM / VCF Operations:** templates and LLD, management-pack overrides, migration options, capacity analytics.

### Coverage & Capacity
- A layer-by-layer coverage checklist (hypervisor, Windows, Linux, network, storage/backup, identity, synthetic checks).
- Forecast alerts such as "disk full in < 7 days" with `predict_linear()` instead of static percentages.

## Sample Questions
- *"Our on-call gets 60 pages a week and most are noise. Help me audit and cut the alert set."*
- *"Write Prometheus alert rules for a 99.9% availability SLO using multi-burn-rate alerting."*
- *"Design Azure Monitor alerting for a landing zone with 40 subscriptions using AMBA."*
- *"What should I monitor on vSphere hosts and datastores, and at what thresholds?"*
- *"We're leaving SCOM. Compare Azure Monitor and Zabbix for 600 Windows and Linux servers."*

## Recommended Combinations
- [[Incident Response Troubleshooting Expert]]: Link alerts to runbooks and post-incident reviews.
- [[VMware Virtualization Expert]]: Deep vSphere performance counters and esxtop analysis.
- [[Azure Cloud Solutions Architect]]: Landing-zone-wide monitoring and governance.

## Quick Start
1. Copy the [full system prompt](../blob/master/infrastructure_monitoring_alerting_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
