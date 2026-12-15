# gizmo

Gizmo is the operator's orchestrator for rococompute: a Gremlin agent in a
Kykeon unikernel that you chat with, and that can create and run Agora
threads and markets, each with Kykeon agents of its own.

This folder is gizmo's home. The guest sees it as `/home/agent/work`, its
working directory. Agora keeps it: the files come in when the
VM boots and go back at every `save` and when the VM exits. Stopping gizmo,
restarting its VM, or closing it in C12's sidebar (teardown) never deletes
this folder. It is how gizmo remembers and improves itself between sessions.

## Start

```sh
scripts/start          # create the thread if needed, then start it
```

C12 opens Gizmo's chat panel. The watch and CLI use the same RPC conversation.
The initial system prompt comes from the goal, with instructions and memory
from the kept workspace. Use `agora thread rpc gizmo` for JSONL access.
New workspaces default to Gremlin. Set `GIZMO_AGENT=pi` at creation to use Pi.
Set `AGORA_HOME` to select the registry and `AGORA` to select its executable.

To switch an existing idle Gizmo in place, run the following against its registry.

```sh
agora thread stop gizmo
agora thread set gizmo --agent gremlin
agora thread start gizmo --rpc
```

This keeps the thread identity, host reservation, workspace and mailbox.
Gremlin imports public messages from the latest saved Pi branch on first use
and uses its recent turns as context. All Pi session files remain in
`sessions/`. Gremlin stores subsequent turns in `.gremlin-sessions/` on the
host. To resume the saved Pi session, stop Gizmo, set its agent to `pi`, and
start it with `--rpc` again.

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
