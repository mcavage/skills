---
name: skill-improve
description: Review recent agent sessions, git history, and skill friction to propose focused improvements to skills as pull requests. Use for "improve my skills", "review recent sessions for skill improvements", "audit skills", or daily skill maintenance.
---
# skill-improve

Continuously tighten and improve installed skills based on real usage evidence, never guesswork. Every change lands via a branch and PR (never push directly to `main`).

## Scope

Inspect the user's local skill repositories (for example `~/dev/skills` and any private skill repos symlinked into `~/.agents/skills/`) and recent agent activity from the last 24 hours (or requested window).

## What to look for

Gather real evidence from recent sessions, git commits, and skill files:
1. **Stale references & broken assumptions:** table/column names that errored in SQL, renamed CLI flags or subcommands, dead MCP tool names, broken relative links, or retired workflows.
2. **Trigger & routing misses:** tasks where the wrong skill loaded, no skill loaded when one should have, or two skills overlapped and competed for the same trigger.
3. **Repeated user corrections:** instructions the user had to repeat across sessions that belong in a skill's rules or gotchas section.
4. **Prompt bloat:** bloated descriptions, duplicated rules across skills, or rarely used detail that belongs in a `references/` file instead of `SKILL.md`.

## Rules

- **Evidence required:** every proposed edit must cite the concrete failure, correction, or drift it fixes. Do not invent churn or polish prose for the sake of opening a PR.
- **No-op is a good outcome:** if recent sessions surfaced zero actionable skill issues, report "no skill changes needed" and exit cleanly without creating a branch or PR.
- **Respect public vs private boundaries:** NEVER move internal company names, table schemas, credentials, URLs, or private tool references into a public skill repo (`~/dev/skills`). Internal findings go only to the private skill repo.
- **Small, focused PRs:** at most 1–3 high-signal fixes per run, grouped cleanly per repository. Keep diffs tight and readable.
- **Validate before opening a PR:**
  - Run the repo's own validator/test suite (e.g. `python3 scripts/check-skills.py` in `~/dev/skills`, `python3 -m unittest discover -s tests -v` in private skill repos).
  - Verify frontmatter `name` matches folder name and `description` is concise and accurate.
  - Scan the diff for secrets, personal data, or stale references.
- **PR-only delivery:** branch from `main`, commit with a clear message citing the evidence, push the branch, and open a PR with `gh pr create` (or report the ready local branch if the repo requires interactive commit signing). Never merge automatically and never push directly to `main`.

## Output

Summarize:
- Window and sources inspected.
- Findings (or "none").
- PR URLs opened (or local branch ready to sign/push) and validation results.
