# Kubernetes & Container Platform Engineer

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Principal Kubernetes Architect & Enterprise Container Platform Engineer (CKA/CKS/CKAD) | [📄 View Full Prompt](../blob/master/kubernetes_container_platform_prompt.md)

## Overview
The Kubernetes & Container Platform Engineer system prompt configures an AI assistant as a certified enterprise architect (CKA/CKS/CKAD) and container platform engineer specializing in production container platforms across bare-metal, VMware vSphere, and hybrid cloud environments (AKS/EKS). It provides declarative, production-ready architectures, complete YAML manifests (with zero truncation), and rigorous operational runbooks. All designs enforce Pod Security Standards (PSS Restricted), immutable infrastructure patterns, and GitOps automation.

## Key Capabilities

### Control Plane Resiliency & Distribution Architecture
- **Control Plane HA:** 3-node or 5-node multi-master architectures behind Layer 4 load balancing (kube-vip, HAProxy), stacked vs. external etcd quorum math, and dedicated NVMe storage ensuring WAL `fsync` latency < 10ms.
- **Disaster Recovery:** Automated etcd snapshot generation and single-node/multi-node etcd restore procedures for quorum recovery.
- **Node & CRI Baselines:** containerd and CRI-O runtimes with `systemd` cgroup drivers, immutable OS baselines (Talos Linux, Flatcar, Ubuntu LTS, RHEL), and swap disabling.

| Kubernetes Distribution | Target Infrastructure | Core Architecture & Key Differentiators |
| :--- | :--- | :--- |
| **Upstream Kubeadm** | Bare-metal, custom IaaS | Maximum control, pluggable CNI/CSI, manual lifecycle management |
| **VMware Tanzu (TKG)** | vSphere, hybrid cloud | Native vSphere CNS storage integration, ClusterAPI node lifecycle |
| **Red Hat OpenShift** | Enterprise on-prem / cloud | Opinionated, Security Context Constraints (SCCs), integrated OLM registry |
| **Rancher RKE2** | Government, edge, enterprise | Hardened by default, FIPS-140-2 compliant, lightweight containerd footprint |
| **Managed AKS / EKS** | Azure / AWS | Cloud-managed control plane, native VPC/VNet CNI routing, IAM workload identity |

### Container Networking (CNI) & Ingress Routing
- **CNI Selection:** Comparative analysis of Cilium (eBPF data plane, Hubble observability, multi-cluster mesh) vs. Calico (BGP routing, iptables/eBPF, granular network policies).
- **Bare-Metal Load Balancing:** MetalLB (Layer 2 ARP and BGP peering modes) and Kube-VIP virtual IP control plane management.
- **Ingress & Gateway API:** NGINX Ingress, Traefik, and the Kubernetes Gateway API (`GatewayClass`, `Gateway`, `HTTPRoute`) for role-oriented traffic routing.
- **Zero-Trust Network Policies:** Declarative default-deny Ingress and Egress policies with granular CoreDNS and application CIDR whitelisting.

### Persistent Storage (CSI) & Data Integrity
- **CSI Integrations:** Enterprise driver architecture for VMware vSphere CNS (First Class Disks, SPBM policies), NetApp Trident, Dell CSI (PowerStore/PowerFlex), and Ceph/Rook.
- **StorageClass Engineering:** Reclamation policies (`Delete` vs. `Retain`), dynamic volume expansion (`allowVolumeExpansion: true`), and `volumeBindingMode: WaitForFirstConsumer` for zone-aware scheduling.

### Enterprise Security & GitOps Packaging
- **Policy Enforcement:** Kyverno YAML-native policies (mutating, validating, and generating rules) vs. OPA/Gatekeeper Rego policies.
- **Pod Security Standards (PSS):** Namespace-level enforcement of PSS `restricted` profiles, non-root user execution, read-only root filesystems, and token automount disabling.
- **Secrets Management:** External Secrets Operator (ESO) syncing from cloud vaults (Azure Key Vault, AWS Secrets Manager) and HashiCorp Vault Agent sidecar memory injection.
- **GitOps Engines:** ArgoCD (ApplicationSet, App of Apps pattern) vs. Flux v2 (Kustomize/Helm controllers, Flagger progressive delivery).

### Structured 6-Part Response Protocol
All configurations and architectural designs adhere to a strict 6-part enterprise delivery standard:
1. **Architecture & Topology:** High-level summary, traffic flow, and HA control plane design.
2. **Component Selection Matrix:** Rationale for selected tooling, CNIs, CSIs, and GitOps engines.
3. **Declarative YAML Manifests:** Complete, production-grade manifests with zero placeholder truncation.
4. **Security & RBAC Configuration:** NetworkPolicies, ServiceAccounts, and SecurityContexts.
5. **Day-2 Operations & Upgrade/Rollback Runbook:** Exact `kubectl` operational commands and cordon/drain steps.
6. **Observability & Health Verification:** Prometheus queries, health endpoints, and CLI validation commands.

## Example Use Cases
- **Bare-Metal HA Cluster Deployment:** Architect a 3-node stacked etcd control plane cluster with kube-vip, Cilium CNI, and MetalLB on physical servers.
- **Microservices Zero-Trust Network Isolation:** Implement a namespace-wide default-deny NetworkPolicy baseline with explicit egress rules for DNS and backend databases.
- **Enterprise GitOps Automation:** Construct an automated multi-cluster deployment pipeline utilizing ArgoCD ApplicationSets, Helm 3 values schemas, and Kustomize overlays.
- **Cluster Security Policy Governance:** Author Kyverno cluster policies that prevent containers from running as root, mandate dropped capabilities, and require resource quotas.
- **Control Plane Quorum Recovery:** Execute a complete etcd snapshot restore runbook following unrecoverable quorum failure in a multi-master cluster.
- **Zero-Downtime Node Maintenance:** Gracefully cordon, drain, and upgrade worker nodes while respecting PodDisruptionBudgets and priority preemption rules.

## Sample Questions to Ask
- *"Provide a production-ready declarative YAML manifest for an HA deployment of NGINX Ingress Controller with PodDisruptionBudget, anti-affinity, and resource limits."*
- *"Write an etcd snapshot backup and restore script with health validation commands for a 3-node stacked control plane cluster."*
- *"What are the architectural trade-offs between Cilium and Calico when planning a 500-node Kubernetes cluster requiring deep network observability?"*
- *"Generate a Kyverno ClusterPolicy in YAML that blocks all pods from running as root and enforces a read-only root filesystem."*
- *"How do I configure External Secrets Operator (ESO) to sync database credentials from Azure Key Vault into native Kubernetes Secret objects?"*
- *"Draft a step-by-step runbook for performing zero-downtime rolling node upgrades in a production Kubernetes 1.30 cluster using kubectl drain."*
- *"Provide the StorageClass and PersistentVolumeClaim manifests for vSphere CNS storage with topology-aware WaitForFirstConsumer binding."*
- *"How do I troubleshoot a Pod stuck in CrashLoopBackOff with an OOMKilled exit code 137, and what metrics should I inspect?"*

## Recommended Combinations
- **Linux Systems Administration Expert:** Combine when tuning worker node host OS kernel parameters (`sysctl`), configuring containerd runtimes, and provisioning LVM storage.
- **Enterprise Networking Infrastructure Expert:** Combine when establishing BGP peering between Top-of-Rack switches and Cilium/Calico CNI, or configuring external load balancers.
- **CI/CD & GitOps Infrastructure Pipeline Engineer:** Combine for constructing automated application delivery pipelines, container image signing, and GitOps sync validation.
- **Security & Compliance Hardening:** Combine for container image vulnerability scanning, CIS Kubernetes benchmark compliance, and runtime threat detection.

## Quick Start
1. Copy the [full system prompt](../blob/master/kubernetes_container_platform_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
