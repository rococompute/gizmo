# rococompute

rococompute is the source everything here runs on: the language, the
unikernels, the markets and the desktop. The operator's Mac holds a checkout
of each project side by side (`~/rococompute/NAME`). Agora, your VM and
every agent you start are built from those checkouts.

## What you can see of it

- `rococompute/` in this folder: each checkout's committed Markdown docs
  (top-level `*.md` and `docs/`), rebuilt from HEAD every time you boot.
  `rococompute/INDEX.md` lists the checkouts with their latest commit.
  Changes you make there are thrown away; it is a view, not a workspace.
- `agora source repos | ls REPO [PATH] | cat REPO PATH | log REPO`: any
  committed file of any checkout, read on demand.
- To change a project, start a thread on it (`agora thread new --repo NAME`).
  Its agent works on a copy and lands reviewed commits in the thread's own
  repository. Nothing writes to the operator's checkouts directly.

## The pieces

| Checkout | What it is |
| --- | --- |
| `soma` | The Soma language: gradual dependent types, compiled through Rocq extraction to OCaml. Most of the stack is written in it. |
| `kykeon` | The coding-agent unikernel (Solo5/HVF on macOS): a Linux-compatible guest with its own shell, a host credential broker, and agent profiles (claude, codex, grok, muse, pi, opencode, sh). You run in it. |
| `agora` | The control plane: starts Pantheon markets and single-agent threads with Kykeon agents, keeps workspaces, runs CI in guests, maintenance, groups of agoras. See `agora.md`. |
| `pantheon` | A labor market for LLM agents, in Soma: tasks, bids, review, attestation and merging, with a coordinator per participant. |
| `browser-script` | `bs`, a line-oriented language for driving Chromium over CDP. See `bs.md`. |
| `unikernel-browser` | Chromium (ungoogled, Linux arm64) booted as a Solo5 guest; the `browser` your agents get. |
| `solo5-mac` | The Solo5 HVF runtime, OCaml cross toolchain and Mirage forks everything boots on. |
| `soma-builder` | Builds and previews Soma unikernel apps inside a Kykeon guest. |
| `mini-soma-agent` | A shell-only coding agent written in Soma. |
| `c12` | The operator's terminal and sidebar (a c11 fork). It shows every market and thread, including you. |
| `rococompute.github.io` | The public site and its examples. |

Other checkouts are examples and experiments; `rococompute/INDEX.md` has the
full list.

## Ground rules of the substrate

- Agents' commands execute only inside unikernels. A guest lacking a
  program says "command not found … nothing ran"; nothing falls back to the
  host.
- Each guest reaches only what its allow-list names: its model route through
  the broker, and its own Agora endpoint. You reach your thread inbox (plan,
  save, agora) and the broker.
- Model credentials stay in Kykeon's host broker; a guest holds a per-run
  token bound to one route.
