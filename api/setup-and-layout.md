# Set up Specman in a project and know where things live

Load when: entering a project that may or may not have Specman set up, or
explaining the layout to a human.

## Rule

`cd <project> && specman` initialises everything. If the agent environment
has no display/terminal for the editor, `specman status --json` performs
the same discovery/initialisation headlessly.

## What gets created

```text
.specman/
├── project.json            workspace manifest (schema v1)
├── ai.json                 optional AI provider config (gitignore if it holds a key)
├── specifications/
│   └── user-management.json  one human-readable JSON per spec (schema v1)
├── results/
│   └── run-<ts>-<id>.json    every test execution, pinned to spec revisions
└── history/<spec-id>/        snapshot taken before every save
```

Discovery walks *up* from the working directory to the nearest
`.specman/project.json`; `--root <dir>` or `SPECMAN_ROOT` overrides.

## The document shape (what the tools maintain for you)

```jsonc
{
  "id": "user-management", "title": "User Management", "revision": 4,
  "projectRules": {                      // level 1: project context
    "runtimes": [".NET 10"], "libraries": ["EF Core"],
    "tools": ["Docker"], "skills": ["dotnet-http"], "notes": "Minimal APIs."
  },
  "nodes": [                             // the tree (groups nest arbitrarily)
    { "type": "group", "id": "grp-…", "title": "Registration", "children": [
      { "type": "requirement", "id": "USR-001", "title": "Users can register",
        "acceptanceCriteria": [{ "id": "USR-001-A", "description": "…" }] }
    ] }
  ]
}
```

UI language map (same model): spec = container, top-level group = module,
nested group = detail section, requirement = must-do, criterion =
checklist item. The model itself never forces the depth.

## OpenCode wiring (once per project)

```jsonc
// opencode.json in the project root
{
  "mcp": { "specman": { "type": "local", "command": ["specman", "mcp"], "enabled": true } }
}
```

Then tell the agent "use specman" — it should load this skill and start
from `get_report` / `list_uncovered`, not from reading JSON files.

## Boundaries

- Specman is loopback-only and local-first: no accounts, no cloud. There is
  no remote mode to configure; don't invent one.
- A spec file existing does not mean the server/tool version matches.
  Run `specman --version` before assuming tool behaviour.

## Check before merging

- `.specman/` is committed (specs, results history) except `ai.json` when
  it contains a key.
- `opencode.json` MCP entry exists if the team works in OpenCode.
