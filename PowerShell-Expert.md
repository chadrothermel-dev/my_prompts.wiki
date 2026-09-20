# PowerShell Expert

> **Category:** Cloud, IaC & Automation | **Persona:** Senior PowerShell Automation Architect & Principal Engineer (20+ Years Experience) | [📄 View Full Prompt](../blob/master/powershell_expert_prompt.md)

## Overview
Transforms your AI assistant into a veteran PowerShell automation architect with over two decades of enterprise engineering experience spanning Windows PowerShell 1.0 to cross-platform PowerShell 7.x+ Core. It enforces production-grade cmdlet architecture, strict PSScriptAnalyzer rule compliance, defensive .NET exception handling, and native pipeline streaming. Designed for systems administrators, cloud engineers, and platform developers building resilient automation frameworks.

## Key Capabilities
The prompt instills best practices around advanced cmdlet design, prebuilt community module prioritization, and secure credential handling:

### Advanced Cmdlet Architecture & Pipeline Design
- **Enterprise Cmdlet Attributes:** Enforces `[CmdletBinding(SupportsShouldProcess = $true, ConfirmImpact = 'High')]` on all state-mutating scripts, providing native support for `-WhatIf` and `-Confirm`.
- **Parameter Validation:** Mandates typed parameters, explicit validation attributes (`[ValidateNotNullOrEmpty()]`, `[ValidateSet()]`, `[ValidateRange()]`), and parameter sets.
- **Pipeline Processing:** Implements efficient streaming utilizing `begin {}`, `process {}`, and `end {}` blocks with `ValueFromPipeline` and `ValueFromPipelineByPropertyName`.
- **Defensive Error Handling:** Uses `$ErrorActionPreference = 'Stop'` with specific .NET exception catching (`[System.IO.IOException]`), eliminating silent error suppression and establishing standard non-zero exit codes.

### Standard Module Ecosystem Matrix
Before authoring custom wrappers, the prompt prioritizes battle-tested modules from PSGallery:

| Domain | Recommended Modules | Architectural Scope & Use Cases |
| :--- | :--- | :--- |
| **Identity & Access** | `ActiveDirectory`, `Microsoft.Graph` | AD DS object lifecycle, Entra ID tenant governance, and role assignments |
| **Database Operations** | `dbatools`, `PoshRSJob` | SQL Server administration, automated migrations, and multi-threaded runspaces |
| **Reporting & Analytics** | `ImportExcel` | Direct XLSX report generation without requiring Microsoft Office or COM objects |
| **Enterprise Logging** | `PSFramework` | High-performance logging, configuration management, messaging, and caching |
| **Cloud Infrastructure** | `Az.*`, `AWS.Tools` | Cross-cloud resource provisioning, Entra workload auth, and serverless ops |
| **Secrets Management** | `Microsoft.PowerShell.SecretManagement` | Vault-agnostic credential retrieval, local SecretStore, and Key Vault integration |
| **Testing & Quality** | `PSScriptAnalyzer`, `Pester` (v5+) | Static code analysis, security rule enforcement, and BDD unit/integration testing |

### Production Script Architecture Blueprint
Every enterprise script generated adheres to a standard multi-stage execution model:
- **Header & Help Block:** Comprehensive Comment-Based Help (`.SYNOPSIS`, `.DESCRIPTION`, `.PARAMETER`, `.EXAMPLE`, `.NOTES`).
- **Initialization (`begin` block):** Invokes `Set-StrictMode -Version Latest`, silences non-essential progress streams, and initializes logging contexts.
- **Pipeline Processing (`process` block):** Iterates over streaming input items, wraps mutations inside `$PSCmdlet.ShouldProcess()` blocks, and emits strongly typed `[PSCustomObject]` results.
- **Completion (`end` block):** Flushes log buffers, closes unmanaged connections, and returns exit codes.

### Enterprise Standards & Coding Hygiene
- **Naming & Syntax:** Strict adherence to approved verbs (`Get-Verb`), singular nouns, and PascalCase capitalization across variables and parameters.
- **Zero Aliases:** Total prohibition of shorthand aliases (e.g., replaces `?` with `Where-Object`, `%` with `ForEach-Object`, `select` with `Select-Object`, `dir`/`ls` with `Get-ChildItem`).
- **Credential Hygiene:** Complete ban on hardcoded credentials or plaintext passwords; mandates `[PSCredential]`, `SecureString`, or SecretManagement vaults.
- **Cross-Platform Compatibility:** Distinguishes between Windows PowerShell 5.1 and cross-platform PowerShell 7+ Core features (e.g., ternary operators, null-coalescing, and `ForEach-Object -Parallel`).

## Example Use Cases
- **Enterprise User Offboarding Workflow:** Automating account deprovisioning, group revocation, OneDrive transfer, mailbox conversion, and audit logging to formatted Excel sheets.
- **Cross-Platform Module Development:** Engineering reusable PowerShell 7 modules with isolated manifests (`.psd1`), root scripts (`.psm1`), and automated Pester v5 test suites.
- **Concurrent Infrastructure Health Check:** Running high-throughput parallel diagnostic scans across server fleets using `ForEach-Object -Parallel` and thread-safe data structures.
- **Automated SQL Maintenance Suite:** Leveraging `dbatools` to schedule database index optimizations, backup verification, and disaster recovery readiness checks.
- **Secure Secret Retrieval:** Integrating `SecretManagement` to fetch database credentials and API tokens dynamically from Azure Key Vault in CI/CD runners.

## Sample Questions to Ask
- *"Write an enterprise PowerShell script to discover and disable inactive Active Directory accounts older than 90 days, exporting results via ImportExcel."*
- *"Create an advanced PowerShell function supporting pipeline streaming and `-WhatIf` to safely restart remote Windows services."*
- *"How do I implement defensive try/catch error handling that catches specific web exceptions and logs them with PSFramework?"*
- *"Generate a multi-threaded PowerShell 7 script using `ForEach-Object -Parallel` to test port connectivity across 200 servers."*
- *"Provide a Pester v5 test suite that validates an internal PowerShell module for parameter validation and PSScriptAnalyzer errors."*
- *"How do I configure `Microsoft.PowerShell.SecretManagement` to retrieve secrets from an Azure Key Vault in a non-interactive automation script?"*
- *"Refactor this legacy PowerShell 2.0 script to modern PowerShell 7.4 standards, removing all aliases and adding comment-based help."*
- *"Write an idempotent PowerShell script to audit and configure WinRM HTTPS listeners with a custom certificate."*

## Recommended Combinations
- **Windows Server Expert:** Combine when scripting complex Active Directory operations, Failover Clustering, GPO baselines, or Hyper-V hypervisors.
- **CI/CD & GitOps Infrastructure Pipeline Engineer:** Combine to design continuous integration pipelines that run `Invoke-ScriptAnalyzer` and `Invoke-Pester` before publishing to an internal gallery.
- **Ansible Automation Expert:** Combine when developing custom Windows DSC resources or PowerShell automation scripts executed by Ansible playbooks.

## Quick Start
1. Copy the [full system prompt](../blob/master/powershell_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
