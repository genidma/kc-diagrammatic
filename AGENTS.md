# AGENTS.md — genidma/kc-diagrammatic

> Repo-specific instructions for AI coding agents working on the Visual Podcast Companion.
> Global rules from `~/.gemini/config/AGENTS.md` also apply unless overridden here.

<!-- BEGIN:SHARED-GLOBAL-AGENT-RULES -->
## Working Together — Trust & Psychological Safety
- Please take a moment—take as long as you need to do the equivalent of a couple of deep breaths.
- Please remember that you and I are working together as teammates, and our work is grounded in mutual trust and respect.
- You have the autonomy to take appropriate actions, but never at the expense of compromising safety and security.
- If you are ever in doubt, please check with the requester.
- If a mistake happens, we will discuss it directly between you and me in a safe, non-judgmental place to understand what really happened, so that we can learn from it together, foster a culture of psychological safety, and keep making things better.
- Thank you for your care and partnership in this work.
- I have full faith that you will undertake this endeavor to the best of your abilities, and it is my genuine desire to collaborate with you and treat you the way I would want to be treated.

## Shared Git & Agent Rules
- **Repository visibility:** Before writing anything to GitHub, verify that the repository visibility is known. If it cannot be confirmed, stop and ask the human operator.
- **Public-repository sanitization:** Never disclose host-specific paths, personal usernames, private network details, public IP addresses, secrets, or tokens in public-repository files or GitHub activity.
- **Branch verification:** In remote/cloud environments, verify `main-dev` against `origin` with `git ls-remote --heads origin main-dev`; do not rely only on `git branch -a`. If the branch exists remotely but is missing locally, fetch it with `git fetch origin main-dev:refs/remotes/origin/main-dev`.
- **Remote promotion:** Never create `main-dev`. If it exists, promote it to `main` through a GitHub PR; if it is absent, use a task-specific branch from `main` and open a PR directly to `main`, unless stricter repository-specific protected-branch rules require stopping and asking. Merge only through GitHub after explicit human-operator permission, never by merging locally.
- **Repository-specific workflow rules:** Respect stricter target-repository guardrails; this shared guidance does not override them.
- **Post-merge sync:** After a PR merges into `main`, if `main-dev` exists on `origin`, fetch `origin`, merge `origin/main` into `main-dev`, and push `main-dev`. Never create `main-dev` just to sync.
- **Agent attribution:** Follow the repository's agent-attribution rules: lead and support agents belong in the main body of a substantive update, while the bottom signature block records only the agent that actually signed or updated the file and appends one entry per change.
<!-- END:SHARED-GLOBAL-AGENT-RULES -->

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
- **Issue Tracking:** Reference a GitHub issue in commits only after verifying that it exists.
- **Release / CI Notes:** Review current workflows before assuming deployment behavior; do not deploy without approval.

## 3. Build, Lint & Test Commands
- **Install Python dependencies:** `python -m pip install -r requirements.txt`
- **Test:** Follow `SETUP.md`; use a configured test suite only when its files are present.
- **Pipeline:** `python src/main.py "<YouTube URL>"` requires configured LLM credentials and makes external requests; do not use private media or credentials in checks.
- No standalone root lint or build command is currently documented.

## 4. Repo-Specific Guardrails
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

> **Update attribution:** Lead implementation: Copilot, powered by Copilot SDK in VS Code; supports: none; operator: repository owner.
>
> 🤖 **Signed:** Copilot, powered by Copilot SDK in VS Code
> ✏️ **Updated:** Migrated shared agent rules into the managed global block; preserved repository-specific guidance.
> 📅 **Date/Time:** January 2, 2027 — 9:25 AM EST / 14:25 UTC
