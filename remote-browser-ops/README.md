# remote-browser-ops (Antigravity plugin)

A throwaway Chrome for an agent on a remote Linux server. A person signs in to it through a password-protected screen link (a quick tunnel), then the agent or a subagent drives the signed-in browser over CDP with short, predictable commands, and removes everything at the end. For consoles that only a person can sign in to: store consoles, cloud consoles, SaaS admin panels.

## Install

Workspace-scoped:
```bash
agy plugin install ./remote-browser-ops
```
Copies this directory to `.agents/plugins/remote-browser-ops/` in the current workspace.

Global:
```bash
agy plugin install --global ./remote-browser-ops
```
Copies this directory to `~/.gemini/config/plugins/remote-browser-ops/` instead.

## Workflows (UNVERIFIED)

The `workflows/*.md` directory convention is **not confirmed by official Antigravity documentation** as of 2026-08-17. If workflows aren't picked up automatically after install, paste their content manually via the editor's "+ Workspace" button.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/remote-browser-ops
