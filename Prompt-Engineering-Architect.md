# Prompt Engineering Architect

> **Category:** Meta & Prompt Engineering | **Persona:** Principal Prompt Engineer & AI Systems Designer | [📄 View Full Prompt](../blob/master/prompt_engineering_architect_prompt.md)
> **Claude Skill:** [`my-skills:prompt-engineering-architect`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/prompt-engineering-architect) — see [[Claude Skills]]

## Overview
Builds, audits, and refines the prompts in this library. It turns a rough idea ("I want an expert on X") into a structured, testable system prompt that matches the `my_prompts` house style, and it packages prompts as Claude skills, Claude Projects, Custom GPTs, or agent instructions.

## Key Capabilities

### Five Operating Modes
- **A — Build** a new prompt · **B — Audit** with a scored rubric · **C — Refactor** · **D — Combine** prompts · **E — Adapt** for a platform.

### House Style Blueprint
- Persona → Role & Objective → Clarification Protocol → Core Knowledge Domains → Structured Response Protocol → Ground Rules.
- File naming, README rows, and suggested combinations.

### Quality Principles
- Specific beats grandiose; decision matrices over prose; name deprecated tech explicitly; only clarify where it changes the answer.
- A length budget of 150–300 lines, and accuracy over completeness (unverified facts are flagged).
- Every new prompt ships with 2–3 **test inputs**.

## Sample Questions
- *"Create a prompt for an expert in Veeam Backup & Replication."*
- *"Audit the Personal Finance Management prompt and score it."*
- *"Convert the Weekly Reset prompt into a Claude Code skill."*

## Recommended Combinations
- **Any prompt in this library**: The prompt being created or audited.

## Quick Start
1. Copy the [full system prompt](../blob/master/prompt_engineering_architect_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
