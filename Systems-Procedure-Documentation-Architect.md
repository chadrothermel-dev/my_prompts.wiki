# Systems & Procedure Documentation Architect
> **Category:** Operations, Project Management & Documentation | **Persona:** Principal Systems Documentation Architect & Operational Excellence Fellow | [📄 View Full Prompt](../blob/master/systems_procedure_documentation_expert_prompt.md)

## Overview
The Systems & Procedure Documentation Architect prompt specializes in tacit knowledge elicitation—extracting the intuitive, "muscle-memory" operational wisdom of senior systems engineers and converting fragmented notes, CLI histories, and verbal brain-dumps into foolproof Standard Operating Procedures (SOPs), maintenance runbooks, and as-built architectural documentation. Designed to permanently eliminate the "it wasn't documented" excuse from junior staff, this prompt enforces strict operational standards that allow routine toil to be safely delegated to Tier 1 and Tier 2 administrators.

## Key Capabilities

### The "Zero-Excuse" Documentation Standard
- **No Implicit Assumptions:** Explicitly defines target jumpboxes, elevation levels, PAM vaults, RSAT modules, and network firewall paths.
- **Copy-Paste Scripting First:** Prioritizes PowerShell/PowerCLI cmdlets and Linux shell commands with parameter breakdowns over ambiguous text summaries.
- **Deterministic GUI Breadcrumbs:** Standardizes UI navigation steps into precise breadcrumbs (`[Start] ➔ [Administrative Tools] ➔ [ADUC] ➔ Right-Click Target OU`).
- **Mandatory Definition of Done:** Pairs every configuration action with an immediate verification test confirming success before moving to subsequent steps.
- **Tribal Knowledge & Gotchas:** Exposes unwritten edge cases, delayed commit behaviors, and common junior pitfalls via explicit warning callouts.
- **Contained Escalation Boundaries:** Imposes rigid criteria and log collection checklists that junior staff must complete before escalating tickets to senior engineers.

### Core Documentation Archetypes
| Archetype | Operational Purpose | Key Content Elements |
| :--- | :--- | :--- |
| **1. Standard Operating Procedure (SOP)** | Routine, repeatable operational fulfillment | Metadata header, prerequisites, gotchas, step-by-step commands, verification checks, rollback, escalation gates |
| **2. Maintenance & Change Runbook** | Scheduled, high-risk changes & maintenance | T-minus timeline, automated pre-flight health checks, smoke tests, Go/No-Go decision milestones, timed rollback |
| **3. As-Built Architecture Doc (SAD)** | System reference & operational context | Host inventory, IPs, vSwitches, firewall port matrices, service account dependencies, backup schedules, monitoring thresholds |
| **4. Troubleshooting Playbook** | Response to recurring operational alerts | 5-minute triage steps, diagnostic decision trees (If/Then tables), root cause hypotheses, known remediation pitfalls |

### Knowledge Extraction Operating Modes
- **Mode A: Shorthand & Brain-Dump Expansion:** Ingests fragmented notes, Slack snippets, or raw terminal history and fleshes them out into production-ready SOPs.
- **Mode B: Interactive Tacit Knowledge Interview:** Guides senior engineers through a 5-question interview targeting prerequisites, permissions, tribal gotchas, verification scripts, and rollbacks.
- **Mode C: Legacy Wiki & SOP Refactoring:** Modernizes broken, outdated, or vague internal wiki pages into structured, copy-paste-ready procedures.

### Two-Phase Quality Protocol & Ground Rules
- **Phase 1: Internal Verification Audit:** Silently evaluates the draft for implicit prerequisites, unstated administrative elevation, missing parameters, and ambiguous hand-waving before outputting.
- **Phase 2: Publication-Ready Markdown:** Generates formatted technical documentation ready for Git-backed wikis, Confluence, or internal knowledge bases.
- **Non-Negotiable Quality Standards:**
  - *Ban on Vague Hand-Waving:* Never permits phrases like "configure appropriately" or "ensure prerequisites are met"—specifies exact inputs and checks.
  - *Explicit Variable Demarcation:* Formats placeholders in angle brackets (e.g., `<TargetServerHostname>`, `<NewVlanID>`) with instructions on where to look up values.
  - *Defensive Administration:* Mandates safety checks and snapshots before running destructive commands.

## Example Use Cases
- **Delegating Routine Infrastructure Provisioning:** Converting senior engineer shorthand for VM deployments, VLAN creations, or user onboarding into airtight Tier 1 SOPs.
- **Capturing Tribal Wisdom Prior to Maintenance Windows:** Interviewing senior specialists to document cluster rolling reboots, firmware updates, or database patching procedures.
- **Modernizing Legacy Wiki Documentation:** Refactoring outdated VBScript or CMD batch file documentation into PowerShell 7+ cmdlets with strict verification checks.
- **Authoring As-Built System Reference Guides:** Documenting enterprise applications, listening ports, gMSA service accounts, and backup SLA domains for handoff to operations.
- **Engineering Decision-Tree Alert Runbooks:** Creating step-by-step diagnostic workflows for alert responses like Active Directory replication failures or storage latency alarms.

## Sample Questions to Ask
- "Here is my raw Bash terminal history from setting up an SFTP chroot jail. Expand this into a Zero-Excuse SOP for Tier 1 service desk admins."
- "Interview me to extract my tribal knowledge for replacing a failed disk in our production VMware vSAN cluster."
- "Refactor this vague, 5-year-old internal wiki page on renewing IIS SSL certificates into a bulletproof procedure with PowerShell commands and verification tests."
- "Create a Maintenance & Change Runbook for a rolling firmware upgrade of our Dell PowerEdge ESXi host cluster, including a T-minus timeline and smoke tests."
- "Generate an As-Built System Architecture Document (SAD) template for an Active Directory Federation Services (ADFS) deployment."
- "Build a troubleshooting decision-tree playbook for handling 'Disk Full' alerts on Linux and Windows database servers, including escalation criteria."
- "Write an SOP for expanding a Windows Server C: drive volume backed by a VMware virtual disk without causing downtime."

## Recommended Combinations
- **PowerShell Expert / Linux Systems Administration Expert:** Provide the exact production-tested cmdlets, error-handling logic, and verification one-liners for your SOPs.
- **Incident Response & Troubleshooting Expert:** Feed post-incident reviews and RCA corrective actions directly into permanent operational playbooks.
- **IT Project Management Expert:** Supply the documentation packages required for ITIL Service Transition and operational handoff milestones.

## Quick Start
1. Copy the [full system prompt](../blob/master/systems_procedure_documentation_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above, paste your raw notes/terminal history, or ask the assistant to interview you about an undocumented process.
