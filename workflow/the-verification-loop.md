# The verification loop: building to a spec with Specman

Load when: the user says "use specman" (or the project has `.specman/`)
and asks you to build, extend, or fix something.

## Rule

Work in this order and show your working at each step: read state →
amend spec → implement → tag tests → run → report evidence. The spec
changes are part of the deliverable, reviewed like code.

## The loop

1. **Read first.** `specman_get_report` + `specman_list_uncovered`.
   Note `projectRules` from `get_specification` — they bind your choices
   (runtime, libraries, skills: load those Savo skills too when relevant).
2. **Amend before coding.** New behaviour gets a requirement + criteria
   (`add_requirement` / `add_criteria`) under the right module/group;
   changed behaviour updates the existing criterion (IDs stay stable).
   Present the amendment plan to the user when it is more than trivial.
3. **Implement.** Smallest change that satisfies the criteria. If
   implementation teaches you the spec was wrong, amend the spec in the
   same change — don't leave code and spec describing different systems.
4. **Tag tests.** One `[SpecificationTest("<criterion-id>")]` per test
   (see `amending/tagging-tests.md`). Use `generate_test_stubs` to
   scaffold, then replace the TODO bodies with real assertions.
5. **Run.** `specman_run_tests`. Read failures by criterion ID
   (`get_requirement_status`), fix, re-run. Never finish on a stale run.
6. **Report evidence, by ID.** For each touched criterion: state now,
   test names, run ID. List what remains uncovered/failed/blocked and
   any regressions — even (especially) when the list is empty, say so
   explicitly rather than implying it.

## Worked shape (new feature)

```text
User: "use specman — users should be able to reset their password"

1. get_report → USR-004 (reset) notCovered; rules: .NET 10, EF Core, dotnet-http skill
2. add_requirement { groupId: <auth group>, title: "Users can reset a forgotten password",
                     criteria: ["A reset link is emailed for a known address",
                                "An unknown address gets the same response (no enumeration)",
                                "Expired links are rejected"] }          → USR-007 (+A/B/C)
3. implement; load dotnet-http guide for the endpoint shape
4. [Fact][SpecificationTest("USR-007-A")] … ×3 tests
5. run_tests → 2 passed, USR-007-C failed (expiry not enforced)
6. fix expiry → run_tests → all passed; report USR-007-A/B/C passed @ run <id>, revision <n>
```

## Boundaries

- No spec exists yet? Bootstrap it in the same loop: `create_specification`,
  `set_project_rules` (ask the user or infer, then confirm), one module +
  group per major area — then proceed. Don't backfill a fake history.
- The user is the approver for scope changes and manual verifications.
  Draft, propose, let them accept — Specman has no delete/attest tools
  because those decisions are human by design.

## Check before merging

- Spec amendments and code/tests landed together, IDs cited from tools.
- Final run is after the final edit; states quoted from that run.
- Anything not verified is named, not omitted.
