# Skills

A public library of reusable agent skills (`skills/*/SKILL.md`) for
[Docker Sandboxes](https://github.com/docker/sandboxes),
[marsh](https://github.com/mcavage/marsh), Narwhal, Claude Code, Codex, and Pi.

## Install

```sh
sbx skills add mcavage/skills
```

Update anytime:

```sh
sbx skills update
```

To install only specific skills:

```sh
sbx skills add mcavage/skills --skill debug --skill code-review
```

## Local authoring & live updates

If you want agents (Claude, Codex, Pi, Hermes, OpenCode) to read and improve
these skills directly from your local Git checkout:

```sh
git clone https://github.com/mcavage/skills ~/dev/skills
~/dev/skills/scripts/link-skills.sh
```

`scripts/link-skills.sh` symlinks every skill under `skills/` into
`~/.agents/skills/` (pruning any stale links into this checkout). When `marsh`
runs with `skills-mirror` on (the default), edits mirror into the Docker
Sandboxes skills store within ~2 seconds with diff history and rollback.

To let marsh agents edit the repo directly during a session, add the checkout
to `~/.marsh/sbxenv.d/skills-dev.yaml`:

```yaml
schemaVersion: "1"
additionalWorkspaces:
  - path: /Users/you/dev/skills
```

## Validate

```sh
python3 scripts/check-skills.py
```
