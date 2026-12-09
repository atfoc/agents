---
name: manage-skills
description: Single entry point for the user's own skills: creating, editing, installing, removing or syncing them across their Claude homes. Use for any request about the user's skills, e.g. "make a skill for X" or "add generate-image to work".
argument-hint: [status | create | edit | install | uninstall | sync | import] [skill] [home]
---

# Manage skills across the agents repo and Claude homes

Act on what the user asked: `$ARGUMENTS`, or the request earlier in the conversation. If it is unclear which operation, skill or home is meant, ask and stop.

## Source of truth

- Repo: `/Users/pedjat/Documents/projects/agents` (REPO below).
- Skills: `REPO/claude/skills/<name>/`, one folder per skill, each with a `SKILL.md`.
- Create and edit skills **only** in REPO. Never edit a skill inside a Claude home — homes only receive copies.
- Remote: `origin`, branch `master`.

## Claude homes

| Home       | Path                   | Launched with     |
|------------|------------------------|-------------------|
| default    | `~/.claude`            | `claude`          |
| personal   | `~/.claude-personal`   | `claude-personal` |
| work       | `~/.claude-work`       | `claude-work`     |
| personal-2 | `~/.claude-personal-2` | —                 |

A home's skills live in `<home>/skills/<name>/`. If the user names a home not in this table, check the folder exists and has a `settings.json`, then offer to add it here (an edit to this skill, following the git rules).

Never read, write or delete these inside any home:
- `skills/synced/` — skills synced from claude.ai
- `skills/.trash/`

A skill folder in a home with no matching folder in REPO is **unmanaged**: list it in status, and touch it only when the user asks to `import` it.

## Git rules

1. Before any change: `git -C REPO status --porcelain`. If there are uncommitted changes you did not make, show them and ask before continuing. Then `git -C REPO pull --ff-only origin master`; if it fails, stop and report.
2. After any change in REPO: stage only the paths you changed, commit with a message like `<create|update|remove|import> <skill>: <what changed>`, and `git push origin master`.
3. Install into homes only after the push succeeds, so homes only ever receive what is on master.
4. Never force-push, rewrite history, or commit to another branch.

## Operations

### status
For every skill in REPO × every home, report `installed` (identical), `drifted` (per `diff -rq --exclude=__pycache__ --exclude=.DS_Store`), or `missing`. Then list each home's unmanaged skills. Print it as a table.

### create <name>
1. Name: lowercase letters, digits and hyphens, naming the action (`generate-image`, not `image-helper`). If `REPO/claude/skills/<name>/` exists, say so and stop.
2. Write `SKILL.md`. Frontmatter: `name` equal to the folder name; `description` saying what the skill does, then a `Use when …` sentence; `argument-hint` if it takes input; `disable-model-invocation: true` only for skills with side effects that should run solely on request. Body: a `#` heading, what the skill acts on and what to do if that is missing, direct numbered instructions, and a last line saying when it is finished. Put helpers in `scripts/`, bulky reference material in `references/`, and refer to them as `${CLAUDE_SKILL_DIR}/…`.
3. Show the draft to the user and revise until they approve it.
4. Commit and push.
5. Ask which homes to install it into, then run **install**.

### edit <name>
Change the skill in REPO, show the diff, commit and push, then re-copy it into every home where it is installed.

### install <skill…> into <home…>
For each pair:

```sh
rsync -a --delete --exclude __pycache__ --exclude .DS_Store REPO/claude/skills/<skill>/ <home>/skills/<skill>/
```

If the target already exists and has drifted, show the diff first and ask whether to overwrite it or `import` the home's changes first.

### uninstall <skill> from <home…>
Only for managed skills. Confirm, then `rm -rf <home>/skills/<skill>/`. The skill stays in REPO.

### sync
Re-copy every drifted managed skill in every home where it is installed. List what changed.

### import <skill> from <home>
Copy an unmanaged skill from a home into `REPO/claude/skills/<skill>/` (excluding `__pycache__` and `.DS_Store`), show it to the user, then commit and push. From then on it is managed.

## Finish

Print what changed — the repo commit and push, and each home touched — then stop.
