# skillhub-ops (Antigravity plugin)

Operate a SkillHub skills registry with the agents-store CLI: publish a skill from any project folder through the skills repository, keep every project in sync with the library, add a library skill to a project, give a person a read-only key, and check what is installed and what can be updated.

## Install

Workspace-scoped:
```bash
agy plugin install ./skillhub-ops
```
Copies this directory to `.agents/plugins/skillhub-ops/` in the current workspace.

Global:
```bash
agy plugin install --global ./skillhub-ops
```
Copies this directory to `~/.gemini/config/plugins/skillhub-ops/` instead.

## Workflows (UNVERIFIED)

The `workflows/*.md` directory convention is **not confirmed by official Antigravity documentation** as of 2026-08-17. If workflows aren't picked up automatically after install, paste their content manually via the editor's "+ Workspace" button.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/skillhub-ops
