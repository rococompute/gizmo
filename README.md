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

C12 opens it like any thread: the plan on the left, gizmo's terminal on the
right (writable: type to chat). From a terminal, `agora thread attach gizmo`.
`agora thread stop gizmo` asks Pi to exit so the guest saves this folder
first. `agora thread teardown gizmo` (or closing it in C12) removes the
thread's runtime and frees the orchestrator lease, and the folder stays. Run
`scripts/start` again to bring gizmo back with everything it kept.

Environment: `AGORA` (default `../agora/agora`), `GIZMO_ID` (`gizmo`),
`KYKEON_PI_PROVIDER` (`chatgpt`, the host's Codex login through Kykeon's
broker) and `KYKEON_PI_MODEL`.

## What gizmo can do

Its guest has an `agora` command. The host runs each request from a fixed
list (`agora help` in the guest): read Agora's state and the rococompute
sources, create threads and markets, and start, stop, merge or tear down only
what gizmo itself created. Every command an agent runs still executes in its
own unikernel; the host runs Agora operations, never gizmo's commands.

Only one orchestrator exists per Agora group: the lease lives with the
group's coordinator (or an agora on its own), a group member can't hold one,
and an agora holding one can't join a group. See Agora's docs/GROUPS.md and
docs/THREADS.md.

## Layout

| Path | What it is |
| --- | --- |
| `INSTRUCTIONS.md`, `GOAL.md` | gizmo's standing instructions and purpose |
| `MEMORY.md` | what gizmo has learned; it rewrites this itself. Untracked: each operator's gizmo has its own, started from `MEMORY.template.md` |
| `rococompute.md`, `agora.md`, `bs.md` | notes on the substrate, Agora and BrowserScript |
| `skills/NAME/SKILL.md` | procedures gizmo wrote down (loaded at each start) |
| `prompts/NAME.md` | Pi prompt templates, available as `/NAME` |
| `rococompute/` | the checkouts' committed docs, rebuilt at each boot (ignored) |
| `sessions/` | Pi's session logs (ignored) |
| `PLAN.md` | the thread's plan, copied here by the host |
| `.conflicts/` | gizmo's copy of a file you changed here at the same time |

Limits are the guest workspace's: 4096 files, 8 MiB each, 48 MiB in all.
`.git` stays on the host; gizmo doesn't see it.
