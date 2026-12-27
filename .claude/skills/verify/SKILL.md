---
name: verify
description: Check a change of the wire.mn site before commit. Format, build, typecheck and tests, then run the site locally and look at the changed page in every language. Use before every commit, and when asked to run, start or see the site.
---

# Verify: wire-landing

This skill takes the place of a personal `/verify` in this repository, so its steps are all in part 1. Stop and fix when a step fails; never skip it. Only documents changed: check the links and stop.

## Never

- Call a live service with a real key.
- Read or print a value from a `.env` file. `local.sh` empties every name it finds there.
- Listen on anything but 127.0.0.1.
- Stop processes you did not start.

## 1. Code

These are the checks CI runs on the pull request. On a laptop run only what your change touches (see Commands in `CLAUDE.md`) and let CI do the complete ones; the change is verified when both are green.

Stop the app first (`local.sh stop`): build and `next dev` share `.next`.

```bash
pnpm install --frozen-lockfile --ignore-scripts
pnpm dlx prettier@3.9.6 --check .
pnpm build
pnpm typecheck
pnpm test          # every line of "Test Files" must pass too
```

## 2. Start

```bash
V=.claude/skills/verify/local.sh
$V start           # http://localhost:3174
$V loopback        # must end with "Only 127.0.0.1"
```

Port taken: `PORT=3184 $V start`, and the same variable on every later command. 

## 3. Look at your change

```bash
$V get / > /dev/null          # the status code goes to stderr
$V get /en > /dev/null
```

Open the page in a browser and check:

- All four languages: `/`, `/en`, `/zh`, `/ko`.
- A phone width of 390 px: nothing is cut, nothing scrolls sideways.
- Every link you added.
- `$V logs` and the browser console: no new error.

`/status` shows everything as down here: the script points it at nothing on purpose.

## 4. Stop, always

```bash
$V stop
```

A failed start and Ctrl-C stop everything by themselves. `git status` must show only your change.

## What this cannot check

Analytics, error reports, the live status. Say so in the report, next to what you ran and what you saw.
