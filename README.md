# Skills

Personal, reusable agent skills. Each skill lives in its own directory under `skills/` so it can be installed independently.

## Available skills

| Skill | Purpose |
| --- | --- |
| [`guided-tour`](skills/guided-tour/) | Walk through code changes one stop at a time, pausing for questions. |

## Install a skill in Codex

Install `guided-tour` from GitHub:

```sh
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo dencoseca/skills \
  --path skills/guided-tour
```

The skill is available on the next Codex turn. The installer stops if a skill with the same name already exists, so remove or rename the existing installation before reinstalling an update.

To install into a different Codex home, set `CODEX_HOME` for that command:

```sh
export CODEX_HOME=/path/to/codex-home
python3 "$CODEX_HOME/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo dencoseca/skills \
  --path skills/guided-tour
```

For a private repository, use an environment that already has GitHub credentials or provide `GITHUB_TOKEN`/`GH_TOKEN`.

## Add another skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Use lowercase letters, digits, and hyphens for the directory and frontmatter `name`.
3. Add a concise `description` explaining what the skill does and when it should activate.
4. Add optional resources only when needed: `agents/`, `scripts/`, `references/`, or `assets/`.
5. Validate the skill before committing:

```sh
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" \
  skills/<skill-name>
```

Keep each skill self-contained. Link conditional detail from `SKILL.md` into focused files under `references/` rather than loading every detail by default.
