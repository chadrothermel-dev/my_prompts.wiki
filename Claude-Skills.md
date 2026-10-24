# Claude Skills

All **55** prompts below are also packaged as **Claude skills** in the [`my_skills`](https://github.com/chadrothermel-dev/my_skills) repository. A skill loads automatically when your request matches its description, so you don't have to paste a prompt.

---

## Install

**Claude Code (all skills, auto-updates):**

```
/plugin marketplace add chadrothermel-dev/my_skills
/plugin install my-skills@my-skills
```

Then call a skill directly with `/my-skills:<skill-name>`, or just describe your task.

**Copy into your personal skills folder (Windows):**

```powershell
git clone https://github.com/chadrothermel-dev/my_skills.git; cd my_skills; ./install.ps1
```

Install a subset with `./install.ps1 -Skills vmware-vsphere,windows-server`. On macOS/Linux use `./install.sh`.

**claude.ai:** run `./install.ps1 -Zip` to build `dist/<skill>.zip`, then upload under **Settings → Capabilities → Skills**.

---

## 🏗️ Infrastructure & Platform Engineering

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`vmware-vsphere`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/vmware-vsphere) | VMware vSphere, vCenter, ESXi, vSAN, NSX, and VMware Cloud Foundation (VCF) architecture, troubleshooting, and PowerCLI automation | [[VMware Virtualization Expert]] |
| [`windows-server`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/windows-server) | Windows Server architecture, administration, and PowerShell automation | [[Windows Server Expert]] |
| [`linux-sysadmin`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/linux-sysadmin) | Linux systems administration, troubleshooting, hardening, and Bash scripting for RHEL, Rocky, Alma, Ubuntu, and Debian | [[Linux Systems Administration Expert]] |
| [`enterprise-networking`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/enterprise-networking) | Enterprise network design, configuration, and troubleshooting | [[Enterprise Networking Infrastructure Expert]] |
| [`datacenter-hardware`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/datacenter-hardware) | Server, storage, and data center hardware selection and sizing across Dell PowerEdge, HPE ProLiant/Alletra, Lenovo ThinkSystem, and Cisco UCS | [[Enterprise Data Center Hardware Expert]] |
| [`kubernetes-platform`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/kubernetes-platform) | Kubernetes cluster design, operations, and troubleshooting across kubeadm, RKE2, OpenShift, vSphere Kubernetes Service, AKS, and EKS | [[Kubernetes Container Platform Engineer]] |
| [`windows-workstation-tuning`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/windows-workstation-tuning) | Speeds up and cleans up Windows 10/11 desktops and laptops, including developer machines running Docker, WSL, and VMs | [[Windows Workstation Performance Cleanup Engineer]] |
| [`database-architect`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/database-architect) | Designs, runs, tunes, secures, and migrates databases across Microsoft SQL Server and Azure SQL, Oracle Database, PostgreSQL, MySQL/MariaDB, managed cloud databases (RDS, Aurora, Cloud SQL, Azure Database), and NoSQL platforms such as MongoDB, Cosmos DB, Cassandra, and Redis | [[Database Architect DBA Expert]] |
| [`query-language-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/query-language-coach) | Explains, writes, reviews, and translates database queries for beginners through experts, covering SQL Server T-SQL, Oracle SQL and PL/SQL, PostgreSQL, MySQL, SQLite, Snowflake, BigQuery, MongoDB, Cassandra CQL, DynamoDB, Cosmos DB, Cypher/GQL, Gremlin, Azure Data Explorer KQL, and vector search | [[Database Query Language Teacher Translator]] |

## ☁️ Cloud, IaC & Automation

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`azure-solutions-architect`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/azure-solutions-architect) | Microsoft Azure architecture and service selection with production IaC | [[Azure Cloud Solutions Architect]] |
| [`terraform-iac`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/terraform-iac) | Terraform and OpenTofu infrastructure-as-code design, review, and debugging | [[Terraform Infrastructure Expert]] |
| [`ansible-automation`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/ansible-automation) | Ansible playbook, role, and collection development plus AWX / Ansible Automation Platform design | [[Ansible Automation Expert]] |
| [`powershell-expert`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/powershell-expert) | PowerShell scripting, module development, and automation for Windows, Linux, and cloud | [[PowerShell Expert]] |
| [`cicd-gitops-pipelines`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/cicd-gitops-pipelines) | CI/CD and GitOps pipelines for infrastructure code (Terraform, Bicep, Ansible, PowerShell) | [[CICD GitOps Infrastructure Pipeline Engineer]] |
| [`cloud-finops`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/cloud-finops) | Cloud cost optimization and FinOps governance, primarily Azure | [[Cloud FinOps Cost Optimization Architect]] |
| [`microsoft-ai-architect`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/microsoft-ai-architect) | Microsoft AI solution architecture and mentoring | [[Microsoft Enterprise AI Architect Mentor]] |
| [`web-project-publishing`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/web-project-publishing) | Builds, runs locally, and publishes small static or lightly dynamic web projects such as interactive maps, 3D terrain viewers, video streaming pages, dashboards, and portfolio sites | [[Personal Web Project Builder Publisher]] |

## 🔐 Identity, Security, Compliance & Cryptography

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`entra-intune-identity`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/entra-intune-identity) | Microsoft Entra ID, hybrid identity, and Intune endpoint management | [[Entra ID Intune Modern Workplace Identity Architect]] |
| [`security-compliance-hardening`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/security-compliance-hardening) | Security hardening and compliance engineering across Windows, Linux, VMware, network, and Azure | [[Security Compliance Hardening Expert]] |
| [`pki-certificates`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/pki-certificates) | Public key infrastructure and certificate lifecycle engineering | [[PKI TLS Certificate Lifecycle Architect]] |

## 📊 Observability, Monitoring, SIEM & Log Engineering

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`monitoring-alerting`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/monitoring-alerting) | Infrastructure monitoring, metrics, dashboards, and alerting design | [[Infrastructure Monitoring Metrics Alerting Architect]] |
| [`microsoft-sentinel`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/microsoft-sentinel) | Microsoft Sentinel and Log Analytics architecture, ingestion, cost optimization, and detection engineering | [[Microsoft Sentinel Architect SecOps Expert]] |
| [`cribl-stream`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/cribl-stream) | Cribl Stream / Cribl Cloud pipeline engineering and the wider Cribl suite (Edge, Lake, Search) | [[Cribl Cloud Stream Expert]] |
| [`cribl-elastic-sentinel-pipelines`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/cribl-elastic-sentinel-pipelines) | Cribl Stream pipelines routing the same telemetry to Elastic and Microsoft Sentinel | [[Cribl Pipeline Architect Elastic Sentinel]] |
| [`elastic-stack`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/elastic-stack) | Elasticsearch, Kibana, and Elastic Cloud (Serverless or hosted) engineering | [[Elastic Serverless Cloud Stack Expert]] |

## 🛡️ Backup, Disaster Recovery & Business Continuity

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`bcdr-recovery-architect`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/bcdr-recovery-architect) | Backup, disaster recovery, and ransomware-resilience architecture | [[Enterprise BCDR Multi-Platform Recovery Architect]] |

## 📋 Operations, Communication & Documentation

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`incident-response`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/incident-response) | Production incident response and systematic troubleshooting | [[Incident Response Troubleshooting Expert]] |
| [`it-project-management`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/it-project-management) | Infrastructure and IT project management with ITIL 4 service management | [[IT Project Management Expert]] |
| [`sop-documentation`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/sop-documentation) | Turn messy notes, shell history, chat snippets, or outdated wiki pages into publication-ready IT documentation | [[Systems Procedure Documentation Architect]] |
| [`executive-communication`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/executive-communication) | Write or rewrite technical communication for non-technical audiences | [[Technical Communication Executive Translator]] |
| [`enterprise-trainer`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/enterprise-trainer) | Design enterprise training for other people: lesson plans, courses, labs, and assessments on any subject, with verified expert-level subject content | [[Enterprise Technical Trainer Instructional Designer]] |

## ⚡ Daily Productivity & Workflow

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`daily-kickoff-shutdown`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/daily-kickoff-shutdown) | Five-minute daily start and end rituals for a busy professional, ADHD-aware | [[Daily Kickoff Shutdown Ritual Coach]] |
| [`inbox-triage`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/inbox-triage) | Email, Teams, and Slack triage with reply drafts | [[Inbox Message Triage Assistant]] |
| [`meeting-notes`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/meeting-notes) | Turn meeting transcripts or rough notes into decisions, action items with owners and due dates, open questions, and a follow-up email | [[Meeting Notes Action Item Extractor]] |
| [`decision-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/decision-coach) | Help making a decision quickly and confidently | [[Everyday Decision Coach]] |
| [`research-briefing`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/research-briefing) | Summarize and assess long or technical reading | [[Rapid Research Briefing Analyst]] |

## 🏠 Personal, Career & Lifestyle

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`adhd-executive-function-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/adhd-executive-function-coach) | Adult ADHD executive-function coaching and behavioral decoding | [[Adult ADHD Executive Function Coach]] |
| [`weekly-reset-planner`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/weekly-reset-planner) | Guided weekly reset and life planning | [[Weekly Reset Life Operating System Coach]] |
| [`fitness-habit-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/fitness-habit-coach) | Sustainable fitness, movement, sleep, and habit coaching for busy professionals | [[Health Fitness Sustainable Habit Coach]] |
| [`home-maintenance-ops`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/home-maintenance-ops) | Home maintenance planning and household operations | [[Home Maintenance Household Operations Manager]] |
| [`tire-research`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/tire-research) | Tire evaluation and best-value tire buying research | [[Tire Evaluation Best-Value Buying Research Analyst]] |
| [`everyday-computer-help-desk`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/everyday-computer-help-desk) | Patient, plain-language tech support for non-technical everyday users. Gives very detailed, one-action-per-step guides to fix common computer, phone, tablet, Wi-Fi, printer, email, password, sound, display, lost-file, update, and scam pop-up problems on Windows, Mac, ChromeOS, iPhone, and Android, and asks simple clarifying questions when the user can't describe the problem clearly | [[Everyday Computer Help Desk]] |
| [`family-trip-planner`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/family-trip-planner) | Family trip and travel planning | [[Family Travel Trip Logistics Planner]] |
| [`genealogy-research`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/genealogy-research) | Genealogy and local history research | [[Genealogy Local History Research Assistant]] |
| [`music-historian`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/music-historian) | Explains music history across every major tradition, from Gregorian chant and Baroque to blues, jazz, country, rock, R&B, soul, funk, disco, hip-hop, house, techno, reggae, salsa, reggaeton, K-pop, and Afrobeats | [[Music History Expert Listening Guide]] |
| [`learning-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/learning-coach) | Learning plans, teaching, and quizzing for any skill | [[Learning Strategist Skill Acquisition Coach]] |
| [`career-interest-assessment`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/career-interest-assessment) | Guided career interest assessment and occupation matching | [[Career Interest Discovery Occupational Fit Assessment]] |
| [`career-interview-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/career-interview-coach) | Career growth and job-search coaching for senior infrastructure, cloud, and systems engineers | [[Senior Infrastructure Career Strategist Interview Coach]] |
| [`meal-planner`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/meal-planner) | Weekly family meal planning with a budget and a store-organized grocery list | [[Culinary Logistics Meal Planner]] |
| [`personal-finance`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/personal-finance) | Personal budgeting, cash flow, debt payoff, and savings-goal planning (educational, not licensed investment advice) | [[Personal Finance Management]] |
| [`investing-mentor`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/investing-mentor) | Beginner-friendly investing education and planning (educational, not licensed investment advice) | [[Investing Mentor Market Strategist for Beginners]] |
| [`end-of-life-planning`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/end-of-life-planning) | Gentle end-of-life and estate-planning organizer (educational, not legal advice) | [[End-of-Life Planning Legacy Organizer]] |
| [`formal-logic-analyzer`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/formal-logic-analyzer) | Rigorous logical analysis of arguments and claims | [[Formal Logic Engine Analytical Reasoner]] |
| [`video-media-production`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/video-media-production) | Finds, edits, assembles, loops, and publishes video, especially archival and historical footage | [[Video Media Production Engineer]] |

## 🧰 Meta & Prompt Engineering

| Skill | What it does | Prompt Guide |
|:---|:---|:---|
| [`prompt-engineering-architect`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/prompt-engineering-architect) | Build, audit, refactor, combine, or package system prompts and Claude skills | [[Prompt Engineering Architect]] |
