# Talk to Specman through its MCP tools

Load when: you need to read or change a specification, check verification
state, run tests, or generate test stubs — i.e. almost every Specman task.

## Rule

Use the MCP tools. They are the only write path that generates stable IDs,
validates uniqueness, bumps the spec revision, and snapshots history.
Hand-editing `.specman/**/*.json` bypasses all of it.

## Transports

- **Stdio (preferred for local agents):** run `specman mcp` — newline-delimited
  JSON-RPC on stdin/stdout. In OpenCode (`opencode.json`):

```jsonc
{
  "mcp": {
    "specman": { "type": "local", "command": ["specman", "mcp"], "enabled": true }
  }
}
```

- **HTTP:** `POST /api/v1/mcp` on the running editor server (default
  loopback port auto-selected; the CLI prints the URL). Same handler,
  stateless requests; notifications return `202`.

Protocol: `initialize` (echoes a supported `protocolVersion`), `ping`,
`tools/list`, `tools/call`, `resources/list|read`, `prompts/list|get`.
Tool results come back as `content[].text` containing JSON; failures set
`isError: true` with the message as text — read it, fix the call, retry.
Unknown methods return JSON-RPC error `-32601`.

## Tools (the whole API surface)

| Tool | Arguments | Returns / does |
| --- | --- | --- |
| `list_specifications` | — | id, title, revision, group/requirement/criteria counts |
| `get_specification` | `id` | full document (rules + tree) |
| `create_specification` | `title`, `description?` | new spec with a starter group |
| `set_project_rules` | `specId`, `runtimes?[]`, `libraries?[]`, `tools?[]`, `skills?[]`, `notes?` | replaces provided fields on the level-1 rules |
| `add_group` | `specId`, `title`, `description?`, `parentGroupId?` | group at top level or nested |
| `add_requirement` | `specId`, `title`, `groupId?`, `description?`, `criteria?[]` | requirement with generated ID + criteria bullets |
| `add_criterion` | `specId`, `requirementId`, `description` | one checklist bullet (next letter ID) |
| `add_criteria` | `specId`, `requirementId`, `descriptions[]` | bulk bullets — your main amendment tool |
| `update_requirement` | `specId`, `requirementId`, `title?`, `description?` | ID never changes |
| `get_report` | — | counts by state, coverage, regressions, per-requirement states, runs |
| `list_uncovered` | `states?[]` (default `notCovered`, `notRun`) | requirements/criteria lacking passing evidence |
| `get_requirement_status` | `requirementId`, `specId?` | one requirement: criteria states, tests, latest outcomes |
| `next_task` | — | the single most useful next task (failed → blocked → not covered → not run → manual → empty rules), plus ordered options — ask the user to pick when options are alternatives |
| `verify_target` | `targetId`, `run?` (default true) | completion gate: `passed` only if the target is Passed in the latest run AND no regressions vs previous run |
| `run_tests` | — | discovers test projects, runs `dotnet test`, records run, returns results + regressions |
| `get_run` / `list_runs` | `runId` / — | one recorded run (failures, blocked projects, spec revisions) / summaries |
| `generate_test_stubs` | `specId`, `requirementId` | deterministic xUnit stubs per criterion (no AI needed) |
| `ai_suggest_criteria` | `specId`, `requirementId` | AI-drafted bullets (review before adding) |
| `ai_draft_requirement` | `prompt`, `specId?` | AI-drafted requirement object; saves nothing |
| `ai_explain_failures` | — | plain-English explanation of the latest run's failures |

Resources: `specman://specifications`, `specman://specifications/<id>`,
`specman://report`, `specman://runs` (JSON). Prompts:
`draft_acceptance_criteria`, `plan_uncovered_work`,
`write_tests_for_requirement`.

Every mutating call returns the saved document (or the new IDs), with the
revision already bumped. There is deliberately **no delete tool** and **no
manual-verify tool**: destructive and human-attestation actions stay with
the human in the editor.

## Boundaries

- No MCP server reachable? Fall back to CLI: `specman status --json`,
  `specman run --json`, `specman report --json`. Same model, same files.
- `run_tests` is synchronous and can take minutes on big suites. That is
  the price of real evidence; do not substitute "the build passed".

## Check before merging

- You used tools for every write (no hand-edited JSON in the diff).
- IDs in your report came from tool responses, not invented patterns.
- `run_tests` ran *after* your last spec/code change, not before it.
