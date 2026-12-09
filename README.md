# agents

A personal collection of [Claude Code](https://claude.com/claude-code) **skills**, kept in one
place and copied into each Claude config home.

## Layout

```
claude/
  skills/        Skills (one directory each, with a SKILL.md)
  agents/        Subagent definitions (one .md file each)
.claude/skills/  Skills for working on this repo itself
```

This repo is the source of truth. Skills are created and edited here, committed and pushed to
`master`, and then copied into Claude homes (`~/.claude`, `~/.claude-personal`, `~/.claude-work`,
…) with the `manage-skills` skill.

## Skills

A skill is a set of instructions (and sometimes bundled scripts) the agent loads when a task
matches it. You can also invoke one directly, e.g. `/manage-skills` in Claude Code.

| Skill | What it does |
| --- | --- |
| `manage-skills` | Creates and edits skills in this repo, commits and pushes them to `master`, and installs, removes or syncs them across your Claude homes. |
| `with-docs` | Completes a task by first resolving every convention, format and procedure it needs from the docs collections, and reports anything the docs could not answer. |
| `generate-image` | Generates images from a text description via OpenRouter, optionally from reference images or with a transparent background. Needs `OPENROUTER_API_KEY`. |
| `manage-local-tasks` | Tasks as markdown files in a local folder: create, list, block, tag, complete, read. |
| `manage-linear-tasks` | Tasks as Linear issues and sub-issues, plus attached documents and file uploads. Needs `LINEAR_API_KEY`. |
| `manage-asana-tasks` | Tasks as Asana tasks and subtasks, plus attached markdown documents. Needs `ASANA_ACCESS_TOKEN`. |

## Working on this repo

`.claude/skills/` holds skills for maintaining this repo. They are not installed anywhere.

| Skill | What it does |
| --- | --- |
| `create-agent` | Writes a new subagent under `claude/agents/`. |
