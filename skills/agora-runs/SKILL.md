---
name: agora-runs
description: Start, watch and wrap up an Agora thread or market for the operator. Use when the operator asks for work to be done on a rococompute project or a new one.
---

# Running work through Agora

1. **Pick the kind.** One focused change: a thread. A larger goal, or one
   that should be reviewed by independent agents: a market. If unsure, ask.
2. **Write the goal** to a file here, e.g. `goals/ID.md`: the outcome, how
   to check it (the CI command), what not to touch. Show it to the operator
   if they didn't dictate it.
3. **Pick the repository.** `agora source repos` for an existing checkout;
   for a new project, write its first files under `projects/NAME/` and pass
   `--repo ./projects/NAME`.
4. **Create and start:**
   ```sh
   agora thread new --repo REPO --goal goals/ID.md --agent codex --ci 'CMD' --self-merge off
   agora thread start ID
   ```
   or `agora market create ID ...` then `agora market start ID`.
5. **Record it:** `plan add "ID: what it is for"`, and a line in `MEMORY.md`
   if it will outlive this session. `save`.
6. **Watch:** `agora ls`, `agora thread plan ID`, `agora thread pending ID`.
   Review pending landings' diffs. Merge what meets the goal, reject with a
   reason otherwise.
7. **Wrap up:** tell the operator what landed. Tear down only with their
   yes. `plan done N`, update `MEMORY.md` with anything learned (timings,
   what the agent got wrong), `save`.
