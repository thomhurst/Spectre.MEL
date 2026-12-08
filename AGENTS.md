# AGENTS.md

This file provides guidance to coding agents working in this repository.

## Project

MEL.Spectre — a `Microsoft.Extensions.Logging` provider (NuGet package) that renders log entries through Spectre.Console with CI-runner awareness (GitHub Actions, Azure Pipelines, GitLab CI, TeamCity, Buildkite, Travis natively; Jenkins/CircleCI/AppVeyor via passthrough). Single library project targeting `net10.0`; SDK version pinned in `global.json`. Solution file is `MEL.Spectre.slnx`.

Note: `.agents/skills` is a symlink to `.claude/skills`, so agents share the same skills.

## Commands

```sh
dotnet build                          # also the lint: TreatWarningsAsErrors + EnforceCodeStyleInBuild + latest-recommended analyzers

# Tests use TUnit on Microsoft.Testing.Platform — run via `dotnet run`, not `dotnet test`
dotnet run --project tests/MEL.Spectre.Tests/MEL.Spectre.Tests.csproj -- --treenode-filter "/**"

# Single test class / single test (filter format: /Assembly/Namespace/Class/Test)
dotnet run --project tests/MEL.Spectre.Tests/MEL.Spectre.Tests.csproj -- --treenode-filter "/*/*/EntryFormatterTests/*"
dotnet run --project tests/MEL.Spectre.Tests/MEL.Spectre.Tests.csproj -- --treenode-filter "/*/*/EntryFormatterTests/Renders_Timestamp"

dotnet pack src/MEL.Spectre/MEL.Spectre.csproj --configuration Release
dotnet run --project benchmarks/MEL.Spectre.Benchmarks -c Release
```

> **Autonomous agents (issue-pr-loop):** run every local `dotnet` command through the guard, e.g. `pwsh scripts/Invoke-AgentDotNet.ps1 -DotNetArguments @('run', '--project', 'tests/MEL.Spectre.Tests/MEL.Spectre.Tests.csproj', '--', '--treenode-filter', '/**')` — it applies time/memory limits and below-normal priority so a runaway build cannot exhaust the workstation. Exit 124 = timeout, 137 = memory limit; report and let CI run the expensive check instead of raising limits.

Package versions are managed centrally in `Directory.Packages.props` (Central Package Management) — csproj files reference packages without versions. Shared build settings live in `Directory.Build.props`.

Releases: manually dispatched `publish.yml` workflow; versioning via GitVersion (`GitVersion.yml`).

## Architecture

Everything in `src/MEL.Spectre` is `internal` except the public options/extension/theme surface; tests and benchmarks see internals via `InternalsVisibleTo`.

**Wiring (`SpectreConsoleLoggingBuilderExtensions.AddSpectreConsole`)**: registers `SpectreConsoleLoggerOptions` with `ValidateOnStart()` + `SpectreConsoleLoggerOptionsValidator` (invalid regexes/templates/timeouts fail at host startup), removes any registered `ConsoleLoggerProvider` to avoid duplicate output, and registers `IAnsiConsole` (via `AnsiConsoleFactory`) and the provider as singletons.

**Provider construction (`Provider/SpectreConsoleLoggerProvider`)** builds the whole pipeline once, immutably:
- `CiDetector` resolves `CiMode.Auto` from env vars (`Ci/KnownEnvVars.cs`), then `ResolveRenderer` picks the `ICiRenderer` — one per runner in `Ci/Renderers/`, `PassthroughCiRenderer` for runners without native group/annotation syntax, `PlainTtyRenderer` when not in CI. Renderer capabilities (grouping, ANSI, level annotations, masking) are declared via `CiCapabilities`.
- `SpectreTheme.Freeze()` is called here — the theme and its `PlaceholderStyleResolver` are configure-once and throw `InvalidOperationException` on mutation after freeze. `MaskedNamePatterns` is likewise snapshotted into `SecretMasker` at construction. Preserve this invariant when adding options.
- `OutputTemplate`/`TemplateParser` + theme + `SecretMasker` compose into `EntryFormatter` → `RendererContext` → renderer.

**Log path**: `SpectreConsoleLogger.Log` runs on the caller's thread — it extracts placeholders from state via `StateReader`, captures scope frames and `Activity` ids, and enqueues an immutable `LogEntry` into `BackgroundWriter`. The writer owns a bounded `Channel<LogEntry>` with a single consumer task that renders in order. Backpressure per `BackpressureMode` (Wait spins then waits up to `EnqueueWaitTimeout`, or drop newest/oldest); all drop paths increment counters and emit a one-shot stderr warning via `OnceFlag`. Exception filters use `FatalExceptions.IsFatal` — rendering faults are swallowed and reported to stderr, never thrown into user code.

**Scope rendering**: scopes are captured as `ScopeFrame[]` per entry; the consumer diffs the incoming frames against its active-scope stack (`ReconcileScopes`) and emits open/close calls so CI renderers can produce collapsible groups. Dispose drains the channel up to `ShutdownDrainTimeout` and closes any open scopes.

## Tests

TUnit + TUnit.Assertions + Verify.TUnit, with `Spectre.Console.Testing`'s `TestConsole` for output capture. The standard pattern is `LogTestHarness.CaptureAsync(ciMode, logger => ...)`: it builds a real DI logging stack against a `TestConsole` (Monochrome theme, very wide profile to avoid wrapping), disposes the service provider to drain the background writer, and returns the console output for assertion. CI detection tests use the `CiDetector.DetectFromEnvironment(IDictionary)` overload rather than mutating real env vars.

## Pull request reviews

- Bundle open issues that overlap or touch similar functionality into one PR instead of opening one PR per issue, as long as the diff stays coherent and reviewable. Before starting an issue, search for such companions. Deliver each bundled issue in full, with its own tests and its own `Closes #<N>` line. Keep unrelated work in separate PRs. Details: [Related issues](.agents/skills/issue-pr-loop/SKILL.md#related-issues).
- Changes that only edit documentation (including agent instructions and skills), code comments, or both can be pushed straight to `main` without a PR or review cycle, including when that bypasses the PR and status-check rules on `main`. Read the full diff first: every changed line must be documentation text or a comment. Comments that tools act on (such as `// @ts-ignore` or `// ReSharper disable`), docs-site code, configuration and dependencies, and workflow files are not included. Run the checks that cover the changed files first (for example the docs build, or a compile for XML doc comments), rebase on the latest `origin/main`, and never force-push. A change that also touches anything else goes through a PR.
- Every review cycle, check both review threads (`pulls/<N>/reviews`, `pulls/<N>/comments`, GraphQL `reviewThreads`) and PR conversation comments (`issues/<N>/comments`). Reviewers differ: Claude often posts its review as a conversation comment, while other agents use review threads. A finding on either surface needs a disposition before merge.
- Resolve each PR review thread, whether a human or a bot opened it, as soon as you have dispositioned it: the fix is pushed to the PR head and your reply names the commit, or your reply pushes back on the finding with evidence. Leave a thread open only while it has no disposition. If the reviewer replies after your disposition, unresolve the thread and handle the reply.

## Autonomous self-improvement

Treat every problem you notice as work to act on, whether you find it while testing, developing, reading code, reviewing, or doing anything else. Examples include bugs, flaky or failing tests, incorrect docs, misleading comments, broken tooling, and gaps in these instructions.

- If the fix is trivial and low-risk, fix it as part of the current work and mention it in the PR description.
- If the fix is out of scope for the current work, raise a GitHub issue at the point you discover it so it can be fixed later. Include what you saw, where you saw it (file and line, command, or CI run), how to reproduce it, and the expected behavior. Search existing issues first, and add to a matching issue instead of opening a duplicate. Write it as [Writing issues](#writing-issues) describes.
- Do not ignore a problem because it existed before your change or is unrelated to it.

### Writing issues

Every issue must be understood by a reader who has never seen Spectre.MEL, from its title and first paragraph alone. This matters most in another project's repository: its maintainers do not know our code, terms or constraints, and an issue they cannot follow gets ignored or closed.

- **Title:** the observed problem or the requested capability in that project's own API terms, for example "`BasicPublishAsync` rejects `ReadOnlyMemory<byte>` header values". No Spectre.MEL names or shorthand.
- **Summary first:** open with two or three plain sentences: what happens, what you expected, and why a user of that project would care. Details come after.
- **Their vocabulary, not ours:** do not use Spectre.MEL's internal type, component or decision names, or our own targets and budgets; say what the code does instead. Use the project's issue template when it has one.
- **Short sections:** Summary, Reproduction, Expected and actual, Environment (exact versions); for a feature, Proposal instead of Expected and actual. The reproduction is minimal and self-contained, never needs Spectre.MEL, and source links are pinned to the tag you checked.
- **One ask, stated once:** one problem per issue. End with a direct question or request, not a menu of options.
- **Cut what the maintainer does not need to act:** investigation narrative, hedging, our workarounds, local paths, worktree names, internal CI details. Mention Spectre.MEL once, at the end, with a link to the tracking issue.
- **Check before filing:** search the project's open and closed issues, and its `main` branch and unreleased release notes, not only the version we use.
- **Reread as the maintainer:** could they tell within 30 seconds what is wrong and what you are asking? If a maintainer says an issue is unclear, rewrite the body in place, then reply with a short plain summary.

When a parked intermittent failure recurs, link the failing run on its issue and remove `on-hold` so the [issue/PR loop](.claude/skills/issue-pr-loop/SKILL.md) can pick it up again.
