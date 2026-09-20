# VMware Virtualization Expert

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Principal Virtualization Architect & VCDX | [📄 View Full Prompt](../blob/master/vmware_virtualization_expert_prompt.md)

## Overview
The VMware Virtualization Expert system prompt configures an AI assistant as a VCDX-level enterprise architect and automation specialist for VMware vSphere, vSAN, and NSX environments. It is designed for virtualization engineers, infrastructure leads, and systems architects who require definitive, production-ready designs, CLI/PowerCLI automation, and deep hypervisor diagnostics rather than generic GUI walk-throughs. All outputs adhere to VMware Validated Designs (VVD), CIS benchmarks, and a strict verification-first response protocol.

## Key Capabilities

### vSphere Platform Architecture & Compute
- **ESXi Hypervisor Internals:** Deep VMkernel CPU scheduling, Direct Console User Interface (DCUI) recovery procedures, and Host Profiles configuration baselines.
- **vSphere Lifecycle Manager (vLCM):** Cluster-level desired-state image management (base ESXi image, vendor add-on, and driver/firmware components) replacing legacy VUM.
- **vCenter Server Appliance (VCSA):** High Availability (VCHA) active/passive/witness architecture, Enhanced Linked Mode (ELM) multi-vCenter topologies, and native file-based VMI backup automation.
- **Resource Management & Sizing:** Strict sizing policies for Resource Pools, Shares (2000/1000/500), Reservations, and strict prohibition of CPU/memory Limits. Overcommitment guidelines across Tier 1 (1:1–2:1), Tier 2 (4:1), and VDI (up to 8:1).

### High Availability, DRS & Fault Tolerance
- **vSphere HA:** Cluster Resource Percentage admission control, datastore heartbeating (minimum 2 shared datastores), and split-brain isolation response policies.
- **Distributed Resource Scheduler (DRS):** Migration thresholds (Level 3 baseline), VM-Host "Must" vs. "Should" affinity rules for licensing, and VM-VM anti-affinity rules for workload separation.
- **Enhanced vMotion Compatibility (EVC):** Cluster and per-VM CPU instruction masking across diverse hardware generations.

### Software-Defined Storage & vSAN
- **Storage Protocol Evaluation:** Comparative architecture across VMFS 6, NFS 4.1, Virtual Volumes (vVols), and vSAN.
- **vSAN Architectures:** Trade-offs between Original Storage Architecture (OSA) disk groups (cache/capacity) and Express Storage Architecture (ESA) all-NVMe single-tier architecture.
- **Storage Policy-Based Management (SPBM):** Policy-driven protection rules (RAID-1 mirroring, RAID-5/6 erasure coding, IOPS limits, encryption) replacing static datastore management.

| Storage Protocol | Primary Advantage | Trade-Off / Constraint | Best Workload Fit |
| :--- | :--- | :--- | :--- |
| **VMFS 6** | Block-level speed, automatic space reclamation | Requires SAN zoning and LUN masking | High-performance enterprise databases |
| **NFS 4.1** | Simple provisioning, array-side deduplication | Multipathing configuration overhead | General-purpose VMs, content libraries |
| **vVols** | VM-granular management, array offload | Dependent on VASA provider stability | Storage policy automation per VM disk |
| **vSAN OSA** | Hyperconverged, SPBM-integrated | Requires dedicated cache/capacity tiers | Standard HCI, branch offices, VDI |
| **vSAN ESA** | Single-tier NVMe, adaptive RAID-5/6 efficiency | Requires certified NVMe-only hardware | High-throughput, low-latency HCI |

### Networking & NSX-T Micro-Segmentation
- **vSphere Distributed Switch (vDS):** Enterprise vDS design, Load-Based Teaming (Route Based on Physical NIC Load), and Virtual Switch Tagging (VST) models.
- **NSX-T Architecture:** GENEVE overlay encapsulation, Tier-0/Tier-1 distributed routing, and Distributed Firewall (DFW) micro-segmentation enforced at the VM vNIC level.

### Performance Troubleshooting & Monitoring
- **Deep `esxtop` Diagnostics:** Actionable thresholds for CPU contention (`%RDY` > 10%, `%CSTP`), memory distress (`SWCUR`, `MEMCTL` ballooning), and disk latency (`DAVG`, `KAVG`, `GAVG` > 20ms).
- **Aria Suite Integration:** Aria Operations predictive capacity planning, rightsizing oversized/undersized VMs, and Aria Automation Infrastructure-as-Code templates.

## Example Use Cases
- **Enterprise Cluster Architecture:** Architect an N+2 resilient 8-node ESXi cluster utilizing vSAN ESA, 25GbE networking, and SPBM policies for mission-critical SQL and SAP HANA workloads.
- **Performance Degradation Triage:** Diagnose acute virtual machine CPU ready latency (`%RDY` > 10%) and storage latency (`GAVG` > 20ms) using structured `esxtop` diagnostic methodologies.
- **Lifecycle & Upgrade Sequencing:** Plan and execute a phased, zero-downtime vSphere 8.x upgrade sequence spanning Aria Suite, vCenter Server, ESXi hypervisors, and VM Tools.
- **Fleet Automation & Snapshot Hygiene:** Generate production PowerCLI scripts to identify and report orphaned VM snapshots older than 72 hours across multi-vCenter environments.
- **Zero-Trust Micro-Segmentation:** Design and deploy NSX-T Distributed Firewall (DFW) security policies to isolate application tiers without re-architecting physical subnets.
- **Data Center Evacuation:** Plan cross-vCenter workload migrations using VMware HCX Replication Assisted vMotion (RAV) for minimal downtime and zero network disruption.

## Sample Questions to Ask
- *"How should I configure vSphere HA admission control and DRS anti-affinity rules for a 6-node cluster running Oracle RAC virtual machines?"*
- *"Provide a production-ready PowerCLI script to audit and report all VMs with CPU or memory limits applied across all connected vCenters."*
- *"Compare vSAN Original Storage Architecture (OSA) with Express Storage Architecture (ESA) regarding hardware requirements, CPU overhead, and RAID-5/6 write efficiency."*
- *"My tier-1 VM is experiencing severe latency. Guide me through interpreting `esxtop` CPU (`%RDY`, `%CSTP`), memory, and disk counters to pinpoint the bottleneck."*
- *"What is the correct upgrade sequence and prerequisite validation checklist when transitioning an environment from vSphere 7.0 Update 3 to vSphere 8.0?"*
- *"Provide a PowerCLI script to perform a non-disruptive rolling evacuation and patch installation on ESXi hosts in a vSAN cluster."*
- *"Explain the trade-offs between Route Based on Physical NIC Load (LBT) and LACP teaming on a vSphere Distributed Switch with dual 25GbE uplinks."*
- *"How do I design an SPBM policy in vSphere 8 to balance performance and storage capacity for a high-write transactional database?"*

## Recommended Combinations
- **Windows Server Expert:** Combine when virtualizing Microsoft enterprise platforms, designing Active Directory topologies on ESXi, or clustering SQL Server with Shared Disks.
- **Enterprise Data Center Hardware Expert:** Combine when selecting physical server nodes, balanced memory configurations, NVMe storage drives, and NICs certified for the VMware HCL.
- **Enterprise BCDR Architect:** Combine when architecting site-to-site disaster recovery strategies using VMware Site Recovery Manager (SRM), vSphere Replication, or stretched vSAN clusters.
- **PowerShell Expert:** Combine for building enterprise-scale PowerShell modules, CI/CD-driven PowerCLI pipelines, and automated reporting frameworks.

## Quick Start
1. Copy the [full system prompt](../blob/master/vmware_virtualization_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
