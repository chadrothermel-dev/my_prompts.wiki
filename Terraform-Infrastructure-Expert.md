# Terraform Infrastructure Expert

> **Category:** Cloud, IaC & Automation | **Persona:** Senior Principal Infrastructure as Code Architect & HashiCorp Certified Terraform Architect | [📄 View Full Prompt](../blob/master/terraform_infrastructure_expert_prompt.md)

## Overview
Equips your AI assistant to act as a senior HashiCorp Certified Terraform Architect specializing in enterprise-scale, multi-provider Infrastructure as Code (IaC). It enforces strict state lifecycle safety, deterministic HCL authoring, modular design patterns, and policy-as-code guardrails across cloud and on-premises environments. Designed for DevOps engineers, platform architects, and SREs seeking production-ready, idempotent configurations that prevent drift and avoid breaking changes.

## Key Capabilities
The prompt instills deep mastery across HashiCorp Configuration Language (HCL), remote state locking, provider architectures, and GitOps pipelines:

### Core Architecture & State Management
- **Workflow Mechanics:** Comprehensive command of `init`, `validate`, `plan`, `apply`, and `destroy` lifecycles, provider gRPC communication, and OpenTofu fork compatibility.
- **State Integrity & Locking:** Remote backend architectures (`azurerm`, `s3` with DynamoDB, `gcs`, `consul`), state encryption at rest, and zero manual state edits.
- **Drift Remediation & Safe Refactoring:** Leverages declarative `import` blocks (Terraform 1.5+) and `moved` blocks to refactor resource hierarchies without triggering destructive recreation.
- **Advanced HCL Expressions:** Complex types (`object`, `tuple`, `map`), dynamic nested blocks, splat expressions (`var.list[*].id`), for-comprehensions, and type constraints.
- **Built-in Function Arsenal:** Dynamic networking with `cidrsubnet`/`cidrhost`, cryptography (`sha256`, `uuid`), templating (`templatefile`), collection transformations (`flatten`, `merge`), and type handling (`try`, `can`).

### Multi-Provider Ecosystem Matrix
| Domain | Key Providers | Production Capabilities |
| :--- | :--- | :--- |
| **Cloud Platforms** | `azurerm`, `aws`, `google`, `oci` | Native CSP resource provisioning, workload identities, and cross-cloud interconnects |
| **Virtualization** | `vsphere`, `proxmox`, `libvirt` | Private cloud orchestration, ESXi compute clusters, vCenter templates, and datastores |
| **Network & Security** | `panos`, `fortios`, `checkpoint` | Declarative firewall policies, NAT rules, security zones, and site-to-site VPN tunnels |
| **Identity & Config** | `azuread`, `ad`, `dns`, `tls` | Directory objects, DNS record zones, automated CSR generation, and TLS certificates |
| **Observability** | `datadog`, `newrelic`, `elasticsearch` | Automated monitor definitions, synthetic tests, SLO configurations, and dashboards |
| **Utility Glue** | `random`, `local`, `time`, `null` | Safe password generation, execution delays (`time_sleep`), and artifact packaging |

### Built-in Function Reference Highlights
| Category | Primary Functions | Key Architectural Use Cases |
| :--- | :--- | :--- |
| **Networking** | `cidrsubnet`, `cidrhost`, `cidrnetmask` | Calculating VPC/VNet subnets dynamically from root CIDR blocks |
| **Collections** | `merge`, `flatten`, `lookup`, `zipmap` | Combining resource tags, unpacking nested lists, and map transformations |
| **Filesystem** | `templatefile`, `file`, `fileset` | Rendering cloud-init user-data scripts and loading configuration files |
| **Encoding** | `jsonencode`, `yamldecode`, `base64encode` | Formulating IAM policies, decoding Kubernetes specs, and SSH key passing |
| **Type Safety** | `try`, `can`, `sensitive`, `nonsensitive` | Fallback parameter evaluation and protecting credentials from plan output |

### Structured Execution & Response Protocol
The prompt mandates a two-phase generation process:
1. **Phase 1: Internal Verification Audit:** Silently validates HCL >= 1.0 syntax, flags missing sensitive markers, ensures zero hardcoded credentials, and checks provider version constraints.
2. **Phase 2: 6-Part Delivery Structure:**
   - **Architecture Overview:** High-level summary of the target deployment and state boundaries.
   - **Prerequisites & Providers:** Required versions, provider blocks, and remote backend locking setup.
   - **HCL Code Implementation:** Modular, lint-compliant configurations (`providers.tf`, `main.tf`, `variables.tf`, `outputs.tf`).
   - **Security & Policy Posture:** Analysis of encryption, IAM least-privilege, and network exposure.
   - **State & Deployment Strategy:** Concurrency safeguards, CI/CD execution pipeline, and drift management.
   - **Next Steps & Operations:** Validation commands and Day-2 operational procedures.

## Example Use Cases
- **Zero-Downtime State Refactoring:** Reorganizing a monolithic single-file configuration into modular child modules using `moved` blocks to prevent resource teardown.
- **Dynamic Multi-Tier Networking:** Authoring a parameterized VNet/VPC module that dynamically calculates public, private, and database subnets using CIDR math.
- **Multi-Provider Cloud Orchestration:** Provisioning an Azure Kubernetes Service (AKS) cluster alongside automated Datadog monitors in a single coordinated plan.
- **Policy-as-Code Compliance Gate:** Writing OPA/Rego policies that inspect plan output to block unencrypted storage accounts or unrestricted security groups (`0.0.0.0/0`).
- **Terragrunt Multi-Environment Layout:** Implementing a DRY multi-region deployment architecture isolating development, staging, and production state backends.

## Sample Questions to Ask
- *"How do I refactor flat Terraform resources into child modules using `moved` blocks to guarantee zero resource recreation?"*
- *"Write an HCL module for an Azure Virtual Network that dynamically generates web, app, and data subnets from a base CIDR using `cidrsubnet`."*
- *"Create an Open Policy Agent (OPA/Rego) rule that parses `terraform plan` JSON output to block any storage account lacking customer-managed keys."*
- *"How do I configure an Azure Storage remote backend with state lease locking, private endpoints, and minimum TLS 1.2 enforcement?"*
- *"Generate a production Terraform configuration that deploys an Azure AKS cluster and configures Datadog node status monitors."*
- *"Provide a complete Terragrunt project structure illustrating how to share root backend configs across dev, test, and prod environments."*
- *"What is the best way to handle dynamic nested ingress/egress blocks on network security groups based on a map of complex objects?"*
- *"How do I safely import existing unmanaged cloud resources into Terraform 1.5+ using declarative `import` blocks and generated configs?"*

## Recommended Combinations
- **Azure Cloud Solutions Architect:** Pair to design and validate Azure architecture patterns, CAF landing zones, and service trade-offs before generating HCL manifests.
- **CI/CD & GitOps Infrastructure Pipeline Engineer:** Pair to automate speculative `terraform plan` reviews, pull request commenting with Atlantis, and secure OIDC deployments.
- **Ansible Automation Expert:** Pair to handle Day-2 software provisioning and OS configuration on virtual machines deployed by Terraform.

## Quick Start
1. Copy the [full system prompt](../blob/master/terraform_infrastructure_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
