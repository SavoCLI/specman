# Specman

Driving development from a living specification through Specman, one small
guide at a time. This file is the router: keep it lean, load detail only
when a topic is in play.

Specman is a local tool (`.specman/` in the project, `specman` CLI) that
holds the specification — project rules, modules, groups, requirements,
acceptance criteria — and the verification evidence for it: which tagged
tests ran, passed, failed, or regressed, against which spec revision.
You, the agent, amend that specification and build to it. The spec is the
source of truth; tests are the evidence; never blur the two.

## How you talk to Specman (in priority order)

1. **MCP tools** — preferred. `specman mcp` on stdio (OpenCode and other
   MCP clients), or `POST /api/v1/mcp` while the editor server runs.
   Tools create/ amend/ read/ verify; they generate IDs, validate, bump
   revisions, and snapshot history for you. See `api/mcp-tools.md`.
2. **CLI with `--json`** — `specman status --json`, `specman run --json`,
   `specman report --json` when no MCP client is attached. Exit code from
   `specman run` is non-zero on failure/blocked/empty.
3. **Reading files directly** — `.specman/specifications/*.json` is
   human-readable and safe to *read*. Never hand-edit it: you would bypass
   ID generation, revision bumps, history snapshots, and validation.
   Amend through tools instead.

If the user says "use specman", assume MCP tools are available (check
`tools/list`); if the client has none, fall back to the CLI --json output
before touching files.

## When this skill runs

At **research**, before planning anything in a Specman project: read the
report and uncovered list first — what is already specified, proved,
failing, or missing shapes the plan more than the prompt does.

And at **quality control / review**, even if it was not loaded earlier:
re-read the verification state and audit claims against it. "Done" means
*Passed in the latest run*, per criterion — not "tests exist", not "I ran
something once", not "the build is green".

## Stage discipline

- **Research**: `get_report` + `list_uncovered` before proposing work.
  Note project rules (`get_specification`) — runtimes/libraries/tools/skills
  constrain every implementation choice below them.
- **Confirm**: name the spec amendments in the plan (which groups,
  requirements, criteria will be added/changed) and the verification you
  will run. Flag anything that needs a human decision instead of guessing.
- **Execute**: amend the spec through tools, implement, tag tests to
  criteria, run `run_tests`, iterate on failures. AI-suggest tools draft;
  you (or the user) decide what gets added.
- **Quality control / review**: fresh `run_tests`, then report per-criterion
  states. Call out regressions by ID. Never mark manual verification done
  on a human's behalf without their evidence.

## Routing table

| When the task mentions | Load |
| --- | --- |
| MCP tools, tool names/params, resources, prompts, HTTP API, CLI --json | `api/mcp-tools.md` |
| setting up Specman in a project, opencode.json MCP config, .specman layout, project rules | `api/setup-and-layout.md` |
| AI providers in Specman (Ollama, OpenCode Go/Zen/CLI, OpenAI), api keys, model catalogues | `api/ai-providers.md` |
| amending the spec: modules, groups, requirements, checklist criteria, project rules — via tools | `amending/amending-the-specification.md` |
| tagging .NET tests to criteria, [SpecificationTest], generating stubs | `amending/tagging-tests.md` |
| verification states, what counts as done, coverage vs progress, manual verification | `verification/verification-states.md` |
| regressions, failed vs blocked runs, run history, spec revisions | `verification/regressions-and-blocked.md` |
| the full loop: "use specman, build X" end to end | `workflow/the-verification-loop.md` |
| no MCP client: harness CLI (`next` / `verify` / `amend`), asking the user what to tackle first | `workflow/harness-cli.md` |
| a paste-ready kickoff prompt to give the user's harness | `workflow/paste-prompt.md` |
