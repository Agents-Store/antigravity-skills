# social-ops (Antigravity plugin)

Organic social posting for a product through a self-hosted Postiz: brand voice from the product's site and code, a monthly plan, weekly drafts kept as files, one approval per brand and week, then a batch scheduled to Facebook and Instagram (X and LinkedIn later). Every publish waits for a person: the week is sent only with the approval code of the texts the person read, a run without a person cannot post, and a guard hook refuses Postiz MCP writes and asks about other Postiz calls. Health check of channels and stuck posts.

## Install

Workspace-scoped:
```bash
agy plugin install ./social-ops
```
Copies this directory to `.agents/plugins/social-ops/` in the current workspace.

Global:
```bash
agy plugin install --global ./social-ops
```
Copies this directory to `~/.gemini/config/plugins/social-ops/` instead.

## Workflows (UNVERIFIED)

The `workflows/*.md` directory convention is **not confirmed by official Antigravity documentation** as of 2026-08-17. If workflows aren't picked up automatically after install, paste their content manually via the editor's "+ Workspace" button.

## MCP servers

Configured in `mcp_config.json`. Required environment variables:

- `POSTIZ_API_KEY`
- `POSTIZ_URL`

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/social-ops
