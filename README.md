# gizmo

Gizmo is the operator's orchestrator for rococompute: a Pi agent in a
Kykeon unikernel that you chat with, and that can create and run Agora
threads and markets, each with Kykeon agents of its own.

This folder is gizmo's home. The guest sees it as `/home/agent/work`, its
working directory and Pi's home. Agora keeps it: the files come in when the
VM boots and go back at every `save` and when the VM exits. Stopping gizmo,
restarting its VM, or closing it in C12's sidebar (teardown) never deletes
this folder. It is how gizmo remembers and improves itself between sessions.

## Start

```sh
scripts/start          # create the thread if needed, then start it
```

C12 opens Gizmo’s writable Pi terminal. Type the first message to begin.
Agora uses the goal supplied at creation (by default `GOAL.md`) as Pi’s system
prompt and appends `INSTRUCTIONS.md`. You can also attach from a terminal
with `agora thread attach gizmo`.
`agora thread stop gizmo` asks Pi to exit so the guest saves this folder
first. `agora thread teardown gizmo` (or closing it in C12) removes the
thread's runtime and frees the orchestrator lease, and the folder stays. Run
`scripts/start` again to bring gizmo back with everything it kept.

Environment: `AGORA` (default `../agora/agora`), `GIZMO_ID` (`gizmo`),
`KYKEON_PI_PROVIDER` (`chatgpt`, the host's Codex login through Kykeon's
broker) and `KYKEON_PI_MODEL`.

When running the Gizmo feature checkouts alongside the main repositories,
start from the rococompute directory with:

```sh
AGORA="$PWD/.agora-gizmo/agora" AGORA_HOME="$PWD/agora/.agora" \
KYKEON_DIR="$PWD/.kykeon-gizmo" KYKEON_BROKER_HOME="$PWD/kykeon/build" \
KYKEON_JJ=0 gizmo/scripts/start
```

## Custom chat clients

For a frontend that speaks Pi JSONL, start a stopped Gizmo using
`scripts/start --rpc` with the same environment as above. Connect with
`"$AGORA" thread rpc gizmo` using the same `AGORA_HOME`. C12 discovers the running RPC session in its Agora sidebar and opens a Gizmo chat
panel with the transcript, message composer, and Stop button. Reopening the
panel fetches the session history. An ordinary start opens the interactive terminal. Each VM runs one interface; changing it
requires a stop and start. See the Gizmo chat relay section in Agora’s
`docs/THREADS.md` for commands and reconnection behavior.

## What gizmo can do

Its guest has an `agora` command. The host runs each request from a fixed
list (`agora help` in the guest): read Agora's state and the rococompute
sources, create threads and markets, and start, stop, restart, merge or tear
down any run, gizmo itself included (`agora thread restart gizmo` reloads its
home in a fresh session). Every command an agent runs still executes in its
own unikernel; the host runs Agora operations, never gizmo's commands.

Each Agora registry can reserve one orchestrator per registered compute host.
Gizmo uses the local reservation by default. Give other orchestrator threads
distinct IDs, kept workspaces and explicit host IDs. Group membership preserves
these leases. See Agora's docs/GROUPS.md and docs/THREADS.md.

## Layout

| Path | What it is |
| --- | --- |
| `INSTRUCTIONS.md`, `GOAL.md` | gizmo's standing instructions and purpose |
| `MEMORY.md` | what gizmo has learned; it rewrites this itself. Untracked: each operator's gizmo has its own, started from `MEMORY.template.md` |
| `rococompute.md`, `agora.md`, `bs.md` | notes on the substrate, Agora and BrowserScript |
| `skills/NAME/SKILL.md` | procedures gizmo wrote down (loaded at each start) |
| `prompts/NAME.md` | Pi prompt templates, available as `/NAME` |
| `rococompute/` | the checkouts' working-tree docs, rebuilt at each boot (ignored) |
| `sessions/` | Pi's session logs (ignored) |
| `.conflicts/` | gizmo's copy of a file you changed here at the same time |

Limits are the guest workspace's: 4096 files, 8 MiB each, 48 MiB in all.
`.git` stays on the host; gizmo doesn't see it.
