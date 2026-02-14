---
name: ploop-session-loop
description: Operate the Ploop terminal-session runtime loop for active conversations. Use when a task involves Ploop inbox handling, polling for new user messages (`ploop start` or `ploop poll`), sending structured conversation updates (`ploop status`, optional `ploop step`, final `ploop send`), or recovering/restarting this local session loop. For first-time setup or re-auth, switch to INSTALLATION.md.
---

# Ploop Session Loop

Use this for a calm, fast chat experience.

Mental model:
- One terminal session = one device.
- One conversation = one thread.
- Status lives on the conversation (`thinking`, `running`, `done`, `error`).

## Setup Check

Read [`INSTALLATION.md`](./INSTALLATION.md) only if:
- CLI is missing
- session/auth is missing or expired
- API URL changed

Otherwise, stay in this runtime loop.

## Pick CLI Command

```bash
if command -v ploop >/dev/null 2>&1; then
  PLOOP="ploop"
else
  PLOOP="npx ploop@latest"
fi
```

## Runtime (Golden Path)

1. Start:

```bash
$PLOOP start --json
```

`start` creates a new discussion by default and begins polling.

2. For each new user message, send updates in this order:

```bash
$PLOOP status --conversation <conversation_id> --state thinking
$PLOOP step --conversation <conversation_id> --message "<optional milestone>"
$PLOOP send --conversation <conversation_id> --message "<final response>"
$PLOOP status --conversation <conversation_id> --state done
```

3. If work fails:

```bash
$PLOOP status --conversation <conversation_id> --state error
$PLOOP send --conversation <conversation_id> --message "I hit an issue while processing this. I can retry now."
```

## UX Rules

- Send `thinking` quickly when work is not instant.
- Use `step` only for meaningful progress.
- Keep the final message clear and concise.
- End every turn with terminal status: `done` or `error`.

## Reliability Rules

- Poll only (no streaming).
- Send atomic updates only: `status`, `step`, `message`.
- On auth/session failure: recover via [`INSTALLATION.md`](./INSTALLATION.md), then resume loop.
