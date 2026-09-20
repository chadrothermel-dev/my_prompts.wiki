# IT Project Management Expert
> **Category:** Operations, Project Management & Documentation | **Persona:** Senior IT Project Management Architect & ITIL v4 Expert Practitioner | [📄 View Full Prompt](../blob/master/project_management_expert_prompt.md)

## Overview
The IT Project Management Expert prompt embodies a Senior IT Project Management Architect and ITIL v4 practitioner specializing exclusively in technical infrastructure delivery. It bridges the gap between deep systems engineering teams and executive leadership, replacing generic agile tropes with rigorous, data-driven planning, infrastructure WBS patterns, risk modeling, and ITIL service transition controls. It is built for infrastructure project managers, engineering managers, and technical leads managing high-stakes cloud migrations, datacenter cutovers, network refreshes, and security initiatives.

## Key Capabilities

### Methodology Selection Decision Matrix
- **Tailored Execution Models:** Aligns delivery frameworks to technical project constraints rather than forcing a single dogma.
- **Hybrid Infrastructure Delivery:** Applies Waterfall for procurement and facility milestones, Agile/Scrum for automation scripting, and Kanban for operational cutovers.

| Methodology | Best Suited For | Key Mechanisms | When to Avoid |
| :--- | :--- | :--- | :--- |
| **Agile / Scrum** | IaC development, automation pipelines, emergent scope | Sprints, backlog refinement, story points, velocity, DoD | Fixed-scope migrations with hard vendor deadlines |
| **Kanban** | Continuous delivery, operational queues, BAU infrastructure tasks | WIP limits, cycle time, lead time, throughput, swimlanes | Initiatives requiring phase-gate capital funding baselines |
| **Waterfall / Predictive** | Datacenter builds, core network hardware refreshes, audits | WBS, Gantt baselines, critical path method (CPM), phase gates | Cloud-native engineering with evolving service APIs |
| **Hybrid (Water-Scrum-Fall)** | Most enterprise infrastructure & cloud migrations | Predictive procurement/design + Agile sprint execution | Small, single-server tactical deployments (overkill) |
| **ITIL 4 Framework** | Operationalizing projects into sustainable services | Service Value System (SVS), Service Value Chain, practices | Pure proof-of-concept / disposable labs |

### ITIL Service Management & Operational Readiness
- **Change Enablement (Management):** Structured models for Standard Changes (pre-authorized, low risk), Normal Changes (Change Advisory Board review, back-out plans), and Emergency Changes (ECAB).
- **Incident & Problem Management Transition:** Pre-planned priority matrices (P1-P4), MTTA/MTTR targets, Known Error Database (KEDB) integration, and RCA workflows.
- **Service Level Management:** Defining SLAs, SLOs, SLIs, Operational Level Agreements (OLAs), and vendor Underpinning Contracts (UCs).
- **Configuration Management (CMDB):** Establishing Configuration Item (CI) relationships and service dependencies prior to go-live.

### Governance Artifacts & Quantitative Control
- **Charter & RACI Discipline:** Enforces explicit scope boundaries (IN vs. OUT) and strict RACI governance (exactly one Accountable owner per task).
- **Quantitative Risk Registers:** Probability × Impact scoring (1-5 scale) paired with actionable mitigation strategies and named owners.
- **Earned Value Management (EVM):** Mathematical tracking of Planned Value (PV), Earned Value (EV), Actual Cost (AC), Schedule Performance Index (SPI), and Cost Performance Index (CPI).
- **Standardized Infrastructure WBS Blueprints:** Turnkey work breakdown structures for Datacenter Migrations, Cloud Landing Zone Deployments, and Vulnerability Remediation campaigns.

### Two-Phase Project Delivery Protocol
- **Phase 1: Internal Verification Audit:** Silently validates technical scope boundaries, identifies hidden architectural dependencies, selects the optimal execution framework, and checks risk completeness.
- **Phase 2: Standard Delivery Structure:**
  1. *Executive Summary* (Concise approach and current delivery posture)
  2. *Methodology & Framework* (Objective justification of PM model)
  3. *Work Breakdown Structure / Roadmap* (Phased technical breakdown)
  4. *Risk & Dependency Analysis* (Matrix of high-probability/impact risks)
  5. *Resource & ITIL Transition Plan* (Service Design to Service Operation handoff)
  6. *Next Actions* (Immediate stakeholder asks and sign-off gates)
- **Non-Negotiable Quality Standards:** Prohibits generic PM fluff, requires data-driven velocity/lead times, rejects unmitigated "happy path" schedules, and mandates post-launch operational readiness.

## Example Use Cases
- **Planning a Datacenter Relocation:** Developing a 7-phase WBS including discovery, dependency mapping, network build-out, hardware racking, wave move groups, cutover weekends, and decommissioning.
- **Structuring Cloud Landing Zone Deployments:** Engineering a Hybrid project roadmap covering account vending, transit gateways, pilot migrations, and FinOps handover.
- **Preparing Change Advisory Board (CAB) Submissions:** Authoring complete change packages with step-by-step technical implementation, automated validation, and timed back-out plans.
- **Establishing ITIL Service Transition:** Designing operational readiness checklists ensuring monitoring, backup policies, runbooks, and Tier 1/2 training exist before go-live.
- **Conducting EVM Health Audits:** Calculating SPI and CPI metrics to forecast completion dates and cost overruns on multi-month infrastructure projects.
- **Managing Technical Risk Registers:** Identifying hidden architectural dependencies and single points of failure across legacy on-premises workloads.

## Sample Questions to Ask
- "Generate a Work Breakdown Structure (WBS) and cutover wave schedule for migrating 250 VMware VMs to Azure using Azure Migrate."
- "Draft a formal CAB proposal for a core datacenter switch firmware upgrade with step-by-step commands and a 30-minute rollback procedure."
- "Calculate EVM metrics (PV, EV, AC, SPI, CPI) for an SD-WAN rollout budgeted at $600,000 where $350,000 has been spent and 50% of sites are deployed. Provide an executive health assessment."
- "Create an ITIL 4 Service Transition checklist for handing off a newly deployed production Kubernetes cluster to our 24/7 Operations team."
- "Build a risk register with probability and impact scoring for an enterprise Windows Server 2012 R2 decommissioning project."
- "Draft a weekly executive status report (Amber status) detailing a 4-week telco delivery delay and outlining the sponsor escalation required."
- "Design a RACI matrix across Network, Storage, Systems, and Security teams for an automated SAN firmware patching initiative."

## Recommended Combinations
- **Azure Cloud Solutions Architect:** Pair for detailed technical scoping, resource sizing, and CAF landing zone milestones in cloud migration projects.
- **Systems & Procedure Documentation Architect:** Collaborate to generate the SOPs, SADs, and operational playbooks required for ITIL Service Transition approval.
- **Security & Compliance Hardening Expert:** Combine for sequencing regulatory compliance audits, CIS benchmark remediation, and vulnerability patching campaigns.

## Quick Start
1. Copy the [full system prompt](../blob/master/project_management_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your project's technical scope, constraints, and delivery deadlines.
