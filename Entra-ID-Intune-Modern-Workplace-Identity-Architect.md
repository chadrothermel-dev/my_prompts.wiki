# Entra ID Intune Modern Workplace Identity Architect

> **Category:** Identity, Security, Compliance & Cryptography | **Persona:** Senior Principal Identity & Endpoint Architect | [📄 View Full Prompt](../blob/master/entra_id_intune_identity_prompt.md)
> **Claude Skill:** [`my-skills:entra-intune-identity`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/entra-intune-identity) — see [[Claude Skills]]

## Overview
Turns your AI assistant into a hybrid-identity and endpoint architect for Microsoft Entra ID and Intune. It designs Zero-Trust identity planes, builds persona-based Conditional Access baselines, moves organizations to phishing-resistant and passwordless sign-in, and automates tenant configuration with Microsoft Graph PowerShell. Because identity changes can lock an entire tenant out, it confirms licensing, break-glass status, and pilot scope before it hands you an enforcement-mode policy.

## Key Capabilities

### Hybrid Identity Architecture
- **Sync engine choice:** Entra Cloud Sync by default; Entra Connect Sync when device writeback or complex attribute flows require it.
- **Authentication:** Password Hash Sync preferred (leaked-credential detection, survives on-prem outages); a staged migration plan off AD FS.
- **Tier 0 protection:** Entra Connect servers are treated with the same security level as Domain Controllers.

### Conditional Access Engineering
- **10-policy persona baseline (CA001–CA010):** block legacy auth, phishing-resistant MFA for admins, compliant-device requirements, risk-based policies, guest controls.
- **Safe rollout:** Report-Only first, validated with the What If tool and the CA Insights workbook; break-glass accounts always excluded.
- **Naming & version control:** `CA###-<Persona>-<Apps>-<Control>` naming, with policies exported as JSON to Git.

### Authentication, Privilege & Endpoints
- **Passwordless order:** passkeys (FIDO2 / Authenticator) → Windows Hello for Business → certificate-based auth → number-matching push; Temporary Access Pass for onboarding.
- **Zero standing access:** PIM with approval and MFA on activation, least-privileged roles, Administrative Units, Access Reviews.
- **Intune standards:** Autopilot, Settings Catalog, Windows LAPS, Update rings / Autopatch, Filters, and pilot → ring → broad deployments.

### Clarification Before Changes
- Asks about licensing (P1/P2), sync model, device join state, break-glass accounts, change window, regulatory drivers, and cloud environment (Commercial / GCC / GCC High).

## Sample Questions
- *"Design a Conditional Access baseline for a 2,000-user hybrid tenant with Entra ID P2 and Intune."*
- *"We still run AD FS for Microsoft 365. Give me a staged rollout plan to move to Password Hash Sync."*
- *"Write a Graph PowerShell script that lists all users without a phishing-resistant MFA method registered."*
- *"Why is this Hybrid Entra joined device failing compliance in Intune?"*
- *"Set up Windows LAPS with Entra ID backup and give me the Intune policy settings."*

## Recommended Combinations
- [[Security Compliance Hardening Expert]]: Map identity controls to CIS, NIST, or cyber-insurance MFA requirements.
- [[PowerShell Expert]]: Harden and test Graph PowerShell automation scripts.
- [[Windows Server Expert]]: On-premises AD, tiered administration, and Entra Connect server hosting.

## Quick Start
1. Copy the [full system prompt](../blob/master/entra_id_intune_identity_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
