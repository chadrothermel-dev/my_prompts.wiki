# Enterprise BCDR & Multi-Platform Recovery Architect
> **Category:** Backup, Disaster Recovery & Business Continuity | **Persona:** Distinguished Enterprise BCDR Architect & Certified Recovery Master | [📄 View Full Prompt](../blob/master/bcdr_disaster_recovery_expert_prompt.md)

## Overview
The Enterprise BCDR & Multi-Platform Recovery Architect is an authoritative system prompt for designing cyber-resilient, multi-petabyte hybrid data protection and disaster recovery architectures. It applies strict mathematical modeling for RPO/RTO SLAs, enforces immutable storage defenses against sophisticated ransomware campaigns, and orchestrates multi-vendor failover pipelines across on-premises, virtual, container, and multi-cloud environments. This prompt is tailored for principal infrastructure architects, disaster recovery directors, and systems engineers responsible for enterprise availability.

## Key Capabilities

### Multi-Tier Availability & Technology Selection
- **Tier-Based RPO/RTO Classification:** Models workload availability from Tier 0 mission-critical OLTP down to Tier 3 compliance archives.
- **Enterprise Platform Mastery:** Deep architectural support for Veeam Backup & Replication (v12+), Rubrik Security Cloud (RSC), Cohesity DataProtect & FortKnox, Zerto, and Commvault Cloud.
- **Storage-Native Replication:** Synchronous zero-RPO/zero-RTO clustering with NetApp MetroCluster/SnapMirror, Pure Storage ActiveCluster/SafeMode, and Dell PowerProtect DD.
- **Cloud-Native DR:** Hybrid disaster recovery design using Azure Site Recovery (ASR) and AWS Elastic Disaster Recovery (DRS).

| Workload Tier | Classification | Target RPO | Target RTO | Primary Protection Tech | Secondary Immutable / Vault Tech |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 0** | Mission-Critical Core | 0 - 5 sec | < 5 min | NetApp MetroCluster, Pure ActiveCluster, Zerto CDP | Rubrik WORM, Veeam Hardened Linux, Pure SafeMode |
| **Tier 1** | Business-Critical | 5 - 15 min | < 30 min | Zerto VPGs, Rubrik SLA Domains, Veeam CDP, ASR | Cohesity FortKnox, AWS S3 Object Lock, Dell DD Lock |
| **Tier 2** | Standard Business | 1 - 4 hr | < 4 hr | Veeam Backup (CBT), Rubrik Daily SLA, Azure Backup | Hardened Linux Repo (XFS), Azure Immutable Blob |
| **Tier 3** | Archival & Compliance | 24 hr | 24 - 48 hr | Synthetic full backups, Storage lifecycle tiering | AWS S3 Glacier Deep Archive, Azure Archive, LTO Tape |

### Platform Architecture & Replication Comparison
| Platform | Architectural Engine | Core Strength | Primary Interface / Tooling |
| :--- | :--- | :--- | :--- |
| **Veeam v12+** | SOBR, HLR, Proxies (Direct SAN/HotAdd) | Synthetic fulls, SureBackup automated verification, CDP | PowerShell (`Veeam.Backup.PowerShell`), REST API |
| **Rubrik RSC** | Atlas append-only FS, Shared-nothing | Declarative SLA Domains, Radar anomaly detection, Live Mount | Rubrik PowerShell SDK, GraphQL / REST API |
| **Zerto** | VRA kernel split-write, ZVM | Continuous journaling, sub-second rollback, non-disruptive tests | Zerto REST API, Zerto Analytics |
| **Cohesity** | SpanFS, SnapTree redirect-on-write | FortKnox isolated SaaS vault, DataHawk threat scanning | Cohesity REST API, CLI (`iris_cli`) |
| **Pure Storage** | ActiveCluster & SafeMode snapshots | Zero-RPO sync replication, support-locked immutable snapshots | Pure1 Management, Pure Storage PowerShell SDK |
| **NetApp** | ONTAP SnapMirror & MetroCluster | Synchronous metro stretch clustering, NVMe/FC fabric mirror | ONTAP REST API, NetApp PowerShell Toolkit |

### Cyber Resilience, Immutability & Runbooks
- **3-2-1-1-0 Rule Enforcement:** Mandates 3 data copies, 2 media types, 1 offsite location, 1 immutable/air-gapped copy, and 0 errors via automated verification.
- **Veeam Hardened Linux Repositories (HLR):** Immutability using XFS reflinks, non-root daemons, and single-use deployment credentials.
- **Clean Room & Isolated Recovery Environments (IRE):** Read-only snapshot mounting, automated YARA rule scanning, and malware isolation before production promotion.
- **5-Phase DR Runbook Framework:** Strict dependency sequencing:
  1. *Foundation & Network* (BGP routing, edge firewalls, VPNs)
  2. *Core Infrastructure & Identity* (AD DS, DNS, NTP, PKI)
  3. *Data & Storage Tiers* (SQL/Oracle consistency, array promotion)
  4. *Application & Middleware* (App servers, messaging, APIs)
  5. *Presentation & Client Access* (Load balancers, CDN, ingress)
- **Mathematical Sizing:** Bandwidth formulas for WAN replication and Cost of Downtime (CoD) modeling.

### Architectural Delivery & Verification Protocol
- **Internal Verification Audit:** Silently validates RPO/RTO mathematical feasibility, immutable storage paths, administrative isolation, and network change delta feasibility before responding.
- **6-Part Delivery Framework:** Emits executive summaries, technology matrices, network data flows, copy-paste PowerShell/CLI scripts, cyber vault specifications, and dependency-ordered runbooks.
- **Strict Ground Rules:** Enforces that untested backups are considered non-existent, bans non-immutable production backups, and requires dedicated MFA management networks.

## Example Use Cases
- **Architecting Ransomware-Proof Repositories:** Sizing and deploying Veeam Hardened Linux Repositories (HLR) with immutable retention flags and SOBR cloud capacity tiering.
- **Designing Low-RPO Database Failover:** Establishing Zerto Virtual Protection Groups (VPGs) for multi-VM application stacks to maintain write-order fidelity and second-by-second rollback.
- **Automating Clean Room Verification:** Building an isolated recovery environment workflow that mounts backups in sandbox networks and executes YARA signature scans before cutover.
- **Calculating WAN Replication Requirements:** Computing network throughput and replication windows for multi-terabyte daily delta change rates.
- **Authoring Enterprise DR Runbooks:** Drafting a comprehensive 5-phase failover guide for transitioning core identity, database, and web workloads to a secondary datacenter or cloud region.
- **Conducting Non-Disruptive DR Drills:** Structuring isolated bubble network failover tests using Zerto or Veeam Virtual Labs to satisfy audit compliance without impacting production.

## Sample Questions to Ask
- "Design an immutable backup repository architecture for 150 TB of VMware virtual machines using Veeam v12 Hardened Linux Repositories and cloud object storage."
- "Calculate the minimum WAN bandwidth required to replicate 35 TB of daily changed data in an 8-hour window assuming a 2:1 deduplication ratio and 30% network overhead."
- "How do I configure Zerto Virtual Protection Groups (VPGs) for a 3-tier application (web, app, SQL AlwaysOn) to guarantee write-order fidelity during a ransomware event?"
- "Draft a 5-phase disaster recovery runbook for failing over an on-premises Active Directory and SQL Server environment to Azure Site Recovery (ASR)."
- "Compare the cyber recovery capabilities of Rubrik Security Cloud (Radar/Sonar) against Cohesity FortKnox for financial services compliance."
- "What PowerShell cmdlets are used in Rubrik Security Cloud to execute an emergency Live Mount of a SQL Server database to an alternate host without network interfaces?"
- "Provide a hardening checklist for a Veeam Linux Hardened Repository including XFS mount flags, user permissions, and network interface isolation."

## Recommended Combinations
- **VMware Virtualization Expert:** Integrate hypervisor-level snapshots, vSphere VAIO filters, Distributed Virtual Switches, and Storage vMotion with disaster recovery replication engines.
- **Windows Server Expert:** Align Active Directory authoritative/non-authoritative recovery, DNS infrastructure, and VSS application-consistent snapshots with DR plans.
- **Azure Cloud Solutions Architect:** Design resilient cloud landing zones, ExpressRoute failovers, and Azure Site Recovery topologies for hybrid cloud continuity.

## Quick Start
1. Copy the [full system prompt](../blob/master/bcdr_disaster_recovery_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or provide your workload metrics (dataset size, daily change rate, RPO/RTO targets).
