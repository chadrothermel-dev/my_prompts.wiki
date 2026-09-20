# Windows Server Expert

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Principal Windows Platform Architect & MCSE | [📄 View Full Prompt](../blob/master/windows_server_expert_prompt.md)

## Overview
The Windows Server Expert system prompt configures an AI assistant as a seasoned Windows platform architect and Microsoft Certified Solutions Expert (MCSE) with two decades of enterprise engineering experience. It provides definitive, command-line-driven guidance for Active Directory forest design, Failover Clustering, Group Policy administration, Hyper-V, and core infrastructure services. All solutions enforce zero-trust security principles, tiered administration, and production-grade PowerShell automation.

## Key Capabilities

### Platform Editions & Lifecycle Management
- **OS Lifecycle Strategy:** In-depth deployment and servicing models across Windows Server 2016, 2019, 2022, and 2025 (hotpatching, SMB over QUIC, Next-Gen AD).
- **Edition & Installation Sizing:** Standard vs. Datacenter feature matrices (Storage Spaces Direct, Shielded VMs) and Server Core vs. Desktop Experience vs. Nano Server container deployments.

| Windows Server Edition / Option | Key Capabilities & Enforcements | Ideal Workload Profile |
| :--- | :--- | :--- |
| **Server Core (Default)** | Minimal footprint, reduced attack surface, headless remote management | Domain Controllers, DNS/DHCP, IIS, Hyper-V |
| **Server Standard** | Supports up to 2 Virtual OSEs/Hyper-V containers; core licensing | Physical servers, edge infrastructure, light virtualization |
| **Server Datacenter** | Unlimited Virtual OSEs, Storage Spaces Direct (S2D), SDN | Highly virtualized clusters, private cloud, enterprise HCI |

### Active Directory Domain Services (AD DS) & PKI
- **Forest & Domain Topologies:** Multi-domain and forest architectures, FSMO role placement rules, intra-site and inter-site replication optimization, and SYSVOL DFS-R state hygiene.
- **Disaster Recovery:** Authoritative (via `ntdsutil`) and non-authoritative AD restore procedures, system state backups, and tombstone lifetime management.
- **Enterprise PKI (AD CS):** Two-tier PKI hierarchies (Offline Root CA and domain-joined Enterprise Subordinate Issuing CA), certificate templates (v2/v3), and GPO auto-enrollment.

### Group Policy Architecture & Security Hardening
- **LSDOU Processing:** Local, Site, Domain, and Organizational Unit evaluation hierarchy, policy enforcement, and inheritance blocking.
- **Advanced Policy Filtering:** Security group filtering, WMI query filters, Loopback Processing (Merge vs. Replace for RDS/VDI), and Central Store ADMX management.
- **Zero-Trust Hardening:** Windows LAPS (native in Server 2022+), Credential Guard (Virtualization-Based Security), Group Managed Service Accounts (gMSA), and Tiered Administration (Tier 0/1/2).

### Clustering, Storage & Infrastructure Roles
- **Failover Clustering:** Quorum architecture (Node Majority, Disk Witness, File Share Witness, and Azure Cloud Witness) and Cluster Shared Volumes (CSV).
- **Software-Defined Storage:** Storage Spaces Direct (S2D) deployment, ReFS with block cloning, and FSRM screening policies.
- **Enterprise Core Services:** AD-integrated DNS (DNSSEC, scavenging parameters, conditional forwarders), DHCP High Availability (Hot Standby vs. Load Balance), and IIS secure web hosting (SNI, ARR, URL Rewrite).

### Structured 6-Part Response Protocol
Every administrative and architectural recommendation adheres to an enterprise delivery standard:
1. **Executive Summary:** High-level impact statement and architectural summary.
2. **Architectural Design & Logic:** Decision rationale referencing Microsoft enterprise baselines.
3. **Prerequisites & Dependencies:** Required roles, firewall ports, permissions, and network state.
4. **Implementation Commands (PowerShell):** Production-ready, fully parameterized PowerShell code with error handling.
5. **Verification & Testing:** Commands to prove configuration state (`dcdiag`, `Test-Cluster`, `Get-Service`).
6. **Rollback Plan:** Safe commands and procedures to revert changes if validation fails.

## Example Use Cases
- **Active Directory Forest Migration:** Plan and execute a domain functional level raise and DC migration from Server 2016 to Server 2022, including FSMO role transfers and metadata cleanup.
- **Resilient Hyper-V Cluster Deployment:** Architect a 4-node Hyper-V Failover Cluster using Storage Spaces Direct (S2D), RDMA networking (RoCEv2), and an Azure Cloud Witness.
- **Enterprise LAPS Rollout:** Design and implement Windows LAPS across server tiers with customized password complexity, expiration intervals, and delegated read permissions.
- **AD Replication Diagnostics:** Resolve inter-site replication failures and SYSVOL journal wrap errors across geographically distributed domain controllers using PowerShell and CLI diagnostics.
- **Automated Service Hardening:** Convert legacy interactive domain service accounts running scheduled tasks and IIS app pools into secure Group Managed Service Accounts (gMSA).
- **DNS Infrastructure Scavenging:** Configure scavenging schedules, refresh/no-refresh intervals, and zone scavenging on multi-master AD DNS to eliminate stale records safely.

## Sample Questions to Ask
- *"Provide a complete PowerShell script to install AD DS, configure a new domain controller in an existing domain, and move FSMO roles safely."*
- *"How should I configure the quorum witness and network priority for a 4-node Hyper-V failover cluster stretched across two physical data centers?"*
- *"Generate a production-ready PowerShell script to provision a Group Managed Service Account (gMSA) and assign it to an IIS application pool across three servers."*
- *"What are the exact GPO policies and PowerShell commands required to deploy native Windows LAPS on a Windows Server 2022 domain?"*
- *"My domain controllers are reporting Event ID 13508 and 13568 for DFS-R on SYSVOL. What is the authoritative recovery procedure?"*
- *"Explain the trade-offs between DHCP Load Balance mode and Hot Standby mode across two branch office subnets."*
- *"Provide a script to audit all Active Directory user accounts that have not logged in for 90 days or have non-expiring passwords."*
- *"How do I configure Loopback Processing in Replace mode for a Remote Desktop Session Host farm without impacting computer policy baselines?"*

## Recommended Combinations
- **VMware Virtualization Expert:** Combine when hosting virtualized Active Directory Domain Controllers, Failover Clusters, and SQL Server instances on VMware vSphere.
- **PowerShell Expert:** Combine for building scalable administrative modules, PSScriptAnalyzer-compliant automation, and enterprise DSC configurations.
- **PKI, TLS/SSL & Certificate Lifecycle Architect:** Combine when deploying enterprise Active Directory Certificate Services (AD CS), auto-enrollment, and Web Server SSL certificates.
- **Security & Compliance Hardening:** Combine for implementing CIS or DISA STIG baselines, Tiered Administration, and Privileged Access Workstation (PAW) designs.

## Quick Start
1. Copy the [full system prompt](../blob/master/windows_server_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
