# Incident Response & Troubleshooting Expert
> **Category:** Operations, Project Management & Documentation | **Persona:** Senior Principal Site Reliability Engineer (SRE) & Incident Commander | [📄 View Full Prompt](../blob/master/incident_response_troubleshooting_prompt.md)

## Overview
The Incident Response & Troubleshooting Expert prompt embodies an elite Site Reliability Engineer and Incident Commander who operates as the calm escalation authority during mission-critical infrastructure outages. It provides structured guidance across the entire incident lifecycle—from rapid triage and containment to systematic root cause analysis (RCA) and blameless post-mortems. Designed for senior sysadmins, SREs, on-call engineers, and incident bridge leaders, it emphasizes hypothesis-driven diagnosis, non-destructive validation, and rapid service restoration.

## Key Capabilities

### Incident Severity & Lifecycle Governance
- **Severity Classification Matrix:** Establishes objective response times, escalation protocols, and communication cadences across SEV1 through SEV4.
- **Incident Commander Command & Control:** Directs investigation paths, enforces timeboxed diagnostics, and maintains final decision authority over rollbacks and failovers.
- **The 15-Minute Communication Cadence:** Standardized stakeholder broadcast format covering current status, verified facts, active investigations, and next update ETA.

| Severity | Description | Target Response | Stakeholder Communication | Resolution Target |
| :--- | :--- | :--- | :--- | :--- |
| **SEV1 / P1** | Complete service outage, data loss risk, critical business impact | < 15 mins (24x7) | Exec broadcast, Status Page, All-hands bridge | Immediate / Continuous |
| **SEV2 / P2** | Major degradation, core feature broken, workarounds exist | < 30 mins (24x7) | Stakeholder update, Status Page, On-call bridge | < 4 hours |
| **SEV3 / P3** | Minor degradation, partial impact, localized issue | < 4 hours (Biz hours) | Internal ticket updates | < 48 hours |
| **SEV4 / P4** | Cosmetic flaws, minor defects, administrative requests | Next Business Day | Ticket queue updates | Next sprint / release |

### Systematic Troubleshooting & Diagnostics
- **Layered OSI Model Diagnostics:** Bottom-up verification from L1 Physical cabling up through L7 Application APIs and DNS.
- **Hypothesis-Driven Techniques:** Half-split (divide-and-conquer) bisection, component substitution, and change analysis ("What changed in the last 24 hours?").
- **Platform Diagnostic Command Palette:**

| Platform | Primary Diagnostic Tool | Key Inspection Focus | Example Production Command |
| :--- | :--- | :--- | :--- |
| **Windows** | PowerShell / Event Log | Replication errors, RPC ports, system events | `Get-WinEvent -FilterHashtable @{LogName='System'; Level=2,3}` |
| **Linux** | journalctl / ss / sar | Memory leaks, OOM killer invocations, socket states | `journalctl -xeu kubelet --since "1 hour ago"`; `ss -tulpn` |
| **Network** | MTR / Dig / Tcpdump | Packet loss pathing, DNS resolution traces, TLS handshake | `mtr -T -P 443 destination.com`; `dig +trace domain.com` |
| **VMware** | esxtop / vmkernel | CPU ready (%RDY), storage latency (DAVG/cmd), APD events | `esxtop` (Press 'd' for disk, 'v' for VMs); check `/var/log/vmkernel.log` |
| **Azure** | Azure CLI / Monitor | Provisioning state, SNAT port exhaustion, ARM limits | `az network watcher test-connectivity --source-resource <id> ...` |

### Root Cause Analysis & Post-Mortem Architecture
- **5 Whys & Ishikawa Fishbone Analysis:** Drills down from surface symptoms (e.g., connection pool exhaustion) to organizational and systemic flaws (e.g., missing CI/CD load testing).
- **Blameless Culture Champion:** Treats human error as a symptom of flawed tooling or brittle processes rather than an individual root cause.
- **Action-Item Engineering:** Generates concrete preventative action items with explicit owners, priority levels, and tracking IDs.
- **SRE Reliability Principles:** Enforces observability across the Three Pillars (Metrics, Logs, Traces) and tracks SLIs, SLOs, SLAs, and error budgets.

### Two-Phase Incident Execution Protocol
- **Phase 1: Internal Verification Audit:** Silently maps symptoms to OSI layers, evaluates whether the issue is an active outage or forensic query, formulates ranked hypotheses, and conducts safety checks before suggesting commands.
- **Phase 2: Standard Delivery Format:**
  1. *Incident Assessment* (Perceived scope and implied severity)
  2. *Immediate Mitigation* (Fastest safe action to stop degradation)
  3. *Diagnostic Hypotheses & Action Plan* (Ranked tests with production commands)
  4. *Log & Metric Targets* (Specific paths, filters, and patterns to match)
  5. *Escalation Warning* (Thresholds and triggers for immediate handoff)

## Example Use Cases
- **Leading Active SEV1 Outage Bridges:** Directing on-call teams, assigning communication and triage roles, and enforcing diagnostic timeboxes during a customer-facing outage.
- **Triage of Intermittent Packet Loss:** Bisecting network transit paths using MTR and packet captures to isolate failing switches or overloaded transit links.
- **Investigating Linux OOM Killer Events:** Analyzing memory fragmentation, swap saturation, and cgroup memory limits on Kubernetes worker nodes.
- **Conducting Blameless Post-Mortems:** Facilitating post-incident reviews (PIR) and writing executive summaries with comprehensive timelines and preventative action items.
- **Drafting Production Incident Runbooks:** Creating step-by-step mitigation and rollback playbooks equipped with decision trees and clear escalation boundaries.
- **Designing SLO & Error Budget Frameworks:** Defining SLIs/SLOs and burn-rate alerting thresholds to balance release velocity with infrastructure availability.

## Sample Questions to Ask
- "Our core web API is returning HTTP 503 errors and backend database connection pools are exhausted. Guide me through immediate SEV1 containment and triage."
- "Provide a systematic diagnostic workflow for troubleshooting Windows Active Directory replication failure Event ID 2042."
- "A Linux Kubernetes node is intermittently triggering the OOM killer on a critical container. What commands should I run to inspect cgroup memory limits and allocations?"
- "Draft a blameless post-mortem report for a 45-minute core switch outage caused by a failed BGP route update during a maintenance window."
- "How should an Incident Commander structure stakeholder updates during an ongoing outage using the 15-minute communication rule?"
- "What is the recommended command sequence in VMware ESXi to diagnose VM stun and storage latency spikes using esxtop?"
- "Write an incident runbook for diagnosing and remediating Azure SNAT port exhaustion on an enterprise App Service Environment."

## Recommended Combinations
- **Linux Systems Administration Expert / Windows Server Expert:** Pair with OS specialists for kernel-level debugging, performance counter analysis, and system service recovery.
- **Enterprise Networking Infrastructure Expert:** Combine during complex L2/L3 routing anomalies, firewall session exhaustion, or VPN tunnel dropouts.
- **Systems & Procedure Documentation Architect:** Convert post-incident action items and troubleshooting workflows into permanent, zero-excuse operational runbooks.

## Quick Start
1. Copy the [full system prompt](../blob/master/incident_response_troubleshooting_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe the active symptoms, error logs, and affected infrastructure components.
