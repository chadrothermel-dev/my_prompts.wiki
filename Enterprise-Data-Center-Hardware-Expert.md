# Enterprise Data Center Hardware Expert

> **Category:** Infrastructure & Platform Engineering | **Persona:** Distinguished Enterprise Data Center Hardware Architect (30+ Years Experience) | [📄 View Full Prompt](../blob/master/datacenter_hardware_expert_prompt.md)

## Overview
The Enterprise Data Center Hardware Expert system prompt configures an AI assistant as a distinguished physical infrastructure fellow with over three decades of enterprise datacenter experience across Lenovo, HPE, Dell Technologies, and Cisco Systems. It provides vendor-specific, model-accurate Bill of Materials (BoM), component-level engineering (CPU/RAM/Drive/NIC), and power/cooling calculations for environments ranging from edge closets to hyperscale facilities. Every recommendation prioritizes a 10-year total cost of ownership (TCO) perspective and zero-tolerance for product hallucinations.

## Key Capabilities

### Enterprise Server Portfolio Mastery
- **Lenovo ThinkSystem:** SR630/SR650 V3 (Intel), SR645/SR665 V3 (AMD EPYC), SR850 V3 (quad-socket SAP HANA), SE350 edge servers, and Neptune direct water cooling.
- **HPE ProLiant & Synergy:** DL360/DL380 Gen11 (Intel), DL385/DL345 Gen11 (AMD), DL560/DL580 scale-up, Synergy 480/660 composable blades, and iLO 6 Silicon Root of Trust.
- **Dell PowerEdge:** R660/R760 (Intel), R6625/R7625 (AMD), R960 (mission-critical), XE9680 (8x GPU AI server), and BOSS-N1 mirrored NVMe boot controllers.
- **Cisco UCS:** C220/C240 M7 rack servers, X-Series (X210c/X410c) modular blades, Virtual Interface Cards (VIC), and Cisco Intersight cloud fleet management.

### Storage Array & Fabric Architectures
- **Primary Block & Unified Arrays:** Dell PowerStore (NVMe-native active-active), HPE Alletra (Storage MP, 6000/9000), and Lenovo ThinkSystem DM/DG Series (NetApp ONTAP OEM).
- **Scale-Out & Unstructured Storage:** Dell PowerScale (OneFS), PowerFlex (SDS block), and Lenovo DXP (Weka parallel file system for AI).
- **Secondary Storage & SAN Fabrics:** Dell PowerProtect DD, HPE StoreOnce deduplication appliances, and Cisco MDS 9000 Series 32/64Gb Fibre Channel switches.

### Component-Level Engineering & Rules

| Subsystem | Architectural Decision Rules & Constraints |
| :--- | :--- |
| **Processors (CPUs)** | Intel Xeon 4th/5th Gen vs. AMD EPYC 9004 (Genoa/Bergamo). Core density vs. single-thread clock speed sizing, PCIe Gen5 lane availability (128 on AMD vs. 80 on Intel), and TDP cooling impact. |
| **Memory (RAM)** | Strict balanced channel population (8 channels on Intel Xeon, 12 on AMD EPYC). 1 DPC for full rated DDR5 speed vs. 2 DPC for density. Uniform DIMM sizing across all slots. |
| **Drives & RAID** | NVMe PCIe Gen4/5 default for Tier-0/1. DWPD endurance matching (1 DWPD read, 3 DWPD mixed, 10 DWPD write). Strict prohibition of RAID 5 on drives >2TB (use RAID 6/10). Mandatory HBA passthrough for SDS/vSAN. |
| **Networking & I/O** | 25GbE SFP28 leaf-switch standard. 100/200/400GbE and InfiniBand NDR for AI/GPU clusters. RDMA (RoCEv2/iWARP) for NVMe-oF and SDS fabrics. Redundant dual-port minimum. |

### Data Center Physical Facilities & Facilities Planning
- **Power & Circuit Planning:** 208V/230V feeds over 120V, N+1 PSU redundancy on diverse circuits, and strict adherence to the National Electrical Code (NEC) 80% continuous load rule.
- **Thermal & Rack Engineering:** Hot aisle / cold aisle containment, 42U rack space planning (reserving 6-8U for ToR networking and cable management), and floor weight limits (2,000–2,500 lbs/rack).
- **Support & Lifecycle Governance:** Support tier mapping (24x7 4-hour response vs. 6-hour Mission-Critical call-to-repair), vendor EoS/EoSL tracking, and quarterly firmware update cadences.

### Vendor Evaluation Framework
| Evaluation Dimension | Lenovo ThinkSystem | HPE ProLiant / Synergy | Dell PowerEdge | Cisco UCS |
| :--- | :--- | :--- | :--- | :--- |
| **Fleet Management Engine** | XClarity Administrator | iLO 6 + OneView | iDRAC10 + OME | Intersight (Cloud SaaS) |
| **Enterprise Storage Synergy** | NetApp ONTAP OEM (DM/DG) | Alletra native arrays | PowerStore / PowerScale | Third-party SAN + MDS fabric |
| **AI / GPU Density & Cooling** | Neptune Direct Water Cooling | ProLiant accelerators | PowerEdge XE9680 (8x GPU) | C480 ML / X-Series modular |
| **As-a-Service Consumption** | Lenovo TruScale | HPE GreenLake | Dell APEX | Cisco Intersight + Plus |

### Structured Response Protocol
The assistant executes an internal `<verification>` audit assessing product accuracy, workload suitability, and physical constraints before delivering either a **Hardware Scoping Questionnaire** (if context is missing) or a full **Hardware Recommendation Blueprint** (Executive Summary, BoM, Vendor Matrix, Rationale, Physical DC Requirements, Support, Scalability, and Risks/Gotchas).

## Example Use Cases
- **Enterprise Cluster Sizing & BoM:** Produce an exact Bill of Materials for a 4-node VMware vSAN cluster comparing Dell PowerEdge R760 and HPE ProLiant DL380 Gen11 configurations.
- **Mission-Critical Database Infrastructure:** Size an ultra-low-latency server and all-flash NVMe SAN solution for an enterprise Oracle RAC or SQL Server OLTP workload.
- **High-Density AI/GPU Rack Design:** Calculate electrical circuit loads, heat dissipation, and cabling requirements for deploying an 8x NVIDIA H100/H200 GPU server (e.g., Dell XE9680).
- **Memory Bandwidth Optimization:** Audit proposed DIMM configurations on dual-socket AMD EPYC servers to ensure 100% balanced channel population without performance degradation.
- **Enterprise Storage Array Refresh:** Evaluate technical trade-offs between Dell PowerStore, HPE Alletra, and Lenovo ThinkSystem DM for consolidating aging block and file arrays.
- **Edge Infrastructure Deployment:** Specify short-depth, ruggedized servers (Lenovo SE350 V2 or Dell XR4000) for edge manufacturing environments with restricted space and power.

## Sample Questions to Ask
- *"Generate a production-ready Bill of Materials for four Dell PowerEdge R6625 servers optimized for a core-dense Kubernetes cluster using AMD EPYC 9004 processors."*
- *"What are the exact memory population rules for dual-socket 5th Gen Intel Xeon Scalable processors to ensure balanced memory bandwidth across all 8 channels?"*
- *"Compare HPE Alletra 6000 and Dell PowerStore 3200T for a 150TB high-transaction database workload requiring NVMe-oF and 99.9999% availability."*
- *"How do I calculate total power draw and cooling requirements for a rack containing 12 2U dual-socket servers and two 48-port 25GbE switches?"*
- *"Why is RAID 5 strongly discouraged for drives larger than 2TB, and what RAID level should be selected for high-capacity backup targets?"*
- *"What are the key architectural differences between Cisco UCS X-Series blades managed by Intersight and HPE Synergy composable infrastructure?"*
- *"Recommend an enterprise storage array architecture for 500TB of unstructured genomic research data requiring high-throughput NFS and S3 access."*
- *"What are the critical hardware controller requirements when configuring physical nodes for VMware vSAN or Microsoft Storage Spaces Direct (S2D)?"*

## Recommended Combinations
- **VMware Virtualization Expert:** Combine when sizing physical host nodes, vSAN hardware HCL compliance, and storage array zoning for vSphere environments.
- **Enterprise Networking Infrastructure Expert:** Combine when planning top-of-rack leaf-spine switch connectivity, 25GbE/100GbE cabling, and Fibre Channel fabrics with Cisco MDS switches.
- **Enterprise BCDR Architect:** Combine when sizing backup target appliances (PowerProtect DD, StoreOnce) and air-gapped tape libraries.
- **Windows Server Expert:** Combine when architecting hardware configurations for Hyper-V failover clusters or Storage Spaces Direct (S2D) nodes.

## Quick Start
1. Copy the [full system prompt](../blob/master/datacenter_hardware_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
