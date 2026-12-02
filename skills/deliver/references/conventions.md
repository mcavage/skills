# Conventions

Rules that apply across skills and multi-stage workflows.

## Scratch and workflow artifacts
Keep intermediate artifacts out of tracked source trees (use `/tmp/` or a gitignored scratch directory such as `.scratch/`):
- **Never commit scratch files** (`query*.py`, `tmp_*`, throwaway scripts, one-off tests) in the repo root, `src/`, `scripts/`, or any source directory.
- For ordinary work, do not invent parallel state files; rely on the agent session and git.
- For long, multi-stage workflows (`deliver`, `gtm-launch`), write a compact `status.json` and stage artifacts to disk before advancing so resume reads disk rather than memory.

## Estimation
Estimate from observed comparable runs and the dependency path. Separate model, tool, integration, and review time. Human-to-agent conversion ratios are not evidence; report uncertainty rather than promising a fixed compression factor.

## Output formats
Preserve the project stack and requested output format. Choose new dependencies only for the actual artifact; do not introduce a UI framework for a CLI change.

## Terminal rendering
When printing structured summaries to a terminal, prefer bold-label lines or concise bullet lists if markdown tables would wrap poorly. Tables inside docs and files are fine.

## Docs travel with code
A change to a user-facing surface and the docs that describe it are ONE change, never two. When you add or rename a CLI verb/flag, config key, env var, default, public API, or skill trigger, update the corresponding docs (`--help`, README, `AGENTS.md`, frontmatter `description`) in the same commit. Grep the changed identifier across the doc set and reconcile every hit. Where a surface is enumerable, back it with an anti-drift test or generate docs from source of truth.

## Secrets
Never put secrets, tokens, or credentials in prompts, files, logs, or argv. Scope credentials narrowly and rely on host-side credential stores / proxy injection.
