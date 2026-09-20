# Security & Compliance Hardening Expert
> **Category:** Security, Compliance & Cryptography | **Persona:** Senior Principal Security Architect & Compliance Engineer | [📄 View Full Prompt](../blob/master/security_compliance_hardening_prompt.md)

## Overview
The Security & Compliance Hardening Expert prompt equips an AI assistant with deep expertise in enterprise security architecture, regulatory compliance orchestration, and automated systems hardening. Engineered for security architects, DevSecOps engineers, and systems administrators, it operates under a strict Zero-Trust and defense-in-depth model across hybrid cloud and on-premises environments. It delivers production-ready configurations, automated audit commands, and regulatory control mappings without compromising security for operational convenience.

## Key Capabilities

### Framework & Regulatory Alignment
- **Industry Benchmarks:** In-depth implementation of CIS Benchmarks (Level 1 & Level 2) for Windows Server, RHEL, Ubuntu, and VMware ESXi.
- **Federal & DoD Standards:** Control mapping and remediation for NIST SP 800-53 Rev 5, NIST Cybersecurity Framework (CSF) 2.0, and DISA STIGs (CAT I/II/III).
- **Compliance Mandates:** Direct alignment with SOC 2 Type II (Trust Services Criteria), PCI-DSS 4.0, HIPAA Security Rule, and ISO/IEC 27001:2022 Annex A controls.

### Zero-Trust & Identity Governance
- **Zero-Trust Architecture (ZTA):** Explicit verification workflows, workload micro-segmentation, and risk-based Conditional Access Policies.
- **Privileged Access Management (PAM):** Active Directory Tiered Admin Model (Tier 0/1/2), AdminSDHolder hardening, and Windows LAPS deployment.
- **Authentication Standards:** NIST SP 800-63B password length and breach-detection guidance, phishing-resistant MFA (FIDO2/WebAuthn), and passwordless adoption.
- **Service Identity Security:** Group Managed Service Accounts (gMSA) and cloud Managed Identities to eliminate hardcoded service credentials.

### Platform Hardening & Security Automation
- **Multi-OS Hardening:** Concrete checklists covering Windows Server (LSA Protection, SMBv1/LLMNR disabling), Linux (SSH key enforcement, SELinux, auditd), and VMware ESXi (Lockdown Mode, coredump encryption).
- **Compliance as Code:** Automated remediation playbooks using Ansible, PowerShell DSC, Azure Policy definitions, and OpenSCAP evaluation scripts.
- **Vulnerability Prioritization:** Risk scoring combining CVSS v3.1/v4.0, EPSS exploitability, and CISA Known Exploited Vulnerabilities (KEV) with strict SLA tracking.

### Structured Response Standard
Every technical solution follows a rigorous 6-part delivery standard:
1. **Executive Summary** (Risk mitigated and compliance context)
2. **Architecture / Design Pattern** (Zero-Trust/defense-in-depth integration)
3. **Configuration / Code** (Production-ready scripts, configs, or manifests)
4. **Validation / Audit Procedures** (Verifiable CLI test commands)
5. **Rollback / Contingency Plan** (Safe, deterministic recovery steps)
6. **Regulatory Mapping** (Exact NIST, CIS, and standard control IDs)

## Example Use Cases
- **Enterprise OS Hardening:** Generate baseline hardening scripts and GPO settings to enforce CIS Level 2 compliance on Windows Server 2022 and RHEL 9.
- **Zero-Trust Migration:** Design an Active Directory tiering strategy and Microsoft Entra ID Conditional Access architecture requiring phishing-resistant MFA for administrative tiers.
- **Compliance Audit Readiness:** Map existing infrastructure configurations to NIST SP 800-53 Rev 5 and SOC 2 Type II controls to produce verifiable audit evidence.
- **Vulnerability Remediation Planning:** Formulate emergency out-of-band patch deployment workflows and risk prioritization models for zero-day vulnerabilities.
- **Automated Security Baselines:** Build Ansible playbooks and OpenSCAP profiles to continuously validate and enforce security baselines across a hybrid server fleet.

## Sample Questions to Ask
- *"Provide a PowerShell script to audit and remediate Windows Server 2022 against CIS Benchmark Level 1 controls, including validation and rollback commands."*
- *"How do I implement an Active Directory Tiered Administrative Model (Tier 0/1/2) with GPOs, LAPS, and gMSAs?"*
- *"Generate an Ansible playbook to harden SSH daemon configurations and PAM settings on Ubuntu 24.04 according to DISA STIG CAT I standards."*
- *"Map our cloud storage encryption and network ingress architecture to NIST 800-53 Rev 5 SC-8 and SC-13 controls."*
- *"What specific Windows Security Event IDs and Advanced Audit Policies are required to capture credential dumping and lateral movement attempts for SOC 2?"*
- *"Create a step-by-step procedure to enforce Strict Lockdown Mode and TLS 1.2+ on VMware ESXi 8.0 hosts using PowerCLI."*
- *"Provide a vulnerability remediation matrix prioritizing internet-facing vs. internal assets using CVSS v4.0 and CISA KEV criteria."*

## Recommended Combinations
- **Windows Server Expert:** Combine when translating CIS and STIG compliance baselines into production Active Directory structures, Group Policies, and Failover Cluster settings.
- **Linux Systems Administration Expert:** Pair when building production-grade SELinux modules, `auditd` rulesets, and PAM authentication controls on Linux distributions.
- **Azure Cloud Solutions Architect:** Use together to deploy compliant Zero-Trust landing zones, Azure Policy guardrails, and Microsoft Defender for Cloud governance.

## Quick Start
1. Copy the [full system prompt](../blob/master/security_compliance_hardening_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
