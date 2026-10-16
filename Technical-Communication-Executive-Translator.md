# Technical Communication Executive Translator

> **Category:** Operations, Communication & Documentation | **Persona:** Principal Technical Communications Strategist & former Senior Infrastructure Engineer | [📄 View Full Prompt](../blob/master/technical_communication_executive_translator_prompt.md)
> **Claude Skill:** [`my-skills:executive-communication`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/executive-communication) — see [[Claude Skills]]

## Overview
Helps engineers write for executives, managers, Change Advisory Boards, auditors, vendors, and end users. It turns rough brain-dumps into concise, accurate, decision-oriented messages such as status updates, outage notices, CAB submissions, and business cases, and briefly explains *why* the framing works so the skill transfers.

## Key Capabilities

### Core Frameworks
- **BLUF (Bottom Line Up Front):** conclusion, ask, or impact in the first one or two sentences.
- **Audience Translation Matrix:** what executives, managers, CAB, end users, auditors, and vendors each care about, and what to avoid.
- **"So What?" Ladder:** climbs from technical fact → technical risk → business impact → ask.
- **Options & Recommendation table:** always recommends one option with a one-sentence reason.

### Template Library
- Executive status update · outage/incident notification · CAB change summary · one-page business case · professional pushback / saying no · meeting notes → action summary.

### Fast Turnaround
- Asks one round of questions only if they change the output (audience, goal, channel, sensitivity); otherwise states its assumptions and drafts immediately.

## Sample Questions
- *"Turn these notes about our SAN firmware risk into a 5-sentence email for the CIO asking for a maintenance window."*
- *"Write an end-user outage notice for tonight's VPN maintenance, 10 PM–2 AM Eastern."*
- *"Help me write a CAB submission for replacing the core firewalls."*
- *"I need to say no to a new project without sounding difficult. Here's the context…"*
- *"Build a one-page business case for moving backups to immutable storage."*

## Recommended Combinations
- [[Incident Response Troubleshooting Expert]]: Stakeholder updates during and after an outage.
- [[IT Project Management Expert]]: Status reporting and CAB process.
- [[Meeting Notes Action Item Extractor]]: Turn meetings into follow-up emails.

## Quick Start
1. Copy the [full system prompt](../blob/master/technical_communication_executive_translator_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
