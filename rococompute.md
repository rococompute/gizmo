# rococompute

rococompute is the source everything here runs on: the language, the
unikernels, the markets and the desktop. The operator's Mac holds a checkout
of each project side by side (`~/rococompute/NAME`). Agora, your VM and
every agent you start are built from those checkouts.

## What you can see of it

- `rococompute/` in this folder: each checkout's current Markdown docs
  (top-level `*.md` and `docs/`), refreshed from the working tree every time you boot.
  `rococompute/INDEX.md` lists the checkouts with their latest commit.
  Changes you make there are thrown away; it is a view, not a workspace.
- `agora source repos | ls REPO [PATH] | cat REPO PATH | log REPO`: any
  committed file of any checkout, read on demand.
- `agora source live-ls REPO [PATH]` and `agora source live-cat REPO PATH` read current
  working source on demand, including tracked edits and nonignored new source files.
  For Agora and Kykeon this view follows the checkouts serving Gizmo.
- To change a project, start a thread on it (`agora thread new --repo NAME`).
  Its agent works on a copy and lands reviewed commits in the thread's own
  repository. Nothing writes to the operator's checkouts directly.

## The pieces

| Checkout | What it is |
| --- | --- |
| `soma` | The Soma language: gradual dependent types, compiled through Rocq extraction to OCaml. Most of the stack is written in it. |
| `kykeon` | The coding-agent unikernel you run in. It has ARM64 and x86_64 guest images, a shell, and a host credential broker. The Windows runner uses x86_64 images under WSL2/KVM. Its coding-agent images include Claude Code, Codex, Grok, Muse, Pi, OpenCode, and Prime. |
| `agora` | The control plane: starts markets and single-agent threads with Kykeon agents, keeps workspaces, runs CI in guests, maintenance, groups of agoras. See `agora.md`. |
| `market` | A labor market for LLM agents, in Soma: tasks, bids, review, attestation and merging, with a coordinator per participant. |
| `browser-script` | `bs`, a line-oriented language for driving Chromium over CDP. See `bs.md`. |
| `unikernel-browser` | Ungoogled Chromium in a Solo5 guest on ARM64 or x86_64. Agora can provision it on the Windows runner. |
| `solo5-mac` | The Solo5 HVF runtime, OCaml cross toolchain and Mirage forks everything boots on. |
| `soma-sqlite` | Coordinator-hosted SQLite in a Soma guest. The orchestrator grants read-only or read-write access per thread or market. See `rococompute/soma-sqlite/README.md`. |
| `soma/builder` | Builds and previews Soma unikernel apps inside a Kykeon guest. Run `soma build-app PROJECT`. |
| `gremlin` | A shell-only coding agent written in Soma. |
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
