# superpowers-ops (Antigravity plugin)

A development process on top of the superpowers plugin: TDD chosen by the kind of work without asking, reviews by size and risk, a re-review only after a Critical finding, the tests of what changed while working and the whole run once at the end, a quick lane for small edits, and a code-reviewer agent on `opus`. Adds a short summary of the rules to every session and reminds the rules right after a superpowers skill loads.

## Install

Workspace-scoped:
```bash
agy plugin install ./superpowers-ops
```
Copies this directory to `.agents/plugins/superpowers-ops/` in the current workspace.

Global:
```bash
agy plugin install --global ./superpowers-ops
```
Copies this directory to `~/.gemini/config/plugins/superpowers-ops/` instead.

## Workflows (UNVERIFIED)

The `workflows/*.md` directory convention is **not confirmed by official Antigravity documentation** as of 2026-08-17. If workflows aren't picked up automatically after install, paste their content manually via the editor's "+ Workspace" button.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/superpowers-ops
