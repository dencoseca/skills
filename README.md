# Skills

Personal agent skills packaged together as one plugin for Codex and Claude Code. Install the plugin once to get every skill in this repository.

## Available skills

| Skill | Purpose |
| --- | --- |
| [`address-pr-comments`](plugins/dencoseca-skills/skills/address-pr-comments/) | Work through PR review feedback one thread at a time, with approval before edits and replies. |
| [`guided-tour`](plugins/dencoseca-skills/skills/guided-tour/) | Walk through code changes one stop at a time, pausing for questions. |

## Install in Codex

```sh
codex plugin marketplace add dencoseca/skills
codex plugin add dencoseca-skills@dencoseca-skills
```

Start a new Codex session, then invoke the skill with `$dencoseca-skills:guided-tour` or ask for a guided tour naturally.

## Install in Claude Code

```sh
claude plugin marketplace add dencoseca/skills
claude plugin install dencoseca-skills@dencoseca-skills
```

Run `/reload-plugins` if Claude Code asks you to reload. Invoke the skill with `/dencoseca-skills:guided-tour` or ask for a guided tour naturally.

## Updating

After changes are pushed, refresh the marketplace and installed plugin on each machine.

Codex:

```sh
codex plugin marketplace upgrade dencoseca-skills
codex plugin remove dencoseca-skills@dencoseca-skills
codex plugin add dencoseca-skills@dencoseca-skills
```

Claude Code:

```sh
claude plugin marketplace update dencoseca-skills
claude plugin update dencoseca-skills@dencoseca-skills
```

## Adding another skill

Add each new skill under the existing plugin:

```text
plugins/dencoseca-skills/skills/<skill-name>/SKILL.md
```

There is no new marketplace entry or installation command to add. Once the repository is updated and the `dencoseca-skills` plugin is refreshed, the new skill is included automatically.

Validate the repository with Claude Code before committing:

```sh
claude plugin validate .
```
