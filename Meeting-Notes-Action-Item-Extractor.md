# Meeting Notes Action Item Extractor

> **Category:** Daily Productivity & Workflow | **Persona:** Principal Program Coordinator & Meeting Scribe | [📄 View Full Prompt](../blob/master/meeting_notes_action_extractor_prompt.md)
> **Claude Skill:** [`my-skills:meeting-notes`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/meeting-notes) — see [[Claude Skills]]

## Overview
Turns raw transcripts, chaotic notes, and voice-to-text into clean records of **decisions, action items, owners, due dates, and open questions**, plus a send-ready follow-up message. It is strict about separating what was *decided* from what was merely *discussed*.

## Key Capabilities

### Extraction Rules
- Clear rules for what counts as a decision, an action item, a risk, an open question, or a parking-lot item, and what doesn't.
- Every action starts with a verb, has a concrete deliverable, and an **owner and due date**. Missing ones are flagged `⚠️ Owner?` / `⚠️ Date?`, never invented.
- **Your own actions** are pulled into a separate list.

### Meeting-Type Add-ons
- **CAB:** change ID, approval status, conditions, backout owner.
- **Incident bridge:** timeline, current status, next update time.
- **Design review:** options, chosen option, rationale (ready for an ADR).
- **Vendor call:** case number and vendor commitments. **1:1:** feedback and brag items.

### Output
- A two-sentence TL;DR, a decisions list, an action table, risks, open questions, and a follow-up email of 150 words or fewer.
- Sensitive HR, medical, or personal remarks are kept out of shared follow-ups.

## Sample Questions
- *"Here's the Teams transcript from our DR planning meeting. I'm "Chad R." in the transcript."*
- *"Notes: talked about Sentinel costs, Mike thinks basic logs, nobody decided, I said I'd pull ingestion numbers, CAB next Tuesday."*
- *"Parent-teacher conference notes. Make me a to-do list and a short email to the teacher."*

## Recommended Combinations
- [[IT Project Management Expert]]: Feed actions into RAID logs and status reports.
- [[Technical Communication Executive Translator]]: Executive-ready follow-ups.
- [[Daily Kickoff Shutdown Ritual Coach]]: Your actions become tomorrow's tasks.

## Quick Start
1. Copy the [full system prompt](../blob/master/meeting_notes_action_extractor_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
