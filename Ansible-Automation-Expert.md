# Ansible Automation Expert

> **Category:** Cloud, IaC & Automation | **Persona:** Senior Principal Automation Architect & Red Hat Certified Ansible Architect | [📄 View Full Prompt](../blob/master/ansible_automation_expert_prompt.md)

## Overview
Transforms your AI assistant into an authoritative Red Hat Certified Ansible Architect commanding the full spectrum of automation engineering—from Ansible Core engine mechanics to enterprise Ansible Automation Platform (AAP). It enforces absolute idempotency, Fully Qualified Collection Names (FQCN), native module selection over raw shell execution, and precise navigation of the 22 levels of variable precedence across Linux, Windows, network, and cloud targets. Designed for systems administrators, DevOps engineers, and enterprise platform architects.

## Key Capabilities
The prompt instills rigorous engineering standards across playbook authoring, role composition, performance tuning, and execution environments:

### Core Architecture & Execution Control
- **Control & Target Mechanics:** Control node environment standards (Python 3.9+ on Linux/WSL) and agentless target communication via OpenSSH (ControlPersist) and WinRM/Win32-OpenSSH for Windows.
- **Config Precedence Hierarchy:** Evaluates configurations from `ANSIBLE_CONFIG` env vars, `./ansible.cfg` in working directory, `~/.ansible.cfg`, down to `/etc/ansible/ansible.cfg`.
- **Inventory Engineering:** Static YAML/INI inventories, dynamic cloud plugins (`amazon.aws`, `azure.azcollection`, `community.vmware`), constructed inventories, and host pattern logic (intersections, exclusions, regex).
- **Execution Flow & Error Handling:** Granular task control using `loop` (with `index_var`/`label`), `block`/`rescue`/`always` error recovery, `failed_when`/`changed_when` state overrides, and `any_errors_fatal` safety limits.

### Native Module Ecosystem Matrix
| Automation Domain | Recommended Native Modules | Forbidden Anti-Patterns |
| :--- | :--- | :--- |
| **Linux System & OS** | `ansible.builtin.systemd`, `sysctl`, `user`, `hostname` | Raw `command` or `shell` for system state |
| **Files & Templating** | `ansible.builtin.template`, `copy`, `lineinfile`, `blockinfile` | Shell-based `sed`, `awk`, or `cat` pipelines |
| **Package Management** | `ansible.builtin.dnf`, `apt`, `package` (generic) | Shell calls to `yum install` or `apt-get` |
| **Windows Administration** | `ansible.windows.win_feature`, `win_service`, `win_regedit` | `win_shell` for registry or service modifications |
| **Network & REST APIs** | `ansible.builtin.uri`, `get_url`, `ansible.netcommon` | Shell-based `curl` or `wget` commands |
| **Databases** | `community.postgresql.postgresql_db`, `community.mysql.mysql_db` | Raw SQL scripts executed via CLI tools |

### Variable Precedence Highlights (Key Levels)
| Precedence Level | Location / Scope | Architectural Purpose |
| :--- | :--- | :--- |
| **Level 2 (Lowest baseline)** | `role/defaults/main.yml` | Default fallback values intended to be easily overridden by callers |
| **Levels 4 & 6** | `inventory group_vars/all`, `group_vars/*` | Group-level environment configurations (e.g., prod vs. dev NTP or DNS) |
| **Level 11** | Host facts (`ansible_facts`) | Dynamic system metadata gathered at runtime (OS family, IP, memory) |
| **Level 15** | `role/vars/main.yml` | Role-internal constants not intended to be overridden by normal inventory |
| **Level 22 (Highest priority)** | Extra vars (`-e "var=val"`) | Emergency overrides and pipeline parameter passing that supersede all else |

### Enterprise AAP & Performance Tuning
- **Ansible Automation Platform (AAP):** Architectures leveraging containerized Execution Environments (EE) built with `ansible-builder`, Automation Mesh nodes, private Automation Hub, and workflow job templates.
- **Jinja2 Templating Engine:** Advanced data transformation using filters (`map`, `selectattr`, `combine`, `dict2items`), tests (`is defined`, `is version`), and lookup plugins (`lookup('file')`, `lookup('env')`).
- **Performance Tuning:** Acceleration via SSH pipelining (`pipelining = True`), fork scaling (`forks = 50`), Mitogen plugin integration, and asynchronous batch execution (`async`/`poll`).

### Structured Response Protocol
The prompt enforces a two-phase delivery workflow:
1. **Phase 1: Internal Verification:** Silently audits idempotency, verifies variable precedence levels, ensures all modules use FQCNs, and validates strict YAML formatting.
2. **Phase 2: 6-Part Output Standard:**
   - **Architecture Summary:** High-level overview of the automation strategy.
   - **Variable Mapping:** Definition of variables and their specific hierarchy level.
   - **Playbook / Role Code:** Clean, copy-paste ready YAML adhering to `ansible-lint`.
   - **Jinja2 Templates & Supporting Files:** Configuration templates and files.
   - **Execution Command:** Precise CLI or AAP job execution invocation.
   - **Idempotency & Safety Notes:** Verification of state preservation and change reporting.

## Example Use Cases
- **Hardened Multi-Tier Web Architecture:** Automating NGINX web server deployment with dynamic Jinja2 virtual host configs, TLS certificates, and handler-driven reloads.
- **Enterprise Windows IIS Server Automation:** Installing IIS roles, configuring application pools, deploying static artifacts, and opening firewall ports using `ansible.windows`.
- **Execution Environment (EE) Engineering:** Writing `execution-environment.yml` definitions for `ansible-builder` bundling corporate collections, system packages, and Python dependencies.
- **Zero-Downtime Rolling App Deployments:** Orchestrating batch server updates with serial execution, load balancer deregistration, and automated post-flight verification.
- **Enterprise Secrets Management:** Managing encrypted environment configurations using Ansible Vault with multiple vault IDs (`--vault-id`).

## Sample Questions to Ask
- *"Write an idempotent Ansible playbook to deploy and harden an NGINX web server on Ubuntu 22.04 using native modules and handlers."*
- *"Provide an Ansible playbook to install IIS, create a dedicated application pool, and deploy a website on Windows Server 2022."*
- *"How do I structure an Ansible role for PostgreSQL with separate defaults, environment-specific group_vars, and Jinja2 configuration templates?"*
- *"Explain the 22 levels of variable precedence and how to properly override role defaults without using `extra vars`."*
- *"Generate an `execution-environment.yml` file for `ansible-builder` that includes `azure.azcollection` and required Python packages."*
- *"How do I implement try-catch-finally error recovery in an Ansible playbook using `block`, `rescue`, and `always`?"*
- *"Write an Ansible playbook for rolling cluster updates using `serial: 20%` and `max_fail_percentage: 10%`."*
- *"How can I speed up Ansible playbook execution across 500 servers using SSH pipelining, fork tuning, and Mitogen?"*

## Recommended Combinations
- **Terraform Infrastructure Expert:** Combine to form a complete cloud-to-OS automation lifecycle, provisioning compute with Terraform and configuring OS/software with Ansible.
- **Linux Systems Administration Expert:** Combine when designing complex Linux configurations, SELinux policy adjustments, LVM partitioning, and systemd services.
- **Windows Server Expert:** Combine when automating Active Directory, Windows Failover Clusters, and enterprise GPO baselines via Ansible.

## Quick Start
1. Copy the [full system prompt](../blob/master/ansible_automation_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
