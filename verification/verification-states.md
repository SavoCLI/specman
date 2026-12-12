# Report verification states honestly — Passed means evidence

Load when: summarising progress, claiming work is done, or answering
"how far along are we?".

## Rule

A criterion is only as verified as its latest tagged-test evidence:
`passed` requires associated tests that ran and all passed in the latest
run. Everything else is named for what it is. Report states as-is, per
criterion ID, from `get_report` / `get_requirement_status` — never from
memory or from "the build passed".

## The states

| State | Meaning | Your move |
| --- | --- | --- |
| `passed` | Tagged tests ran; all passed (latest run) | nothing — evidence exists |
| `failed` | ≥1 tagged test failed (latest run) | fix product or test; see regressions guide |
| `notCovered` | No tagged tests exist | write/tag tests, or flag the gap |
| `notRun` | Tagged tests exist, no result in latest run | run `run_tests` |
| `blocked` | Verification couldn't complete (build fail, harness error, zero-test run) | fix the blockage first; never report as progress |
| `manual` | Flagged for human verification, unconfirmed | ask the human; only they confirm |

Rollup: a requirement takes its worst criterion state
(failed > blocked > notCovered > notRun > manual > passed — manual-mode
requirements roll up from their confirmation instead).

## Why it costs you

Conflating "implemented", "tested somewhere", and "verified" is how specs
rot into fiction. Two numbers must never be merged: **coverage** (% of
requirements with any tagged test) and **verification progress** (% passed).
A run that executed zero tests is `blocked`, not green — Specman treats an
unexecuted test as evidence of nothing, and so must you.

## Boundaries

- `manual` confirmation is a human attestation recorded in the editor.
  Agents must not confirm it, trace it to a test run, or upgrade it to
  `passed` in prose. Ask, record their answer via the human, move on.
- A passing run is evidence at that spec revision, not a guarantee.
  Say "verified against revision N", not "correct".

## Check before merging

- Every "done" claim names criterion IDs in `passed` state from a run
  *after* your last change.
- Uncovered/failed/blocked items are listed by ID, not averaged away.
- Coverage % and verified % are reported as two different numbers.
