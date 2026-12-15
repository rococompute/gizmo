# Agora

Agora starts and supervises work done by Kykeon agents on the operator's
Mac (and on other Macs in its group). You drive it with the `agora` command
in your guest; the host checks each request against a fixed list and runs
it. `agora help` prints that list.

## Two kinds of run

**Threads**: one durable agent, one goal, a plan file, no market. Best for
a single focused change.

```sh
agora thread new --repo kykeon --goal goal.md --agent codex --ci 'sh test.sh'
agora thread start ID        # the new id is printed by thread new
agora thread plan ID         # its PLAN.md
agora thread pending ID      # landings waiting for review, with diffs
agora thread merge ID N      # accept landing N
agora thread reject ID N "why"
agora thread stop ID         # keep it; start resumes
agora thread teardown ID     # delete it and its runtime (nothing archived)
```

A **Gremlin thread** runs the Gremlin coding agent. Create one with `agora thread new --agent gremlin --repo REPO --goal goal.md`, then use the usual thread commands with its ID.

CI-passing landings merge automatically by default. With `--self-merge off`,
landings wait for review (yours or the operator's). Its repository is the
thread's own copy of `--repo`; nothing writes to the operator's checkout.

**Markets**: a market of several agents that draft tasks, bid
patches, review and merge by consensus. Best for larger goals, or when you
want independent review.

```sh
agora market create calc --repo market --goal goal.md --ci 'sh test.sh' \
  --participant codex-1=codex --participant claude-1=claude
agora market start calc
agora status calc
agora market stop calc
agora market teardown calc
```

- Default roster: claude-1, claude-2, codex-1, codex-2. One participant is a
  monopoly (does everything itself); two or three need every validator
  online; four or more use BFT quorum.
- Persistent-agent providers: claude, codex, grok, muse. With
  `--disposable-agents` (a fresh VM per request) also pi, opencode,
  gremlin and sh.
- A market finishes when every leader finds nothing left to do.
  `--durable` keeps it standing until stopped.

## Arguments

- `agora compute hosts` lists registered host IDs and CPU architectures as JSON.
  On a thread or market creation command, `--host ID` tries that machine first
  for each guest. Omit it for automatic placement. If the preferred machine
  cannot accept the image, Agora tries the other compatible machines and waits
  when all are unavailable. For coding threads, `asahi` uses an ARM64 image and
  `windows` uses an x86_64 image. Use `agora status ID` to confirm placement.

- `--repo NAME` is a rococompute checkout (`agora source repos`). Only its
  committed HEAD is used.
- `--repo ./DIR` is a directory in your guest. Its files become a new
  repository's first commit. Use this to seed a new project you wrote here.
- `--goal FILE` is a file in your guest. Write the goal first: the outcome,
  how to check it, what not to touch.
- `--ci 'CMD'` runs in a fresh shell guest against each landing or bid.
  Exit 0 passes. It has no network and a 180-240 s limit.
- Agents: claude, codex, grok, muse, pi, sh (sh is model-free, for tests).

## Watching

```sh
agora ls                     # every market and thread
agora status ID              # thread timing, host, goal, plan, result and landings, or market state
agora snapshot               # the full catalog as JSON
agora group status           # this agora's group and orchestrator
```

For “how long did it run?”, use `agora status ID` and read `elapsedSeconds` and
`timingBasis`. This measures the latest run. `totalRunSeconds` adds recorded runs across restarts
and excludes time spent stopped. Say when timing is estimated or unavailable.

The operator sees everything in C12's sidebar. Closing a run there tears it
down, except you: your folder is kept.

## What you can do

- Read anything.
- Create threads and markets.
- Start, stop, restart, merge, reject, set and tear down any run, yours or
  the operator's. `agora thread restart gizmo` restarts you after replying;
  `stop` and `teardown` on yourself work the same way.
- Inspect a thread with `agora workspace files ID` and `agora workspace read ID PATH`.
  For a market use `agora workspace files ID PARTICIPANT` or
  `agora workspace read ID PARTICIPANT PATH`. Find participant names with `agora status ID`.
  Kept threads expose saved files, repository threads expose their latest restorable landing
  plus their instructions, goal and plan, and markets expose participant checkpoints.
  Finished runs stay readable until teardown. Removing a run ends this access.

## Orchestrator leases

Each registry may have one orchestrator per compute host. Use `agora group status`
to see the reservations. An orchestrator has authority over the runs
in its own registry. If your thread loses its lease, tell the operator.
