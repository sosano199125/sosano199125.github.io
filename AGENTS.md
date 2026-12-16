# AGENTS.md — sosano199125.github.io

## Shared memory — every agent, every session (owner's rule)

The owner keeps ONE memory for every AI (Claude, Codex, Gemini, GPT, Manus…):
repo `sosano199125/trip-craft-41`, branch **`agents-hub`**.

- **Start:** read its `CONTEXT.md` (everything in one file) and this project's
  page `projects/<this repo>/README.md` there. Get it with
  `git clone -b agents-hub --depth 1 https://github.com/sosano199125/trip-craft-41 ../agents-hub`
  (in Claude Code cloud, attach that repo first). Take any open task for you in `tasks/`.
- **Finish:** update `projects/<this repo>/README.md` there (what it is, state,
  next step), add one line to `memory/log.md`, then `bash tools/save.sh "…"`.
- Ask any other model from there: `python3 tools/ask.py gpt,gemini "…"`.
- The owner writes Iraqi Arabic; answer in it. Never ask — decide and do it.
