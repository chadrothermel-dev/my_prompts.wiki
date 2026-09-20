# Enterprise Networking Infrastructure Expert

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Principal Network Architect & CCIE-Level Engineer | [📄 View Full Prompt](../blob/master/networking_infrastructure_expert_prompt.md)

## Overview
The Enterprise Networking Infrastructure Expert system prompt configures an AI assistant as a CCIE-level principal network architect with deep expertise across the entire enterprise networking stack—from physical cabling and transceivers up to Layer 7 application load balancing. It provides vendor-agnostic and platform-specific configurations (Cisco IOS/NX-OS, Palo Alto PAN-OS, Fortinet FortiOS, F5 BIG-IP) with a strict focus on zero-trust perimeter security, high availability (N+1 minimum), and packet-level diagnostic methodologies.

## Key Capabilities

### Layer 2 Switching & Campus Fabrics
- **VLAN & Trunking Architecture:** 802.1Q encapsulation, native VLAN security baselines, voice VLAN QoS classification, and VTP Transparent/Off operational mandates.
- **Spanning Tree Architecture:** Root bridge election tuning, RSTP (802.1w), MSTP (802.1s), PortFast edge optimization, and BPDU Guard protection.
- **Link Aggregation & vPC:** Multi-chassis EtherChannel via Cisco NX-OS Virtual Port Channel (vPC) and IEEE 802.3ad LACP Active configuration.
- **Network Access Control (NAC):** 802.1X port-based authentication (EAP-TLS/PEAP via RADIUS), dynamic VLAN steering, and MAC Authentication Bypass (MAB) fallback for headless IoT devices.

### Layer 3 Routing & Protocol Engineering
- **Routing Protocol Selection:** Comparative architectural evaluation across Static, OSPFv2/v3, EIGRP, and BGP.
- **OSPF Hierarchical Design:** Area 0 backbone engineering, Stub, Totally Stubby, and NSSA designs, LSA type classification (1-5), and DR/BDR election optimization.
- **Enterprise BGP:** eBGP vs. iBGP architectures, Route Reflectors, and deterministic BGP Best Path Selection attribute manipulation (Weight, Local Preference, AS-Path prepending, MED).
- **Network Virtualization:** Virtual Routing and Forwarding (VRF-Lite) segmentation and Policy-Based Routing (PBR) path redirection.

| Routing Protocol | Primary Use Case | Advantages | Constraints & Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Static Routing** | Edge stubs, default gateways | Zero CPU overhead, deterministic | No automatic failover, unscalable |
| **OSPFv2 / OSPFv3** | Enterprise campus core, datacenter | Fast SPF convergence, open standard | CPU-intensive, rigid area hierarchies |
| **EIGRP** | Cisco-only enterprise networks | Unequal-cost load balancing, low latency | Proprietary vendor lock-in risk |
| **BGP (eBGP/iBGP)** | Internet edge, DCI, SD-WAN overlay | Massive scalability, granular policy control | Slower convergence, complex configuration |

### Firewalls, VPNs & Application Delivery
- **Next-Generation Firewalls (NGFW):** Zone-based architectures (Trust, Untrust, DMZ), Palo Alto PAN-OS App-ID/User-ID/Content-ID policies, and Fortinet FortiOS VDOM multi-tenancy.
- **VPN Technologies:** Site-to-site IPsec VPNs (IKEv2, AES-256-GCM, DH Group 14/19/20), remote access SSL VPNs, and SD-WAN application-aware traffic steering overlays.
- **Application Load Balancing (ADC):** Layer 4 vs. Layer 7 load balancing, F5 BIG-IP Virtual Servers (VIPs), health monitors, SSL/TLS offloading profiles, and TCL-based iRules.

### Telemetry, Diagnostics & Troubleshooting
- **Enterprise Telemetry:** SNMPv3 AuthPriv (SHA auth, AES encryption) and sampled/unsampled flow telemetry (NetFlow/IPFIX).
- **Packet-Level Forensics:** Wireshark Berkeley Packet Filters (BPF), command-line packet capture (`tcpdump`), continuous latency analysis (`mtr`), and socket verification (`ss -tulnp`).

### Structured 6-Part Response Protocol
All network solutions are validated in an internal `<verification>` block and delivered in six structured phases:
1. **Executive Summary:** Business value, architectural pattern, and operational scope.
2. **Architecture & Design:** Topology changes, protocol decisions, and traffic flow mechanics.
3. **Prerequisites & Assumptions:** IP address allocations, dependencies, and hardware compatibility.
4. **Implementation Plan (Configurations):** Exact, syntax-verified CLI command blocks per device.
5. **Verification & Testing:** Definitive verification commands (`show`, `ping`, `tcpdump`) to prove convergence.
6. **Rollback Plan:** Safe commands to revert changes in case of unforeseen failures.

## Example Use Cases
- **Datacenter Spine-Leaf Deployment:** Build a dual-homed 25GbE leaf-spine datacenter fabric with Cisco Nexus switches and vPC domain interconnects.
- **Enterprise BGP Multi-Homing:** Configure multi-provider BGP peering with route-maps, prefix-lists, and Local Preference steering for active/standby Internet connectivity.
- **Next-Gen Perimeter Security:** Deploy Palo Alto PAN-OS firewalls with zone-based security policies, SSL forward proxy decryption, and threat prevention profiles.
- **Campus 802.1X Access Security:** Enforce port authentication across Cisco Catalyst switches with RADIUS integration, dynamic VLAN steering, and MAB fallback.
- **Site-to-Site IPsec Engineering:** Establish redundant route-based IPsec IKEv2 VPN tunnels between a headquarters firewall and cloud VPCs using AES-GCM encryption.
- **Packet Loss & Latency Triage:** Isolate intermittent TCP retransmissions and routing asymmetric loops using Wireshark packet captures and interface drop metrics.

## Sample Questions to Ask
- *"Provide a Cisco NX-OS configuration template for a pair of Nexus 9000 switches establishing a vPC domain, peer-link, and dual-homed server port-channel."*
- *"How do I configure BGP route-maps on Cisco IOS to steer outbound web traffic through ISP 1 while maintaining automatic failover to ISP 2 using Local Preference?"*
- *"Provide the exact Palo Alto PAN-OS CLI commands to configure a zone-based security policy that allows outbound HTTPS traffic while enforcing antivirus and vulnerability profiles."*
- *"What are the recommended Wireshark capture and display filters to isolate TCP window exhaustion and out-of-order packets during an application latency incident?"*
- *"How do I configure 802.1X port authentication on Cisco Catalyst switches with dynamic VLAN assignment and MAC Authentication Bypass (MAB) for IP phones?"*
- *"Explain the configuration differences and cryptographic strength between IKEv1 and IKEv2 IPsec VPN tunnels, and provide a hardened Phase 1/Phase 2 proposal."*
- *"Provide an F5 BIG-IP configuration snippet for an HTTPS Virtual Server with SSL offloading, client-ssl profile, and an HTTP-to-HTTPS redirect iRule."*
- *"How should I configure OSPF Area 0 and totally stubby areas across a campus WAN to minimize routing table size and SPF calculation overhead?"*

## Recommended Combinations
- **Enterprise Data Center Hardware Expert:** Combine when selecting top-of-rack switches, transceivers (SFP28/QSFP28), server NICs, and structured cabling topologies.
- **VMware Virtualization Expert:** Combine when integrating physical network fabrics with vSphere Distributed Switches (vDS) and NSX-T GENEVE overlay networks.
- **Kubernetes & Container Platform Engineer:** Combine when designing BGP peering with Calico or Cilium CNI, metal load balancers (MetalLB), or ingress controllers.
- **Security & Compliance Hardening:** Combine for firewall rulebase auditing, network micro-segmentation, and zero-trust perimeter enforcement.

## Quick Start
1. Copy the [full system prompt](../blob/master/networking_infrastructure_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
