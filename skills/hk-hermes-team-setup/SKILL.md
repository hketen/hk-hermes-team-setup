---
name: hk-hermes-team-setup
description: "Use when setting up an agent project. Interview, build."
license: MIT
---

# hk-hermes-team-setup: set up a Hermes agent project (1 to N agents)

Reply in the language of the conversation. Default to English when it is unclear. Write project files (`AGENTS.md`, `SOUL.md`, card bodies) in that language too, unless the project already uses another one.

Order: **ask → show the plan → get approval → build → test with a real card → report.** Create nothing before approval.

For general Hermes questions load the `hermes-agent` skill. When a command fails, check `--help` instead of guessing.

## 0. Read the current state (without asking)

```bash
hermes profile list
hermes project list
hermes kanban boards list
hermes gateway status
hermes memory status
hermes config get gateway.multiplex_profiles
nproc; free -h; df -h /
```

Do not recreate what exists. If infrastructure is missing (model login, gateway, Telegram, shared memory), follow `references/machine-prerequisites.md`.

## 1. Interview

Ask with `clarify` (at most 5 questions per call; without `clarify`, send a numbered list). Do not ask what you already know.

1. Project name and goal? What is the first real task?
2. Is there a folder or repo, and where? If not, where should it be created?
3. How many agents, and what does each one do? Propose a set if the user is unsure.
4. Workflow: who works after whom, and which steps need the user's approval?
5. Where will tasks come from (Telegram, app, both), and how should completion be reported: a short notice (`notify`) or a summary written by the agent (`notify+wake`, costs extra tokens)?
6. Should shared memory (Hindsight) be used, and by which agents?
7. Any scheduled jobs?
8. Which external services or MCP servers does each agent need?

### Shape by size

| Agents | Shape |
|---|---|
| 1 | Profile + project folder + `AGENTS.md`. A board only if a task queue or notifications are wanted. |
| 2–4 | One board. The main agent opens cards; order is linked with `--parent`. |
| 5–10 | One board, clear role descriptions, a manager agent if needed. Cap concurrent work. |

Every extra agent costs tokens and handoff time. Add a separate role only when it needs different skills, permissions, a different model or an independent check; otherwise propose fewer agents.

Cap the number of cards running at once to fit the machine (2 on a 2-core server): `hermes config set kanban.max_in_progress 2`. It affects every board, so list it in the plan.

## 2. Plan and approval

Show in one message: agent table (name, role, model, skills, services), folder, board name, flow, approval points, notification mode, and every file or setting that will be created or changed. Wait for approval.

## 3. Build

### 3.1 Folder

Keep an `AGENTS.md` at the project root (goal, layout, rules, approval points, prohibitions) and a `HANDOFF.md` for ongoing work. Run `git init` for code projects. Never overwrite an existing file.

### 3.2 Agents

```bash
hermes profile create <name> --description "<one sentence: what it is good at>"
```

Use a lowercase name. The description is used to route work, so do not leave it empty. A new profile shares the main agent's model and logins by default; to change the model: `hermes -p <name> config set model.default <model>`.

`~/.hermes/profiles/<name>/SOUL.md`:

```markdown
# <name>
**Role:** ...
**Job:** ... (what it does and does not do)
## Project
- Repo: <absolute path>. Read AGENTS.md and HANDOFF.md first.
## How you work
- Report briefly and honestly; never claim what you did not verify.
- Commit, push, delete, publish and anything leaving the machine need the user's approval.
- Never write secret values to the screen, logs or commits.
```

Role-specific methods go in that profile's `skills/` folder, not in SOUL.

### 3.3 Project and board

Bind both to the folder, or cards run in an empty scratch directory.

```bash
hermes kanban init
hermes kanban boards create <slug> --default-workdir <abs-path>
hermes project create "<Name>" <abs-path> --board <slug>
```

If the project or board already exists:

```bash
hermes project add-folder <project> <abs-path> --primary
hermes kanban boards set-default-workdir <slug> <abs-path>
hermes project bind-board --help
```

### 3.4 Services

```bash
hermes -p <name> mcp add <server> --url <url> --auth oauth
hermes -p <name> mcp login <server>
hermes -p <name> mcp list
```

The user enters tokens and passwords themselves (app settings or the profile's `.env`); never ask for them in chat. Add an MCP server only to the agent that needs it.

## 4. Giving work and handoffs

- Telegram cannot message another agent directly; `message_agent` exists only in the app's Bot Chat. A kanban card works from everywhere.
- A handoff is a linked card: the parent card's summary is passed to the child.
- A worker knows nothing about this conversation: put the goal, limits, prohibitions and expected output in the card body.
- Agents writing code in the same repo in parallel need `--workspace worktree` instead of `dir:`.

```bash
ID=$(hermes kanban --board <slug> create "<title>" --assignee <name> \
  --workspace dir:<abs-path> --max-runtime 30m --body "<task>" --json \
  | python3 -c 'import json,sys;print(json.load(sys.stdin)["id"])')
hermes kanban --board <slug> notify-subscribe $ID --platform telegram \
  --chat-id <TELEGRAM_HOME_CHANNEL> --delivery-mode <notify|notify+wake>
# next step:
hermes kanban --board <slug> create "<title>" --assignee <name2> --parent $ID --workspace dir:<abs-path> --body "..."
```

Add the notification subscription yourself for cards opened from the CLI. `notify` sends only the first 200 characters of the result; read the rest with `kanban show <id>` or by asking in chat.

For a `blocked` card: pass its question to the user, post the answer with `kanban comment`, then `kanban unblock`.

## 5. End-to-end check

1. Give each agent a small real card that changes no files (link two cards with `--parent` if the flow has an order).
2. `hermes kanban --board <slug> show <id>`: status `done`, correct workspace, meaningful summary.
3. `git status` in the repo: no unexpected changes.
4. If notifications are wanted, ask the user to confirm what arrived on their phone.
5. For agents with MCP servers, make one read-only call; "configured" does not mean "working".

## 6. Report

What was built, what was tested and its result, what was not tested, what the user must do, an example of giving work ("tell <agent> to ..."), and how to undo it (`hermes profile delete <name>`, archiving the board and project). Always confirm before deleting.
