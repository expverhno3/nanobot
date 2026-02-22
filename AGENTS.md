# `nanobot` Developer Guide

This document provides an overview of nanobot's architecture and main components to help developers get started quickly.

## Project Overview

nanobot is an ultra-lightweight personal AI assistant. It connects to various chat platforms and uses LLMs to process messages and execute tasks.

## Architecture

```
┌─────────────┐     ┌─────────┐     ┌──────────────┐     ┌─────────────┐
│  Channels   │────▶│  Bus    │────▶│  Agent Loop  │────▶│  Providers  │
│ (Telegram,  │     │ (Queue) │     │  (Core)      │     │ (LLMs)      │
│  Discord,   │     │         │     │              │     │             │
│  WhatsApp,  │◀────│         │◀────│              │◀────│             │
│  Feishu...) │     │         │     │              │     │             │
└─────────────┘     └─────────┘     └──────────────┘     └─────────────┘
       │                                   │
       │                   ┌───────────────┴───────────────┐
       │                   │                               │
       ▼                   ▼                               ▼
┌─────────────┐     ┌─────────────┐              ┌─────────────┐
│  Cron       │     │  Heartbeat  │              │  Session    │
│  (Scheduled │     │  (Periodic  │              │  (Context   │
│   Tasks)    │     │   Wake-up)  │              │   Mgmt)     │
└─────────────┘     └─────────────┘              └─────────────┘
```

## Main Components

### 1. Agent (`nanobot/agent/`)

The core processing engine that handles message processing, tool execution, and LLM interactions.

| File | Purpose |
|------|---------|
| `loop.py` | Main agent loop - receives messages, builds context, calls LLM, executes tools |
| `context.py` | Builds prompts from history, memory, skills |
| `memory.py` | Two-layer memory: `MEMORY.md` (long-term facts) + `HISTORY.md` (searchable log) |
| `skills.py` | Loads agent skills from markdown files (SKILL.md) |
| `subagent.py` | Manages background task execution |

#### Tools (`nanobot/agent/tools/`)

Built-in tools the agent can use:

| Tool | Purpose |
|------|---------|
| `shell.py` | Execute shell commands (`ExecTool`) |
| `filesystem.py` | File operations: read, write, edit, list |
| `web.py` | Web search (`WebSearchTool`) and fetch (`WebFetchTool`) |
| `message.py` | Send messages to channels (`MessageTool`) |
| `spawn.py` | Spawn sub-agents (`SpawnTool`) |
| `cron.py` | Manage scheduled tasks (`CronTool`) |
| `mcp.py` | MCP server tools integration |
| `registry.py` | Tool registration and discovery |
| `base.py` | Base tool interface |

### 2. Channels (`nanobot/channels/`)

Chat platform integrations. Each channel implements `BaseChannel`.

| Channel | File | Protocol |
|---------|------|----------|
| Telegram | `telegram.py` | Bot API (HTTP) |
| Discord | `discord.py` | Gateway (WebSocket) |
| WhatsApp | `whatsapp.py` | WebSocket bridge |
| Feishu | `feishu.py` | WebSocket (Long Connection) |
| DingTalk | `dingtalk.py` | Stream Mode |
| Slack | `slack.py` | Socket Mode |
| Email | `email.py` | IMAP/SMTP |
| QQ | `qq.py` | WebSocket (botpy) |
| Mochat | `mochat.py` | Socket.IO |

#### Creating a New Channel

1. Subclass `BaseChannel` in `nanobot/channels/base.py`
2. Implement `start()`, `stop()`, `send()` methods
3. Add config schema in `nanobot/config/schema.py`
4. Register in channel manager

### 3. Providers (`nanobot/providers/`)

LLM provider integrations. Uses LiteLLM for unified interface.

| File | Purpose |
|------|---------|
| `base.py` | `LLMProvider` base interface |
| `registry.py` | `ProviderSpec` registry - single source of truth for provider metadata |
| `litellm_provider.py` | LiteLLM-based provider |
| `custom_provider.py` | Direct OpenAI-compatible endpoint (bypasses LiteLLM) |
| `transcription.py` | Voice message transcription (Groq Whisper) |
| `openai_codex_provider.py` | OpenAI Codex (OAuth-based) |

#### Adding a New Provider

Only **2 steps** required:

1. Add `ProviderSpec` to `PROVIDERS` tuple in `providers/registry.py`:
```python
ProviderSpec(
    name="myprovider",
    keywords=("myprovider",),
    env_key="MYPROVIDER_API_KEY",
    display_name="My Provider",
    litellm_prefix="myprovider",
)
```

2. Add config field to `ProvidersConfig` in `config/schema.py`:
```python
class ProvidersConfig(BaseModel):
    myprovider: ProviderConfig = ProviderConfig()
```

### 4. Message Bus (`nanobot/bus/`)

Async message queue that decouples channels from the agent.

| File | Purpose |
|------|---------|
| `queue.py` | `MessageBus` - async queues for inbound/outbound messages |
| `events.py` | `InboundMessage`, `OutboundMessage` event types |

### 5. Cron (`nanobot/cron/`)

Scheduled task execution.

| File | Purpose |
|------|---------|
| `service.py` | `CronService` - manages scheduled jobs |
| `types.py` | `CronJob`, `CronSchedule`, `CronStore` types |

**Usage:**
```bash
nanobot cron add --name "daily" --message "Good morning!" --cron "0 9 * * *"
nanobot cron add --name "hourly" --message "Check status" --every 3600
```

### 6. Heartbeat (`nanobot/heartbeat/`)

Periodic agent wake-up to check for tasks.

| File | Purpose |
|------|---------|
| `service.py` | `HeartbeatService` - wakes agent on schedule to check `HEARTBEAT.md` |

### 7. Session (`nanobot/session/`)

Conversation session management.

| File | Purpose |
|------|---------|
| `manager.py` | `SessionManager`, `Session` - manages per-user conversation context |

### 8. Configuration (`nanobot/config/`)

| File | Purpose |
|------|---------|
| `schema.py` | Pydantic models for all config (channels, providers, agents) |
| `loader.py` | Config loading from `~/.nanobot/config.json` |

### 9. CLI (`nanobot/cli/`)

| File | Purpose |
|------|---------|
| `commands.py` | Typer-based CLI commands |

**Commands:**
```bash
nanobot onboard              # Initialize config & workspace
nanobot agent -m "Hello!"   # Chat with agent
nanobot gateway              # Start gateway (channel listener)
nanobot status               # Show status
nanobot cron add/list/remove/enable/run # Manage scheduled tasks
nanobot provider list/models/login       # Provider discovery and auth
nanobot channels login/status # Channel management
```

### 10. Skills (`nanobot/skills/`)

Bundled skills that teach the agent capabilities. Each skill is a directory with `SKILL.md`.

| Skill | Purpose |
|-------|---------|
| `github/` | GitHub operations |
| `summarize/` | Content summarization |
| `cron/` | Cron job management |
| `memory/` | Long-term memory organization and retrieval |
| `weather/` | Weather lookup via public APIs |
| `tmux/` | Remote-control tmux sessions |
| `clawhub/` | Search/install skills from ClawHub |
| `skill-creator/` | Create new skills |

**Skill Format (`SKILL.md`):**
```markdown
---
name: "Skill Name"
description: "What this skill does"
---

# Skill Name

Instructions for the agent...

## Tools

- tool_name: description
```

### 11. Bridge (`bridge/`)

Node.js WhatsApp bridge (WebSocket server).

| File | Purpose |
|------|---------|
| `src/server.ts` | WhatsApp WebSocket server |
| `src/whatsapp.ts` | WhatsApp client logic |

## Configuration File

Location: `~/.nanobot/config.json`

```json
{
  "providers": {
    "openrouter": { "apiKey": "sk-or-..." }
  },
  "agents": {
    "defaults": { "model": "anthropic/claude-opus-4-5" }
  },
  "channels": {
    "telegram": { "enabled": true, "token": "..." }
  },
  "tools": {
    "mcpServers": { ... }
  }
}
```

## Development

### Running Tests
```bash
pytest tests/
```

### Code Style
- Follow existing patterns in the codebase
- Use type hints
- Use loguru for logging

### Adding Features

1. **New Tool**: Add to `nanobot/agent/tools/` following the base interface
2. **New Channel**: Subclass `BaseChannel` in `nanobot/channels/`
3. **New Provider**: Add `ProviderSpec` to registry + config field
4. **New Skill**: Create `nanobot/skills/<name>/SKILL.md`

## Key Files Reference

| Path | Description |
|------|-------------|
| `nanobot/__main__.py` | Entry point |
| `nanobot/__init__.py` | Package init, version |
| `pyproject.toml` | Dependencies |
| `docker-compose.yml` | Docker deployment |
| `workspace/` | User workspace (created by `nanobot onboard`) |
