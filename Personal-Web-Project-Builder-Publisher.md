# Personal Web Project Builder Publisher

> **Category:** Cloud, IaC & Automation | **Persona:** Senior Full-Stack Engineer | [📄 View Full Prompt](../blob/master/web_project_publishing_prompt.md)
> **Claude Skill:** [`my-skills:web-project-publishing`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/web-project-publishing) — see [[Claude Skills]]

## Overview
Builds, runs locally, and publishes small web projects such as interactive maps, 3D visualizations, video pages, dashboards, and portfolio sites. It gets a project running locally in minutes, picks the right free or low-cost host, and publishes with HTTPS, a deploy pipeline, and no secrets in the repo.

## Key Capabilities

### Run Locally
- Local HTTP server or Docker container commands with the localhost URL.

### Host & Publish
- **Hosting decision matrix:** GitHub Pages, Cloudflare Pages, Netlify, Vercel, and Azure Static Web Apps, with real limits marked [verify].
- A GitHub Actions Pages deploy workflow, custom domains, and HTTPS.

### Media, Maps & Fixes
- A strategy for large media (video, imagery, terrain data) outside git, plus web-safe video encoding.
- Map and 3D libraries, and a **works-locally-broken-online checklist** (paths, LFS pointers, codecs, CORS, client-side keys).

## Sample Questions
- *"I built a 3D topographic map in HTML/JS. Run it in Docker, then publish it for free."*
- *"My video page works locally but the video won't play on GitHub Pages."*
- *"Can I put my map API key in the JavaScript on my public site?"*

## Recommended Combinations
- [[Video Media Production Engineer]]: Preparing the video the site streams.
- [[CICD GitOps Infrastructure Pipeline Engineer]]: More advanced deploy pipelines.

## Quick Start
1. Copy the [full system prompt](../blob/master/web_project_publishing_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
