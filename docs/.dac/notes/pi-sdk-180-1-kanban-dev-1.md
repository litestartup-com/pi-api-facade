# pi-sdk-180-1 — Pi SDK ①: dependency upgrade to 1.8.0 + lock (kanban-dev-1)

Date: 2026-12-12 · branch `task/pi-sdk-180-1-pi18` · card `pi-sdk-180-1` · module=pi-api · repo=dev/pi-api-facade

## What this card is

Upgrade `@earendil-works/pi-coding-agent` from the exact pin `1.6.0` to the exact pin `1.8.0`
and refresh `package-lock.json`. Scope is the repository upgrade only — no publish, no CHANGELOG,
no contract change (those belong to `pi-sdk-180-2`).

## What I did

- Branched `task/pi-sdk-180-1-pi18` from the latest `main` (`7eb67c2`).
- Edited `package.json`: `@earendil-works/pi-coding-agent` `1.6.0` → `1.8.0` (exact, no `^`/`~`).
- Ran `npm install` to refresh `package-lock.json` (workspace `.npm-cache`; the default
  `/data/.npm` cache is not writable under the sandbox).
- Committed as `chore(deps): upgrade @earendil-works/pi-coding-agent to 1.8.0` (`1c6e0bc`).

## Self-verification (acceptance)

1. `grep -n "pi-coding-agent" package.json` →
   `35:    "@earendil-works/pi-coding-agent": "1.8.0",` — exact pin, no range.
2. `package-lock.json` updated: top-level dependency `1.8.0` and resolved tarball
   `pi-coding-agent-1.8.0.tgz`.
3. `npm run check` → green: **80 tests, 80 pass, 0 fail** (lint + tsc --noEmit + node --test).

## Key diff

- `package.json`: single line change (`1.6.0` → `1.8.0`).
- `package-lock.json`: `pi-coding-agent` / `pi-agent-core` / `pi-ai` `1.6.0` → `1.8.0`;
  the remaining changes are transitive patch bumps only (aws-sdk, @babel/runtime, …).
  No facade version or contract change.

## Gotchas

- `NODE_ENV=production` is set in this container, so a bare `npm install` prunes devDependencies
  (`eslint: not found`). Reinstall with `--include=dev` before `npm run check`.
- npm cache: pass `--cache <workspace>/.npm-cache` (default `/data/.npm` is root-owned and EACCES here).
- Gitea push/PR: token passed inline (`https://kanban-dev-1:<token>@gitea.ohdsh.com/...`) and
  `unset` afterwards; never written to `.git/config` (verified 0 leaks).

## Result

- Commit `1c6e0bc`; PR #2 (draft, `WIP:` prefix): https://gitea.ohdsh.com/dev/pi-api-facade/pulls/2
- Card moved to `testing` and linked to the PR (`task.move` + `task.link_ext`).
