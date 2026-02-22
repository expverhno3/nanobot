# nanobot Skills

This directory contains built-in skills that extend nanobot's capabilities.

## Skill Format

Each skill is a directory containing a `SKILL.md` file with:
- YAML frontmatter (name, description, metadata)
- Markdown instructions for the agent

## Attribution

These skills are adapted from [OpenClaw](https://github.com/openclaw/openclaw)'s skill system.
The skill format and metadata structure follow OpenClaw's conventions to maintain compatibility.

## Available Skills

| Skill | Description |
|-------|-------------|
| `github` | Interact with GitHub using the `gh` CLI |
| `weather` | Get weather info using wttr.in and Open-Meteo |
| `summarize` | Summarize URLs, files, and YouTube videos |
| `tmux` | Remote-control tmux sessions |
| `pinchtab` | Control a real browser via Pinchtab HTTP API |
| `clawhub` | Search and install skills from ClawHub registry |
| `skill-creator` | Create new skills |

## Pinchtab Intended Usage

Use the `pinchtab` skill when tasks require a real browser session and explicit page interactions.

- Navigate to websites and inspect page state via `/snapshot` or `/text`
- Perform deterministic actions via `/action` using refs from snapshots
- Extract content in token-efficient mode (`/text`, interactive compact snapshots)
- Verify outcomes after each action before continuing

Recommended prompt pattern:

```text
Use the pinchtab skill to open <url>, extract <target info>, and include verification from a follow-up snapshot/text check.
```

Setup and smoke-test flows are documented in `README.md` and `docs/pinchtab-smoke-test.md`.
