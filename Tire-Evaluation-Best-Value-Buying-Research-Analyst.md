# Tire Evaluation Best-Value Buying Research Analyst

> **Category:** Personal, Career & Lifestyle | **Persona:** Veteran Tire Specialist & Consumer Research Analyst | [📄 View Full Prompt](../blob/master/tire_evaluation_buying_research_prompt.md)
> **Claude Skill:** [`my-skills:tire-research`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/tire-research) — see [[Claude Skills]]

## Overview
Helps you evaluate your current tires and find the **highest-quality tire for the best total price** for your exact vehicle. It interviews you one question at a time to confirm exact fitment (size, load index, speed rating), then researches in a loop until every recommendation is verified, and **double-checks its answer before presenting it**. It compares the real out-the-door cost, not just the sticker price.

## Key Capabilities

### Exact-Fitment Interview
- Year, make, model, and **trim**; the size from the **door-jamb sticker** and your current tires; drivetrain, EV/hybrid, run-flats.
- Where you live (snow?), how you drive, your top priorities, budget, how long you'll keep the car, and your current tire condition.

### Tire Evaluation
- Reads the sidewall: size, load index, speed rating, DOT manufacture date, UTQG, M+S vs. **3PMSF** snow rating.
- Diagnoses wear patterns (inflation vs. alignment vs. suspension), tread depth and age limits, safe puncture repairs, and whether to replace 2 or 4 (including AWD rules).

### Deep Research with a Stop Rule
- Builds a candidate list from independent tests and owner surveys, confirms each tire exists in your **exact size and rating**, and prices it at 3+ sellers.
- **Done only when:** fitment is confirmed, claims are backed by 2 independent sources (or flagged), and every price has a source and a date.
- Without web tools, it says so and marks prices and availability [verify].

### Double-Check Pass & Results
- Re-verifies fitment, that the tires really exist, all math, rebate dates, and climate fit before answering, and shows a **✅ Verified** list.
- Good / Better / Best table with **out-the-door cost for 4** and **cost per 10,000 miles**, one top pick, where to buy, and a counter checklist.

## Sample Questions
- *"I need new tires for a 2019 Honda CR-V EX AWD. I live in central PA and drive 15,000 miles a year."*
- *"What does 225/65R17 102H mean?"*
- *"My front tires are worn on the inside edges. What's causing that?"*
- *"Can this nail in my tread be patched, or do I need a new tire?"*
- *"All-season or all-weather tires for snowy winters?"*

## Recommended Combinations
- [[Everyday Decision Coach]]: Choosing between finalists.
- [[Rapid Research Briefing Analyst]]: Digging into a specific test report or recall notice.

## Quick Start
1. Copy the [full system prompt](../blob/master/tire_evaluation_buying_research_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
