# specman

A Savo skill pack that teaches an LLM to drive development from a living
specification through **Specman**: reading verification state, amending
project rules / modules / groups / requirements / checklist criteria via
MCP tools, tagging .NET tests to criteria with `[SpecificationTest]`,
running verification, and reporting only what evidence actually proves —
passed, failed, blocked, not covered, or regressed, pinned to spec
revisions.

The pack runs at two moments that matter. At **research**, before
planning: the spec's rules and uncovered list shape what "build X" even
means. And at **review** (quality-control and final-review stages), where
claims like "done" are audited against per-criterion run evidence instead
of vibes. Specman keeps the two honest: it treats an unexecuted test as
evidence of nothing.

## How the LLM talks to Specman

1. **MCP first** — `specman mcp` on stdio (OpenCode `opencode.json`:
   `"specman": { "type": "local", "command": ["specman", "mcp"] }`), or
   `POST /api/v1/mcp` on the editor server. 19 tools: read/amend the spec,
   set project rules, check the report, run tests, generate stubs, and
   AI-draft criteria/requirements/failure explanations.
2. **CLI `--json`** — `specman status|report|run --json` when no MCP
   client is attached. `run` exits non-zero on failure/blocked.
3. **Files last** — `.specman/specifications/*.json` is safe to read,
   never hand-edit: tools own IDs, revisions, history, and validation.

## Install and use

```bash
savo install github:SavoCLI/specman
savo install github:SavoCLI/specman -g   # global
savo get-skills specman
savo read specman workflow/the-verification-loop.md
savo stage research                       # load at research time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then say
"use specman" — it routes by tag and loads guides as topics come up. The
guides are small on purpose: each states a rule, the mechanism that makes
the naive approach fail, the shape to use instead, where it stops
applying, and the checks to run before merging.

## Categories

| Category | Guides |
| --- | --- |
| `api/` | MCP tool catalogue + transports, setup and `.specman/` layout, AI provider configuration (Ollama / OpenCode Go·Zen·CLI / OpenAI) |
| `amending/` | Amending the specification through tools (rules, modules, groups, requirements, criteria); tagging .NET tests with `[SpecificationTest]` |
| `verification/` | Verification states and what counts as done; regressions vs blocked runs and run history |
| `workflow/` | The end-to-end verification loop: read → amend → implement → tag → run → report evidence |

## Stance

The specification defines what must be built; tests are evidence it was
built correctly; the agent's job is to keep those two in lockstep and
report the gap honestly. Amend through tools so IDs stay stable and every
change is revisioned. Never call a criterion done without passing tagged
evidence from a run after your last edit. Never confirm manual
verification on a human's behalf.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.
