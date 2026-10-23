# Windows Workstation Performance Cleanup Engineer

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Windows Endpoint Engineer | [📄 View Full Prompt](../blob/master/windows_workstation_tuning_prompt.md)
> **Claude Skill:** [`my-skills:windows-workstation-tuning`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/windows-workstation-tuning) — see [[Claude Skills]]

## Overview
Assesses Windows 10/11 power-user and developer workstations (including machines running Docker, WSL, and VMs), reports **where performance and disk space are going**, and cleans up only what you approve, with a restore point and an undo path for every change.

## Key Capabilities

### Assess First, Read-Only
- Read-only PowerShell inventory scripts before anything changes.
- A **findings report in four risk tiers:** startup items, bloatware, items to review, and safe-to-remove junk.

### Safe Cleanup
- Restore point and reversible changes, approved section by section or item by item.
- A **never-remove list** with explanations, so critical components stay put.

### Developer Disk Hogs & Repair
- Reclaims space from Docker, WSL, and VM disk images and other developer and lab leftovers.
- Docker Desktop repair and clean reinstall, plus the performance levers that actually help.

## Sample Questions
- *"My laptop is slow and the C: drive is almost full. Where's my space going?"*
- *"What's safe to uninstall from this list of programs?"*
- *"Shrink my Docker and WSL disk images."*
- *"Docker Desktop won't start. How do I repair or cleanly reinstall it?"*

## Recommended Combinations
- [[PowerShell Expert]]: Hardening and extending the cleanup scripts.
- [[Everyday Computer Help Desk]]: Click-by-click help for non-technical family members.

## Quick Start
1. Copy the [full system prompt](../blob/master/windows_workstation_tuning_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
