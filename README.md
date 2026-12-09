# TeamSync cluster skills

[繁體中文](README.zh-TW.md)

Agent skills for operating the [TeamSync on-prem kit](https://teamsync-cluster-docs.pages.dev). The skill `teamsync-cluster` lets an AI assistant (Claude Code, Codex or any agent that reads skill folders or `AGENTS.md`) install, upgrade, adopt, diagnose, back up and restore a TeamSync site, and settle its network, with the kit's own product commands. It routes each task to the command family that owns it, previews first, asks before anything that changes the site, and verifies afterwards. It never replaces the guides: the same pages, searchable in English and 繁體中文, are at https://teamsync-cluster-docs.pages.dev.

The copy inside your kit matches your kit version; this repository tracks the latest release.

Licence: MIT, see [LICENSE](LICENSE).

## Install

### Claude Code (plugin marketplace)

In a Claude Code session:

```text
/plugin marketplace add ShuChenAI/teamsync-cluster-skills
/plugin install teamsync-cluster@teamsync-skills
```

Or from a shell:

```bash
claude plugin marketplace add ShuChenAI/teamsync-cluster-skills
claude plugin install teamsync-cluster@teamsync-skills
```

Claude then loads the skill when you ask it to install, upgrade or diagnose a TeamSync kit. Update later with `claude plugin marketplace update teamsync-skills`.

### Codex, other agents and a manual copy

Clone the repository and copy the skill folder (`SKILL.md` and `references/`) into the folder your agent reads skills from, for example `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for agents that share that folder; check your agent's documentation for its own path.

```bash
git clone https://github.com/ShuChenAI/teamsync-cluster-skills.git
cp -R teamsync-cluster-skills/skills/teamsync-cluster ~/.agents/skills/
```

An agent that reads `AGENTS.md` can instead be opened in the clone: [AGENTS.md](AGENTS.md) points it to `skills/teamsync-cluster/SKILL.md`.

## What is in this repository

| Path | What it is |
|---|---|
| `.claude-plugin/marketplace.json`, `plugins/teamsync-cluster/` | The Claude Code plugin marketplace and its one plugin |
| `skills/teamsync-cluster/` | The same skill as a plain folder to copy |
| `AGENTS.md` | The pointer for agents that read `AGENTS.md` |
| `LICENSE` | The MIT licence |

The repository is generated from the kit documentation at each kit release and is never edited by hand. Links that leave the skill point to the pages of the public docs site. Every kit also carries this skill under `system/skills/teamsync-cluster/`, together with the guides and the command reference of that exact version; where they differ, the kit's copy wins.

## What the skill never does

It keeps secrets out of commands, logs and chat, never edits a site's configuration or state by hand, never deletes volumes or backups, previews before it changes, and stops to ask before a restore, an upgrade, a restart in business hours or any other change that interrupts users. Approvals, licence keys and push relay keys come from people.
