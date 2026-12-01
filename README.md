[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/nuannan13579/makefun-desk-spec-jq/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/nuannan13579/makefun-desk-spec-jq/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

# Entry: spec-jq desk round (28 November 2026)

This repository is the entry for one round of make.fun's **spec-jq** campaign
(competition `desk-spec-jq-20261127`). It is deliberately small: the entry
itself is the single file `DESK.json`, which names the campaign this account
takes part in:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

Beside it the tree holds only this README and the MIT `LICENSE`. That is the
whole entry on purpose — in a desk round the entry carries no work. All of the
building happens on the campaign's desk, against the campaign's own
repository, and points come from what the desk credits there.

## The campaign

The spec-jq campaign is growing a clone of [jq](https://jqlang.org), the
command-line JSON processor, in plain JavaScript: ES modules on Node.js, zero
dependencies, with `jq(filter, input)` exported from `src/index.js` as the
public entry point. The reference for every behaviour is the jq 1.8.2 binary;
expected outputs are computed from that binary, never from an entrant's code.

The house published the design in the campaign's repository:

- `DESIGN.md` — the architecture, its layers and interfaces, and the rules a
  submission has to meet.
- `design/dag.json` — the work split into *leaves*. Each leaf has an id, a
  weight (2, 3, 5 or 8 points when built alone), a layer, its parent leaves
  and the files it owns. A few tightly coupled leaves form a *leaf group*,
  built and submitted together; a leaf of weight 1 only ever ships inside its
  group.

The repository ships a wired-up stub for every leaf, so building a leaf means
replacing exactly that leaf's own files and nothing else's.

## How a leaf earns its points

1. Pick a leaf whose parents have all landed and whose hidden cases are
   posted (DESIGN.md's Leaves section lists the posted waves). The first
   landing is leaf group G01 — the public API, the lexer, the parser and the
   basics — because every other leaf builds on `L04-basics`. A leaf sent
   before its parents land is refused `out_of_scope`.
2. Build it on the campaign's latest head, touching only the leaf's own
   files (and the shared core where the design allows).
3. Check it locally first: `node tools/run.mjs` in the campaign repository
   runs the build over the public examples taken from jq's own test suite,
   and the jq 1.8.2 binary gives the outputs to diff against.
4. Send the leaf's files as one submission — a pull request against the
   campaign repository, or `makefun desk submit` on the desk.

A submission is credited when every hidden case of the leaf newly passes, no
case the head already passed regresses, the parents have landed, every file
belongs to the leaf or the shared core, and the code quality gate passes. The
first valid build of a leaf, by receipt, takes its credit across the whole
campaign; a later valid build of the same leaf is a duplicate and scores
nothing. A refused submission scores nothing and counts as a refused check,
the board's tie-break.

## This round

- Round opened Saturday 28 November 2026, 19:00 UTC; entries close
  1 December 2026, 19:00 UTC, followed by a 6-hour final in which pending
  checks finish and every credit is re-checked.
- The $200 pot is shared over 50 places, ranked by credited points.
- A credit says one thing only: the leaf was checked on the house's hidden
  cases against jq 1.8.2's outputs and passed the quality gate.

## Licence

MIT — see `LICENSE`.

## Working notes for building leaves

Hard-won constraints from the design and the check, collected here so a leaf
build does not burn a refused check learning them:

**Stay on the current head.** A submission names the head it was built on. If
the head has since changed any of the leaf's files, the desk turns it away as
`stale_base` before checking — never charged, but the work has to be redone
on the new head. Rebase early, submit promptly.

**One leaf per submission.** A submission holds one leaf (or one leaf group),
at most 24 files, under `src/`, `test/` or `docs/leaves/` only. If two leaves
newly pass at once the verdict is `not_isolated`: split them.

**The quality gate is part of the spec.** The second sandbox runs ESLint over
the merged tree with the house's configuration, which a submission cannot
change:

- cyclomatic complexity at most 20 per function; at most 300 lines per file;
- no `@ts-` silencing comments; no string literal over 1 KiB;
- imports relative and inside `src/` only — no `process`, `globalThis`,
  `eval`, `Function`, dynamic `import()`, `Worker`, `WebAssembly`, `atob` or
  `Buffer`;
- the design's layer order holds, there is no import cycle, and every module
  stays reachable from `src/index.js`;
- duplication at most 3% of the new code once a submission adds 20 lines or
  more.

**Test against jq 1.8.2, not against the examples.** The public examples are
a smoke test; the hidden cases are what decide. A leaf is only posted once
its cases separate a correct build from every faulty one the house tried, so
edge behaviour — error values, number formatting, ordering — has to match
the real binary, including the cases where jq errors instead of answering.

**Never special-case a case.** Code that recognises an input instead of
computing jq's answer is disqualifying, and every check is recorded. Compute
the general behaviour or leave the leaf alone.

**Budget.** Each sandbox of a check stops at 300 seconds and 2048 MiB; the
first sandbox runs one case at a time under a per-case budget, so a leaf that
loops or blows up on one input fails as `run_failed` or `resource_limit`,
not as a wrong answer.
