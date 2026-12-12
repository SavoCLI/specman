# Tag .NET tests to criteria with [SpecificationTest]

Load when: writing or adjusting tests that verify specification items.

## Rule

Reference the `Specman.Testing` package and put the criterion ID on the
test. That attribute — not the test's name, class, or folder — is the
association Specman trusts.

```xml
<PackageReference Include="Specman.Testing" Version="1.2.0" />
```

```csharp
using Specman.Testing;

[Fact]
[SpecificationTest("USR-001-A")]
public async Task ValidRegistrationCreatesUser()
{
    // Arrange / Act / Assert against the real code
}
```

## What to use instead

- **Method-level** (default): one criterion per test — the detail that
  makes per-criterion states meaningful.
- **Class-level**: `[SpecificationTest("AUTH-001")]` on the class tags
  every test in it. Use only when the whole class genuinely verifies that
  target.
- **Multiple targets**: repeat the attribute or pass several IDs when one
  test honestly proves several criteria. Still prefer splitting: a failure
  then points at the exact broken bullet.
- **No stubs as evidence**: `generate_test_stubs` (MCP) or the editor's
  template generates `[Fact]` bodies that `Assert.Fail("TODO…")`. They
  scaffold discovery; they verify nothing until implemented and green.

## Why it costs you

A test without the tag verifies nothing Specman can see — the criterion
stays `notCovered` even with a perfect test suite beside it. A tag on a
weak or tautological test is worse: it manufactures `Passed` evidence.
Tag only tests whose assertions would fail if the criterion broke.

## Boundaries

- Any framework works (xUnit/NUnit/MSTest): discovery reads the attribute
  from source via Roslyn; execution is plain `dotnet test` + TRX. No naming
  convention exists to follow or violate.
- Runtime-generated tests without a literal attribute in source won't be
  associated. Write the tags explicitly.

## Check before merging

- Every criterion you claim has ≥1 tagged test with a real assertion.
- `run_tests` after tagging shows the criterion leaving `notCovered`.
- No criterion is tagged only by TODO stubs.
