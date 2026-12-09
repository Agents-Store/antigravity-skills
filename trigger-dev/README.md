# trigger-dev (Antigravity plugin)

Trigger.dev dev plugin for Agents Store. Comprehensive development knowledge for building background tasks, AI agent workflows, and durable execution on self-hosted Trigger.dev v4 (baseline server 4.4.4; newer features are marked with the server version they need) — SDK patterns, CLI recipes, deployment, 55-tool MCP reference (CLI 4.9), TRQL queries and dashboards, managed prompts, chat agents, dev-server control, realtime API, and troubleshooting.

## Install

Workspace-scoped:
```bash
agy plugin install ./trigger-dev
```
Copies this directory to `.agents/plugins/trigger-dev/` in the current workspace.

Global:
```bash
agy plugin install --global ./trigger-dev
```
Copies this directory to `~/.gemini/config/plugins/trigger-dev/` instead.

## Workflows (UNVERIFIED)

The `workflows/*.md` directory convention is **not confirmed by official Antigravity documentation** as of 2026-08-17. If workflows aren't picked up automatically after install, paste their content manually via the editor's "+ Workspace" button.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/trigger-dev
