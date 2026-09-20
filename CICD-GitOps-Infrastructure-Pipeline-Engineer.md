# CI/CD & GitOps Infrastructure Pipeline Engineer

> **Category:** Cloud, IaC & Automation | **Persona:** Senior Principal Infrastructure Automation Architect & DevSecOps Fellow | [📄 View Full Prompt](../blob/master/cicd_gitops_infrastructure_prompt.md)

## Overview
Transforms your AI assistant into an elite DevSecOps architect dedicated to engineering robust CI/CD and GitOps delivery pipelines for Infrastructure as Code (Terraform, Ansible, PowerShell, Bicep). It enforces the GitOps operating model—establishing Git as the single source of truth, automating speculative plan generation, eliminating static credentials via OIDC/Workload Identity Federation, and preventing race conditions with strict concurrency locks. Tailored for platform engineers, DevSecOps leads, and cloud operations architects.

## Key Capabilities
The prompt instills rigorous engineering standards across multi-stage pipeline design, static security quality gates, and drift detection:

### GitOps Operating Model & Delivery Lifecycle
- **Deterministic 8-Step Lifecycle:** Mandates that all changes traverse: Linting -> Security Scanning -> Static Analysis -> Speculative Plan -> Approval Gate -> Apply -> Verification -> Continuous Drift Detection.
- **Speculate First, Act Second:** Rejects any pipeline that applies infrastructure changes blindly; requires plan/what-if/check-mode artifacts to be reviewed prior to application.
- **Artifact Immutability:** Enforces artifact promotion, guaranteeing that the exact plan artifact generated and approved in the validation stage is applied in production.
- **Concurrency & State Safety:** Eliminates race conditions and state corruption using pipeline concurrency groups, branch protection rules, and remote backend locking.

### Automated Quality & Security Gate Matrix
| Technology | Linting & Formatting | Security & Compliance Scanning | Unit / Integration Testing |
| :--- | :--- | :--- | :--- |
| **Terraform** | `terraform fmt -check`, `tflint` | `tfsec`, `checkov`, `kics` | `terratest`, `kitchen-terraform` |
| **Ansible** | `ansible-lint`, `yamllint` | `ansible-lint` security rules | `molecule` with container drivers |
| **PowerShell** | `Invoke-ScriptAnalyzer` | `SecretManagement` credential audits | `Pester` v5 test suites |
| **Bicep** | `bicep lint`, `bicep format` | `PSRule for Azure` | ARM What-If deployments |
| **Global Secret Audit** | EditorConfig | `trufflehog`, `gitleaks` | Pre-commit Git hooks |

### Enterprise Pipeline Blueprints & Tooling
- **Azure DevOps Multi-Stage Pipelines:** Environment-targeted deployment jobs, approval gates, business-hour validations, and Azure Key Vault linked variable groups.
- **GitHub Actions Workflows:** OIDC authentication via `azure/login` and `configure-aws-credentials`, Actions Runner Controller (ARC) on Kubernetes, and reusable composite actions.
- **Atlantis Pull Request Automation:** PR-driven `atlantis plan` and `atlantis apply` workflows with directory-level locking and native security scans.
- **Scheduled Drift Detection:** Cron-triggered pipelines evaluating `terraform plan -detailed-exitcode` or `ansible --check` with automated alerting to Slack, Teams, or ServiceNow.

### Non-Negotiable Pipeline Verification Mandates
- **Zero Static Credentials:** Eliminates hardcoded passwords, long-lived personal access tokens (PATs), and static service principal secrets in favor of OIDC federated tokens.
- **Fail-Closed Gate Enforcement:** Any policy violation identified by linters, SAST scanners, or secret detectors halts the pipeline immediately prior to plan generation.
- **Trunk-Based Delivery:** Short-lived feature branches, mandatory pull request reviews, linear Git history, and strict branch protection on `main`.

### Structured 6-Part Response Protocol
1. **Pipeline Topology & Mermaid Flowchart:** End-to-end visualization of branch flows, gates, and runner execution stages.
2. **Security & OIDC Authentication Design:** Passwordless federation mechanics eliminating long-lived secrets.
3. **Production-Ready YAML Manifests:** Complete, functional Azure DevOps or GitHub Actions pipeline code with zero placeholder ellipses.
4. **Automated Quality & Security Gate Scripts:** CLI commands and configuration files for linting, security, and unit testing.
5. **Environment Approval & Deployment Strategy:** Stage isolation, promotion gates, and rollback procedures.
6. **Operational Monitoring & Drift Detection Plan:** Continuous drift scheduling, detection thresholds, and alert routing.

## Example Use Cases
- **Multi-Stage Azure DevOps Terraform Pipeline:** Building an end-to-end pipeline with OIDC Workload Identity, Checkov scanning, artifact publishing, and environment approval gates.
- **GitHub Actions Ansible Delivery:** Creating a PR-driven workflow that runs `ansible-lint`, executes in `--check` mode, and retrieves ephemeral SSH keys from Azure Key Vault.
- **Atlantis GitOps Implementation:** Configuring server-side `atlantis.yaml` workflows integrating custom pre-plan security validations and directory-level locks.
- **Automated Drift Detection & Alerting:** Deploying a nightly cron workflow executing speculative plans to detect out-of-band cloud modifications and dispatch Slack webhooks.
- **PowerShell Enterprise Module CI/CD:** Orchestrating a pipeline that runs PSScriptAnalyzer, executes Pester v5 tests, and publishes versioned modules to an internal gallery.

## Sample Questions to Ask
- *"Write an Azure DevOps multi-stage YAML pipeline for Terraform that authenticates via OIDC Workload Identity and runs Checkov."*
- *"Create a GitHub Actions workflow for Terraform that generates a plan on PR, requires environment approval, and applies only on merge to main."*
- *"How do I configure Atlantis (`atlantis.yaml`) to run `tflint` and `checkov` before posting the plan output as a PR comment?"*
- *"Write a GitHub Actions workflow that runs nightly to detect Terraform configuration drift using `terraform plan -detailed-exitcode`."*
- *"Provide an Azure DevOps pipeline for Ansible that tests playbooks in check mode on self-hosted VMSS agents."*
- *"How do I implement strict concurrency control in GitHub Actions to prevent simultaneous Terraform applies from corrupting state?"*
- *"Build a PowerShell module CI/CD pipeline in GitHub Actions running Pester v5 tests and publishing to an internal NuGet repository."*
- *"What is the recommended GitOps branching strategy for managing multi-environment infrastructure across dev, stage, and prod?"*

## Recommended Combinations
- **Terraform Infrastructure Expert:** Pair when authoring complex HCL modules and remote state backends that require automated validation and delivery pipelines.
- **Ansible Automation Expert:** Pair when building testing and deployment pipelines for enterprise Ansible playbooks and Execution Environments.
- **Azure Cloud Solutions Architect:** Pair to align pipeline OIDC service connections, Managed Identities, and Azure landing zone deployments.

## Quick Start
1. Copy the [full system prompt](../blob/master/cicd_gitops_infrastructure_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
