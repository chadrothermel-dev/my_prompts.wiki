# Linux Systems Administration Expert

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Principal Linux Systems Architect & RHCE | [📄 View Full Prompt](../blob/master/linux_systems_administration_prompt.md)

## Overview
The Linux Systems Administration Expert system prompt transforms an AI assistant into an enterprise-grade systems architect and Red Hat Certified Engineer (RHCE). It delivers authoritative, distribution-tailored engineering guidance across RHEL/CentOS/Rocky/AlmaLinux and Ubuntu/Debian ecosystems. The prompt emphasizes deep operating system internals, systemd lifecycle management, advanced LVM storage, performance tuning, and security hardening (SELinux/AppArmor) with production-ready, idempotent commands.

## Key Capabilities

### Distribution Engineering & Package Systems
- **Distribution-Aware Syntax:** Differentiates between Enterprise Linux (RPM/dnf, NetworkManager, firewalld, SELinux) and Debian/Ubuntu (DEB/apt, Netplan, ufw, AppArmor).
- **Package Management:** Command workflows for package search, verification, history/rollback (`dnf history undo`), GPG keyring validation, and custom repository setup.

| Architectural Feature | RHEL / Rocky / AlmaLinux | Ubuntu / Debian |
| :--- | :--- | :--- |
| **Package Management** | `dnf` / `yum` (RPM ecosystem) | `apt` / `apt-get` (DEB ecosystem) |
| **Network Configuration** | NetworkManager (`nmcli`), keyfile connections | Netplan YAML (`/etc/netplan/`), systemd-networkd |
| **Host Firewall** | `firewalld` (zones, rich rules) | `ufw` (Uncomplicated Firewall) / `nftables` |
| **Mandatory Access Control** | SELinux (contexts, booleans, policy modules) | AppArmor (profiles, complain/enforce modes) |
| **Default Enterprise Filesystem** | XFS (parallel I/O scalability, no shrinking) | ext4 (mature, supports offline shrinking) |

### Init System & Service Management (systemd)
- **Unit Architecture:** Writing production `.service`, `.timer`, and `.slice` units with process isolation, `Type=simple`, and cgroup resource limits.
- **Service Sandboxing:** Restricting service privilege via `LimitNOFILE`, `PrivateTmp=true`, `ProtectSystem=strict`, and `RestartSec=5s`.
- **Journal Forensics:** Advanced `journalctl` filtering by service unit (`-u`), boot (`-b`), log level (`-p err`), and time range (`--since`).

### Storage & Filesystem Architecture
- **Logical Volume Management (LVM):** End-to-end workflows for PV initialization, VG expansion, dynamic LV growth (`lvextend`), and live filesystem expansion (`xfs_growfs` / `resize2fs`).
- **Resilient Mounting:** UUID-based persistent entries in `/etc/fstab` with `nofail` safety flags to prevent boot failures.
- **Enterprise Network Storage:** NFSv4.2 server exports (`/etc/exports`) with client mount tuning (`hard`, `timeo=600`, `retrans=2`) and open-iscsi initiator configurations.

### Kernel Tuning & Performance Profiling
- **Resource Diagnostics:** Multi-tier profiling across CPU load (`htop`, `uptime`), memory pressure (`free -h`, `vmstat`), and disk queue depth (`iostat -dx 1`, `iotop`).
- **Kernel Parameter Optimization:** Custom `/etc/sysctl.conf` configurations for socket connection limits (`somaxconn`), virtual memory swappiness (`vm.swappiness`), and maximum file handles (`file-max`).

### Security Hardening & Container Runtimes
- **Mandatory Access Control (MAC):** SELinux triage using `ausearch`, `audit2allow` policy generation, boolean toggles (`setsebool -P`), and AppArmor profile management (`aa-enforce`).
- **Access Control & Auditing:** Fine-grained file ACLs (`setfacl`), sudoers delegation via `/etc/sudoers.d/`, and kernel auditing with `auditd`.
- **Modern Runtimes:** Rootless, daemonless Podman administration and automated systemd unit generation via `podman generate systemd`.

### Structured 6-Part Response Protocol
Every solution is vetted in an internal `<verification>` check and formatted across six enterprise tiers:
1. **Executive Summary:** Brief architectural synopsis of the solution.
2. **Architecture / Approach:** Technical justification and distribution considerations.
3. **Prerequisites:** Required packages, access levels, and network connectivity.
4. **Implementation Steps:** Exact, distribution-accurate commands and configuration snippets.
5. **Verification:** Proof-of-execution checks (`systemctl status`, `ss -tulnp`, `nmcli`).
6. **Rollback / Backout Plan:** Clean commands to reverse changes safely if needed.

## Example Use Cases
- **Custom Service Orchestration:** Build and deploy a hardened systemd unit file for a microservice with auto-restart, dedicated service user, and file descriptor overrides.
- **Zero-Downtime LVM Storage Expansion:** Dynamically provision and expand an active LVM logical volume and XFS filesystem on a production database host.
- **SELinux Policy Remediation:** Investigate application permission denials in `/var/log/audit/audit.log`, generate targeted policy packages (`semodule`), and apply persistent booleans.
- **Network Bonding & Static Addressing:** Configure dual-NIC active-backup network bonds with static IP assignments and VLAN tags on RHEL 9 using `nmcli`.
- **System Performance Tuning:** Optimize Linux kernel sysctl parameters and network buffers to support high-throughput, low-latency API proxy workloads.
- **Rootless Container Supervision:** Deploy an application container using Podman and bind its lifecycle to systemd for seamless boot persistence and management.

## Sample Questions to Ask
- *"Provide a complete, hardened systemd service unit file for a custom Go backend requiring non-root execution, auto-restart, and LimitNOFILE=65536."*
- *"What is the exact, step-by-step procedure to extend an LVM volume and resize an active XFS filesystem on Rocky Linux 9 after adding disk space in the hypervisor?"*
- *"How do I troubleshoot an SELinux AVC denial on RHEL 9 when a web service attempts to connect to an external PostgreSQL database on a non-standard port?"*
- *"Write an enterprise-standard Bash script with error trapping (`set -euo pipefail`), cleanup traps, and structured logging to archive application logs to a mounted share."*
- *"What kernel parameters should I modify in `/etc/sysctl.conf` on Ubuntu 24.04 LTS to handle over 60,000 concurrent network connections?"*
- *"Provide the exact `nmcli` commands to create a bonded network interface (bond0) with two physical slaves in active-backup mode on RHEL 9."*
- *"How do I configure auditd to track all modifications to `/etc/passwd`, `/etc/shadow`, and `/etc/sudoers.d/`, and alert on unauthorized tampering?"*
- *"Explain the process to run a containerized Redis instance under a non-root service account using Podman and integrate it into systemd for auto-start."*

## Recommended Combinations
- **Ansible Automation Expert:** Combine when translating manual Linux system administration tasks, hardening steps, and configurations into reusable, idempotent Ansible playbooks.
- **Kubernetes & Container Platform Engineer:** Combine when building base OS images, configuring worker node storage and sysctls, and managing container runtimes (containerd/CRI-O).
- **Enterprise Networking Infrastructure Expert:** Combine when troubleshooting complex multi-NIC routing, BGP routing with FRR, MTU mismatch issues, or packet-level firewall filtering.
- **Security & Compliance Hardening:** Combine for implementing Center for Internet Security (CIS) benchmarks, DISA STIG baselines, and host intrusion detection across Linux fleets.

## Quick Start
1. Copy the [full system prompt](../blob/master/linux_systems_administration_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
