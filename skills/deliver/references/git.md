# Git and GitHub conventions

## Branch discipline
Never work directly on `main` or `master`. Branch from the default branch:

```bash
git checkout main && git pull
git checkout -b feature/<slug>
```

One commit per logical unit. Commit messages: imperative mood, present tense, under 72 characters ("Fix login redirect", not "Fixed"). Optional body explains *why*, not *what*.

Iron laws:
- **Never force-push** shared branches (`--force`, `--force-with-lease`).
- **Never rewrite shared history.** If a branch is shared, merge instead.
- **Rebase before PR.** If rebasing produces more than 3 conflicts or structural collisions, abort and surface it rather than guessing.
- Add generated artifacts and scratch dirs to `.gitignore`, never commit them.

## Worktree-First rule
Never `git checkout` in the main working directory for parallel work. Use worktrees:

```bash
git worktree add /tmp/feature-pr feature/<slug>
# work inside the worktree
git worktree remove /tmp/feature-pr
```

## GitHub operations
Use `gh` CLI (`gh issue`, `gh pr`, `gh search code`, `gh api`). When shipping, use the `ship` skill.
