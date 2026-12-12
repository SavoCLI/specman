# Amend the specification through tools, never by hand

Load when: adding or changing project rules, modules, groups, requirements,
or checklist criteria — the everyday write path.

## Rule

Amend in the smallest unit that changes meaning, through MCP tools:
`set_project_rules` for level 1, `add_group` for modules/sections,
`add_requirement` / `add_criteria` for the provable details. Tools mint
the IDs (`USR-001`, next letter per criterion), bump the revision, and
snapshot history. You never invent an ID.

## Why it costs you

Hand-edited JSON desyncs three things at once: the revision counter, the
history snapshots, and any batch of criteria you numbered by eye (letters
collide, duplicates fail validation and the whole save is rejected — the
classic "my edits vanished" bug). Tool writes are validated and atomic.

## The shape of a good amendment

```text
set_project_rules { specId, runtimes:[".NET 10"], libraries:["EF Core"],
                    skills:["dotnet-http"], notes:"Minimal APIs only." }
add_group         { specId, title:"Registration", description:"Sign-up flow" }   → module
add_group         { specId, title:"Passwords", parentGroupId:<module>, description:"Known issue: legacy hashes" }
add_requirement   { specId, groupId:<group>, title:"Users can register",
                    description:"…", criteria:["Valid registration creates an account"] }
add_criteria      { specId, requirementId:"USR-001",
                    descriptions:["Duplicate email is rejected","Account can be retrieved"] }
update_requirement{ specId, requirementId:"USR-001", description:"…" }   // title/desc only; ID immutable in practice
```

Writing criteria well matters more than volume:

- One observable behaviour per bullet ("Duplicate email is rejected" ✓,
  "Registration works well" ✗)
- Each bullet must be independently testable — if you can't tag a test to
  it, split it
- Drafts save empty (titles/descriptions may be blank mid-edit); finished
  amendments should not stay blank — say what you mean before running tests

AI drafting is a first draft, not the amendment: `ai_draft_requirement`
and `ai_suggest_criteria` return text and save nothing. Review, trim, then
add through the tools above (the editor's inline AI does exactly this).

## Boundaries

- No delete tool exists by design. If the user wants something removed,
  ask them to delete it in the editor — don't hand-edit nodes out.
- Restructuring (moving requirements between groups) is an editor action;
  agents should propose it, not simulate it with add+delete hacks.
- Renaming a requirement: `update_requirement` title only. IDs survive
  renames, reordering, and restructuring — that stability is the point.

## Check before merging

- Every new ID in your summary came from a tool response.
- Criteria you added are testable statements, not aspirations.
- `get_specification` after amendments shows the tree you intended.
