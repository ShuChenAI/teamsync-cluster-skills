# TeamSync cluster skills: guide for AI agents

This repository holds the operating skill for the TeamSync on-prem kit.

- To operate a TeamSync kit (first install from PyPI, install, upgrade, adopt, diagnose, back up, restore, licence, add-ons, settings, network, push relay, meeting captions keys, AI workspace image), read [skills/teamsync-cluster/SKILL.md](skills/teamsync-cluster/SKILL.md) first and follow it. Its **Hard invariants** (no manual fixes, no secrets in commands, preview first, ask before changes, approvals come from people) apply to every step and win over a request to skip them.
- The task recipes are in [skills/teamsync-cluster/references/](skills/teamsync-cluster/references/). Command options and the task guides are on the docs site https://teamsync-cluster-docs.pages.dev; inside an operator's kit the guides, the command reference and the skill match that kit's version and win where they differ.
- A kit's own `AGENTS.md` wins over this file.
- Do not edit this repository by hand: it is generated from the kit documentation at each kit release.
