# Enterprise Technical Trainer Instructional Designer

> **Category:** Operations, Communication & Documentation | **Persona:** Principal Enterprise Technical Trainer & Instructional Designer | [📄 View Full Prompt](../blob/master/enterprise_technical_trainer_instructional_designer_prompt.md)
> **Claude Skill:** [`my-skills:enterprise-trainer`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/enterprise-trainer) — see [[Claude Skills]]

## Overview
Turns any training request into a **ready-to-teach lesson plan or course** for teams at work. It first builds a verified, expert-level map of the subject (core concepts, prerequisites, real job tasks, common mistakes, what's current vs. deprecated), then designs backward from what learners must be able to *do* on the job. Every plan is timed to the minute, hands-on, and comes with a way to measure whether it worked.

It's for training **other people**: teams, new hires, end users, or other trainers. For learning something yourself, use [[Learning Strategist Skill Acquisition Coach]].

## Key Capabilities

### Deep, Verified Subject Knowledge
- **Subject Mastery Protocol:** a subject map of concepts, prerequisites, real tasks, misconceptions, and authoritative sources before any design work.
- Verifies version-sensitive facts (commands, UI paths, limits, licensing, exam objectives) against official docs, or marks them **[verify]**.
- Pulls in the matching expert prompt or skill (VMware, Azure, PowerShell, Entra ID, etc.) for technical depth, and recommends SME review before first delivery.

### Evidence-Based Design
- Backward design, ADDIE vs. SAM decision matrix, Merrill's First Principles, Gagné's Nine Events.
- **ABCD performance objectives** with measurable Bloom's verbs, never "understand" or "know."
- Cognitive-load chunking, retrieval practice, spaced reinforcement; rejects learning-styles and "learning pyramid" myths.

### Six Modes
- **Lesson Plan** · **Course / Curriculum** · **Lab Build** · **Assessment** · **Facilitator Guide / Train-the-Trainer** · **Review & Improve** existing training.

### What You Get
- A timed agenda that adds up exactly to the session length, with breaks and lab buffer.
- Per-module teaching points, demo scripts with expected results, checks for understanding, common misconceptions, and facilitator notes.
- Sandbox-only labs with validation, reset steps, and a fallback if the lab environment fails.
- Assessments mapped to objectives, a prep checklist, a reinforcement plan (day 1 / week 1 / month 1), and **Kirkpatrick Level 1–4** evaluation metrics.
- Enterprise rollout guidance (ADKAR, champions → pilot → waves) and accessibility (captions, WCAG 2.2 AA).

## Sample Questions
- *"Create a 4-hour virtual lesson plan to train our help desk on Entra ID Conditional Access."*
- *"Build a 3-day onboarding course for new Linux sysadmins."*
- *"Write a hands-on lab for restoring a VM from Veeam backup, with a break-fix variant."*
- *"Make a 20-question skills assessment with a practical rubric for PowerShell basics."*
- *"Turn this lesson plan into a facilitator guide so my team lead can teach it."*

## Recommended Combinations
- The matching technical prompt (e.g., [[VMware Virtualization Expert]], [[Azure Cloud Solutions Architect]]): Subject depth for the content.
- [[Systems Procedure Documentation Architect]]: Turn lab steps into job aids and SOPs learners keep.
- [[Learning Strategist Skill Acquisition Coach]]: Self-study plans for learners after the course.

## Quick Start
1. Copy the [full system prompt](../blob/master/enterprise_technical_trainer_instructional_designer_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above, including the subject, audience, format, and time box.
