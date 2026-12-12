# Drive Specman from any harness via the CLI

Load when: no MCP client is attached, or you are scripting Specman from a shell/agent harness of your choice (OpenCode, CI, a custom loop).

## Rule

The CLI is a complete agent interface: `specman next` decides what to
tackle, `specman amend` changes the spec, `specman verify <id>` is the
completion gate. Tests are the completion mechanism — an item is done
when `verify` exits 0, not when you feel finished.

## The three commands

```bash
specman next --json
# {"recommendation":{"action":"fix-failing","targetId":"USR-002",...},
#  "options":[{"action":"fix-failing",...},{"action":"add-tests",...}]}

# interactive terminal: presents the options, lets the USER pick (Enter = recommended)
specman next
```

Ask the user what they want to tackle first by presenting `next`'s options
— priority order is failed → blocked → not covered → not run → manual →
empty project rules. The recommendation is the default, not a mandate.

```bash
# Amendments over stdin — same write path as MCP (IDs generated, validated, revisioned):
printf '%s' '[
  {"op":"create_specification","title":"Payments"},
  {"op":"set_project_rules","specId":"payments","runtimes":[".NET 10"],"skills":["dotnet-http"]},
  {"op":"add_group","specId":"payments","title":"Refunds"},
  {"op":"add_requirement","specId":"payments","title":"Refunds are issued","groupId":"<id from previous op>","criteria":["Full refund returns the full amount"]}
]' | specman amend
# → {"applied":[{"op":"create_specification","id":"payments"},{"op":"add_group","id":"grp-…"}, …]}
```

Ops: `create_specification`, `set_project_rules`, `add_group`,
`add_requirement`, `add_criterion`, `add_criteria`, `update_requirement`.
Stops at the first failing op, reports applied count + error JSON, exit 1.

```bash
specman verify USR-007-B            # runs tests; exit 0 iff target Passed AND no regressions
specman verify USR-007 --no-run     # judge from the latest recorded run only
specman run --json                  # full run + regressions for your own loop
specman status --json               # counts by state
```

## Why it costs you

Guessing priorities wastes the user's time on unverified work while broken
work sits. `next` derives priority from evidence (latest run states), and
`verify`'s exit code makes "done" mechanical: implement → tag tests →
`verify <target>` → only then move on. Stopping at a red verify and
reporting green anyway is the failure mode this exists to prevent.

## Boundaries

- `next` in a non-TTY (piped) context never prompts; it prints the
  recommendation. Interactive picking only happens in a real terminal.
- `amend` applies ops sequentially and stops on error — already-applied
  ops stay applied (each is its own saved revision). Fix and re-send the
  remainder; don't replay the whole batch blindly.
- The planner behind sculpting enforces separation of responsibilities:
  one capability per module, explicit boundaries ("owns X, does not own
  Y"), atomic requirements. Hold your own amendments to the same standard.

## Check before merging

- `specman verify <target>` exit 0 after your last edit.
- New spec content arrived via `amend`/MCP tools, not hand-edited JSON.
- The user picked (or accepted the recommendation for) this task via `next`.
