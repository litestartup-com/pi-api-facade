# pi-sdk-180-2 — Pi SDK②: CHANGELOG + npm check 全绿 + PR (kanban-dev-1)

Date: 2026-12-12 · branch `task/pi-sdk-180-2-changelog` · card `pi-sdk-180-2` · module=pi-api · repo=dev/pi-api-facade

## What this card is

Record the 1.6.0 → 1.8.0 Pi SDK upgrade in `CHANGELOG.md` and re-prove the
`npm run check` gate, then open a draft PR. The dependency upgrade itself was
already landed by `pi-sdk-180-1` (commit `1c6e0bc`, merged into `main`); this
card is documentation + verification only — no code, no contract change, no tag.

## What I did

1. Read `AGENTS.md`, `GLOSSARY.md`, and the card acceptance (board `dac`).
2. Claimed `pi-sdk-180-2` on the board (base_seq 2198 → seq 2199).
3. Fetched `gitea/main` (was stale locally at `684afb6`; now `158b69a` which
   already contains the `1c6e0bc` 1.8.0 upgrade merged from pi-sdk-180-1).
   Updated local `main` to `gitea/main`, branched
   `task/pi-sdk-180-2-changelog` from it.
4. Added the `[Unreleased]` CHANGELOG entry documenting the exact-pin bump and
   the verification result.
5. Ran `npm run check` → green (details below).
6. Committed `CHANGELOG.md` (`2797ffb`), pushed, opened draft PR #3.

## Self-verification (acceptance)

1. **CHANGELOG records 1.6.0 → 1.8.0 + result** — `[Unreleased]` entry at the
   top of `CHANGELOG.md`: exact-pin bump `@earendil-works/pi-coding-agent`
   1.6.0 → 1.8.0, the `@earendil-works/*` set moving in lockstep (8 packages),
   transitive lockfile refresh, no facade version/tag/contract change, and the
   `npm run check` result (80 pass / 0 fail).
2. **`npm run check` fully green** — lint (eslint) + typecheck (`tsc --noEmit`)
   + `node --test`: **tests 80 / pass 80 / fail 0 / cancelled 0 / skipped 0 /
   todo 0**, duration ~34 s, exit code 0.
3. **No contract/tag change** — only `CHANGELOG.md` is modified (19 insertions).
   Branch off `main`, PR back into `main`, PR body carries the npm check output
   and the lockfile key diff. Draft via `WIP:` title prefix (Gitea 1.22 has no
   draft field).

## Key diff

- `CHANGELOG.md`: +19 lines (`[Unreleased]` section only).
- Lockfile (already landed in `1c6e0bc`, referenced for the PR body): 8
  `@earendil-works/pi-*` packages 1.6.0 → 1.8.0; transitive refresh —
  `@aws-sdk/*` (17 patch bumps), `@smithy/*` (5), `@babel/runtime` 7.29.14 →
  7.29.19, `@google/genai` 2.32.0 → 3.6.1, `bowser`, `cross-spawn`,
  `standardwebhooks`; nested `minimatch` 11.0.3 → 11.0.9; `@stablelib/base64`
  and `fast-sha256` dropped.

## Gotchas

- Local `main` was stale (did not yet have the pi-sdk-180-1 merge); a plain
  branch-off would have lost the 1.8.0 upgrade. Must `git fetch gitea main`
  first — the fetch needs `-c http.sslVerify=false` (self-signed internal cert).
- Gitea auth uses the stored credential helper (matches
  `~/.dac/credentials/gitea-token`); the token was never written to
  `.git/config`.

## Result

- Commit `2797ffb`; PR #3 (draft, `WIP:` prefix): https://gitea.ohdsh.com/dev/pi-api-facade/pulls/3
- Card moved to `testing` and linked to the PR (`task.move` + `task.link_ext`).
