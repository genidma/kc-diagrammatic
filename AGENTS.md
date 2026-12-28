<!--
TEMPLATE USAGE (remove this comment block after copying):
1. Copy this file to the root of the target repository as uppercase `AGENTS.md`.
2. Replace all `<placeholders>` with repo-specific details and remove any sections that do not apply.
3. Do NOT duplicate rules that already live in global `~/.gemini/config/AGENTS.md` (from `genidma/dotfiles`).
4. Keep this file short and focused (Antigravity caps individual rule files at 24 KB and shares a 20k-token always-on rules budget).
-->

# AGENTS.md — `<owner>/<repo>`

> Repo-specific instructions for AI coding agents working in this repository.
> Global rules from `~/.gemini/config/AGENTS.md` also apply unless overridden here.

## 1. Repository Overview
- **Purpose:** `<one-line description of what this repo does>`
- **Primary Stack:** `<e.g., TypeScript / React / Vite / Python / Firebase>`
- **Key Paths:**
  - `<src/>` — `<application source>`
  - `<tests/>` — `<automated tests>`
  - `docs/forward_tasks.md` — single canonical priority task tracker (no duplicate root copy)
  - `docs/release_notes/` — draft and published release notes

## 2. Git & Branching Workflow
- **Branch Model:** `<Follows git-branching-workflow (main-dev -> user testing -> main) | Single-branch main (on exclusion list)>`
- **Issue Tracking:** `<Link commits to GitHub issues with #<issue-number> when verified>`
- **Release / CI Notes:** `<e.g., Pushing to main triggers GitHub Actions deploy — batch doc-only commits on main-dev>`

## 3. Build, Lint & Test Commands
Run these before committing or requesting user testing:
- **Install:** `<e.g., npm ci>`
- **Lint / Typecheck:** `<e.g., npm run lint && npm run typecheck>`
- **Test:** `<e.g., npm test>`
- **Build:** `<e.g., npm run build>`

## 4. Repo-Specific Guardrails
1. **Repository Visibility & Sanitization:** Run `gh repo view --json isPrivate,visibility` first; if it fails, stop and ask the requester. Never commit secrets/tokens. In public repos, sanitize local mount paths (`/vms_and_github/...`), personal usernames, and all private LAN or public IP addresses; never change a private repo to public.
2. **UI & Verification Grounding:** Match UI labels, headers, and routes verbatim against the source code when writing test steps.
3. **Destructive Actions:** Require explicit approval from `@genidma` before deleting branches, resetting history, or modifying infrastructure/deploy configs.
4. **Agent Attribution:** Follow global `.gemini/config/AGENTS.md` §8 — lead + sub-indented supports go in the main body on the update itself; the bottom signature block documents only who actually signed/updated the file (one agent, one update, one `🤖 **Signed:**` entry per change, no lead/support block repeated there); substitute real agents, never leave placeholders in applied docs.
5. **`<Custom Rule>`:** `<Add any domain-specific invariants, protected files, or deployment caveats here>`
