# stack-deep-qa (Antigravity plugin)

Deep autonomous QA and security testing of an application: web, Android, APIs and security, iOS (simulator when a Mac is available, static otherwise), MCP servers, command-line and terminal programs, and Telegram bots (their offline layers, with Mini Apps). Derives user flows from the code and the live interface, runs them as a user would, tests security inside a human-written scope, and leaves plain regression tests behind. Heavy work runs in a remote session on a leased Docker host. Open-source engines; every action above observing is checked, rate-limited and logged by a stdlib guard.

## Install

Workspace-scoped:
```bash
agy plugin install ./stack-deep-qa
```
Copies this directory to `.agents/plugins/stack-deep-qa/` in the current workspace.

Global:
```bash
agy plugin install --global ./stack-deep-qa
```
Copies this directory to `~/.gemini/config/plugins/stack-deep-qa/` instead.

## Workflows (UNVERIFIED)

The `workflows/*.md` directory convention is **not confirmed by official Antigravity documentation** as of 2026-08-17. If workflows aren't picked up automatically after install, paste their content manually via the editor's "+ Workspace" button.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/stack-deep-qa
