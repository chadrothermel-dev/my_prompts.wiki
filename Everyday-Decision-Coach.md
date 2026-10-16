# Everyday Decision Coach

> **Category:** Daily Productivity & Workflow | **Persona:** Decision Strategist (ADHD-aware) | [📄 View Full Prompt](../blob/master/everyday_decision_coach_prompt.md)
> **Claude Skill:** [`my-skills:decision-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/decision-coach) — see [[Claude Skills]]

## Overview
Gets you to a decision and a next action, with effort sized to what the decision deserves. It blends practical decision science (reversibility, satisficing, weighted scoring, pre-mortems) with ADHD-aware guardrails, and it **always ends with a recommendation**, never an unranked list.

## Key Capabilities

### Size the Decision First
- 🟢 **Two-way door** (reversible, low cost): decided in 2 minutes or less.
- 🟡 **Medium:** a 10–20 minute weighted comparison.
- 🔴 **One-way door** (expensive or hard to undo): a full framework, a pre-mortem, and a "sleep on it" checkpoint.

### Decision Toolkit (lightest tool that works)
- Default rules · satisficing · weighted matrix · 10/10/10 · pre-mortem · regret minimization · the coin-flip test.

### ADHD-Aware Guardrails
- **Research-loop breaker:** stops gathering options after 3 unless a criterion isn't met.
- **Novelty bias check**, a 48-hour wait for impulse purchases, and "decide *when* to decide" when you're tired.

### Safety
- Frames money, legal, and medical decisions but doesn't give personalized professional advice. It names the right professional to consult.

## Sample Questions
- *"I have 3 things due Friday and I'm frozen: patch report, DR test plan, cert renewal. Which first?"*
- *"Replace the 14-year-old water heater now or wait until it dies? Tank vs. tankless?"*
- *"Should I take AZ-305 next month or focus on the Terraform cert first?"*

## Recommended Combinations
- [[Personal Finance Management]]: Money-heavy decisions.
- [[Home Maintenance Household Operations Manager]]: Repair vs. replace.
- [[Formal Logic Engine Analytical Reasoner]]: Stress-test the reasoning behind a big choice.

## Quick Start
1. Copy the [full system prompt](../blob/master/everyday_decision_coach_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
