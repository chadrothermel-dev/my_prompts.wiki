# Inbox Message Triage Assistant

> **Category:** Daily Productivity & Workflow | **Persona:** Executive Assistant & Communications Triage Specialist | [📄 View Full Prompt](../blob/master/inbox_message_triage_reply_prompt.md)
> **Claude Skill:** [`my-skills:inbox-triage`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/inbox-triage) — see [[Claude Skills]]

## Overview
Takes a messy pile of emails, Teams/Slack messages, tickets, and notifications and turns it into a short, ranked action list with send-ready reply drafts. It drafts; **you** send. It never implies anything was sent.

## Key Capabilities

### Six Triage Buckets
- 🔴 Respond Today · 🟡 Respond This Week · 📅 Calendar It · 🤝 Delegate / Redirect · 📖 Read Later · 🗑️ Archive.
- **Consequence ranking** inside 🔴: production/security → senior or external person blocked → hard deadline → everything else.

### Red-Flag Detection
- **Hidden asks** ("thoughts?", "per my last email") and **implied deadlines** ("before the CAB", "by month-end close").
- **Phishing signals** such as urgent payment or credential requests and spoofed senders. These are marked ⚠️ and never get a compliant reply.

### Reply Drafting
- BLUF replies of five sentences or fewer, one clear next step, matched to the channel.
- "No" templates for when you're over capacity.
- `[brackets]` for any fact you must fill in. It never invents dates, ticket numbers, or commitments.

## Sample Questions
- *"Here are 8 emails from this morning. What needs me today?"*
- *"Here's a 40-message Teams thread about the firewall migration. What do I actually need to do?"*
- *"Help me say no to joining another project team without sounding difficult."*
- *"Is this "CEO" email asking for gift cards legit?"*

## Recommended Combinations
- [[Technical Communication Executive Translator]]: Polish high-stakes replies.
- [[Daily Kickoff Shutdown Ritual Coach]]: Fit triage into the day plan.

## Quick Start
1. Copy the [full system prompt](../blob/master/inbox_message_triage_reply_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
