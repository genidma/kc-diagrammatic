# AGENTS.md — genidma/kc-diagrammatic

> Repo-specific instructions for AI coding agents working on the Visual Podcast Companion.
> Global rules from `~/.gemini/config/AGENTS.md` also apply unless overridden here.

## Working Together — Trust & Psychological Safety
- Please take a moment—take as long as you need to do the equivalent of a couple of deep breaths.
- Please remember that you and I are working together as teammates, and our work is grounded in mutual trust and respect.
- You have the autonomy to take appropriate actions, but never at the expense of compromising safety and security.
- If you are ever in doubt, please check with the requester.
- If a mistake happens, we will discuss it directly between you and me in a safe, non-judgmental place to understand what really happened, so that we can learn from it together, foster a culture of psychological safety, and keep making things better.
- Thank you for your care and partnership in this work.
- I have full faith that you will undertake this endeavor to the best of your abilities, and it is my genuine desire to collaborate with you and treat you the way I would want to be treated.

## 1. Repository Overview
- **Purpose:** Turn podcast transcripts into visual, timestamped learning companions with diagrams and summaries.
- **Primary Stack:** Python, Jinja2, Gemini via OpenRouter, and a Next.js web frontend.
- **Key Paths:**
  - `src/` — transcript processing, segmentation, and rendering pipeline
  - `web/` — Next.js frontend and API route
  - `templates/` — HTML and SVG templates
  - `data/` — generated transcript and segment data; review before committing

## 2. Git & Branching Workflow
- **Branch Model:** Only `main` currently exists; do not create `main-dev` for this workflow.
- **Remote/Cloud Agent Promotion:** Without local GPG/SSH signing keys, never create `main-dev`; if it exists, PR from it to `main`; if absent, use a task branch from `main` and PR directly to `main`. Merge through GitHub only after `@genidma`'s explicit permission; never merge locally.
  - **Update attribution:**
    - lead implementation:
        - Copilot, powered by Copilot SDK in VS Code
    - supports:
        - None
    - 🤝 **Operator:** @genidma
- **Issue Tracking:** Reference a GitHub issue in commits only after verifying that it exists.
- **Release / CI Notes:** Review current workflows before assuming deployment behavior; do not deploy without approval.

## 3. Build, Lint & Test Commands
- **Install Python dependencies:** `python -m pip install -r requirements.txt`
- **Test:** Follow `SETUP.md`; use a configured test suite only when its files are present.
- **Pipeline:** `python src/main.py "<YouTube URL>"` requires configured LLM credentials and makes external requests; do not use private media or credentials in checks.
- No standalone root lint or build command is currently documented.

## 4. Repo-Specific Guardrails
1. **Repository Visibility & Sanitization:** Verify visibility before GitHub writes. Because this repository is public, never add host-specific paths, personal usernames, private/public IP addresses, or credentials to tracked content. Never commit secrets, API keys, or tokens in any repo.
2. **Transcript & Credential Privacy:** Treat transcripts and generated summaries as potentially sensitive; review them before committing. Keep API credentials in an untracked local `.env` file and use placeholders in `.env.example`.
3. **Pipeline Integrity:** Keep transcript extraction, segmentation, templating, and rendering boundaries intact; preserve the archive prototype as a design reference.
4. **UI & Verification Grounding:** Match UI labels, headers, and routes to the source before writing test steps.
5. **Destructive Actions:** Require explicit approval from `@genidma` before deleting branches, resetting history, or changing deployment configuration.
6. **Agent Attribution:** Follow global `.gemini/config/AGENTS.md` §8; use real attribution for each update and append signatures rather than replacing earlier entries.

> **Update attribution:** Lead implementation: Copilot, powered by Copilot SDK in VS Code; supports: none; operator: @genidma.
>
> 🤖 **Signed:** Copilot, powered by Copilot SDK in VS Code
> ✏️ **Updated:** Replaced copied template placeholders and the host-specific path example with repo-specific, public-safe guidance while preserving the original guardrail topics.
> 📅 **Date/Time:** December 28, 2026 — 11:06 AM EST / 16:06 UTC

> 🤖 **Signed:** Copilot, powered by Copilot SDK in VS Code
> ✏️ **Updated:** Added remote/cloud PR promotion guidance without creating `main-dev`; GitHub merges require explicit requester permission.
> 📅 **Date/Time:** January 1, 2027 — 6:19 AM EST / 11:19 UTC
