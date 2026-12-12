# Treat regressions and blocked runs as first-class findings

Load when: a run fails, blocks, or differs from the previous run.

## Rule

A **regression** is a target that was `passed` in the previous run and
`failed` in the latest — by ID, from the report. Failed→failed is a
standing failure, not a regression. Blocked is neither: verification
didn't complete, so nothing about correctness can be claimed either way.

## Why it costs you

"Tests are failing" hides whether you broke something or inherited it.
The run history (every run stored with the spec revisions it ran against)
exists precisely to answer "since when, and what changed". Skipping that
check makes agents re-fix standing failures as if they were new, or ship
real regressions as background noise.

## What to use instead

1. `get_report` — regressions are listed with previous/current run IDs.
2. `get_run` on both runs — compare outcomes, failure messages, blocked
   projects, and `specRevisions` before touching code.
3. `ai_explain_failures` — a grounded explanation (product bug vs test bug
   vs environment) to triage faster; verify its claims against the run
   records, don't just relay them.
4. Fix, then `run_tests` again. A regression is closed only when the
   target returns to `passed` in a *later* run.

Blocked runs: read the blocked project's error first (build failure is
the usual culprit — a run with zero executed tests is blocked by design).
Fix the harness/build, re-run. Never downgrade `blocked` to `notRun` or
"probably fine" in prose.

## Boundaries

- Spec edits between runs matter: evidence is pinned to the revision it
  ran against. If criteria changed, yesterday's pass proves yesterday's
  spec — re-run before claiming today's.
- Flaky-looking pass/fail flips still need a root cause; "re-run until
  green" manufactures evidence. Note flakiness explicitly if you find it.

## Check before merging

- Regressions named by ID with both run IDs, or explicitly "none".
- Blocked projects named with their error, or explicitly "none blocked".
- Closing claim cites the later run where the target passed again.
