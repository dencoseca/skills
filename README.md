# Skills

Personal agent skills packaged for Codex and Claude Code. Each skill is an independently installable plugin under `plugins/`.

## Available skills

| Skill | Purpose |
| --- | --- |
| [`guided-tour`](plugins/guided-tour/skills/guided-tour/) | Walk through code changes one stop at a time, pausing for questions. |

## Install in Codex

```sh
codex plugin marketplace add dencoseca/skills
codex plugin add guided-tour@dencoseca-skills
```

Start a new Codex session, then invoke the skill with `$guided-tour:guided-tour` or ask for a guided tour naturally.

## Install in Claude Code

```sh
claude plugin marketplace add dencoseca/skills
claude plugin install guided-tour@dencoseca-skills
```

Run `/reload-plugins` if Claude Code asks you to reload. Invoke the skill with `/guided-tour:guided-tour` or ask for a guided tour naturally.

## Updating

After changes are pushed, refresh the marketplace and installed plugin on each machine.

Codex:

```sh
codex plugin marketplace upgrade dencoseca-skills
codex plugin remove guided-tour@dencoseca-skills
codex plugin add guided-tour@dencoseca-skills
```

Claude Code:

```sh
claude plugin marketplace update dencoseca-skills
claude plugin update guided-tour@dencoseca-skills
```

## Adding another skill

Add each skill as its own plugin at `plugins/<skill-name>/`, with the skill instructions at `plugins/<skill-name>/skills/<skill-name>/SKILL.md`. Register it in both marketplace catalogs:

- `.agents/plugins/marketplace.json` for Codex
- `.claude-plugin/marketplace.json` for Claude Code

Validate the repository with Claude Code before committing:

```sh
claude plugin validate .
```
