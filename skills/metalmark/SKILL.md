---
name: metalmark
description:
    Proactively use Metalmark to analyse TypeScript change impact, trace dependencies, identify affected tests, simulate refactoring
    operations in memory and review Git changes.
---

# Metalmark

Metalmark is a local, compiler-backed analysis tool for TypeScript projects. It provides structured JSON reports describing dependencies and
the consequences of proposed code changes.

Use it to inform implementation decisions, reduce unnecessary source exploration and verify assumptions before editing code.

## Autonomous invocation

Use Metalmark proactively whenever dependency analysis or an in-memory experiment could materially improve the correctness of a task.

Determine whether to invoke Metalmark based on the nature of the requested work, its potential impact and the uncertainty surrounding the
affected code.

Prefer analysing consequential changes before implementation. Avoid unnecessary invocations for trivial or isolated changes.

Permission to analyse code does not grant permission to modify it. Respect the user's existing execution, installation and modification
permissions.

## When to use Metalmark

Use Metalmark when:

- Changing a function's signature, parameters or return type.
- Modifying shared interfaces, types or properties.
- Renaming, moving or deleting declarations.
- Investigating unfamiliar code or tracing execution paths.
- Identifying consumers of a component, module or package.
- Selecting tests relevant to a change.
- Investigating circular dependencies.
- Reviewing a working tree, commit, patch or pull request.

Skip analysis for trivial changes whose effects are already clear, such as spelling corrections or formatting.

## Installation and availability

Before running Metalmark, determine whether it is already available.

Check for a project-local installation.

```sh
test -x ./node_modules/.bin/metalmark
```

Check for an executable available on the system PATH.

```sh
command -v metalmark
```

Select the first available invocation in this order:

1. Project-local installation.
2. Global installation.
3. Temporary execution through `npx metalmark@preview`.

Prefer an existing project-local installation to maintain consistency with the project's chosen version.

### Requirements

The current public preview requires:

- Linux.
- Node.js `>=26.15.0 <27`.
- npm optional dependencies enabled.

Verify compatibility before installing or downloading Metalmark.

```sh
node --version
node -p "process.platform"
```

### If Metalmark is unavailable

Use `npx metalmark@preview` as the default fallback.

Follow the user's and repository's package installation policies. Obtain approval where required before downloading or installing packages,
including temporary installations through npx.

Package information:

- Package: `metalmark`
- GitHub: https://github.com/NickChach/metalmark
- npm: https://www.npmjs.com/package/metalmark
- Release channel: `preview`

Verify availability through npx.

```sh
npx metalmark@preview -help
```

This allows Metalmark to run without adding a dependency to the project or modifying its package manifest and lockfile.

If the native TypeScript compiler cannot be resolved because optional dependencies were omitted, retry with optional dependencies enabled,
subject to the same installation permissions.

```sh
npx --include=optional metalmark@preview -help
```

### Persistent installation

Only install Metalmark persistently when explicitly requested.

For a project-local development dependency:

```sh
npm install --save-dev metalmark@preview
```

For a global installation:

```sh
npm install --global metalmark@preview
```

### Command invocation

Throughout this skill, replace `metalmark` with the appropriate invocation for the selected installation method.

| Installation  | Invocation                      |
| ------------- | ------------------------------- |
| Project-local | `./node_modules/.bin/metalmark` |
| Global        | `metalmark`                     |
| Temporary     | `npx metalmark@preview`         |

Verify the selected executable before beginning analysis.

```sh
metalmark -help
```

CLI options and JSON reports may change between preview releases. Consult the installed version's command help when necessary.

```sh
metalmark -impact -help
metalmark -experiment -help
```

If Metalmark cannot be installed or executed, explain the limitation and continue the task using available compiler and source inspection
tools.

## Getting started

Run Metalmark from the TypeScript project directory.

```sh
metalmark -inspect
```

Commands default to `./tsconfig.json`. Select another configuration with `-project`.

```sh
metalmark -inspect -project ./packages/api/tsconfig.json
```

Check `sourceFiles`, `projectReferences`, and `diagnostics` to establish the analysis scope.

For solution-only configurations, analyse the relevant referenced projects individually. Include test-specific configurations when
investigating tests.

Use the same project configuration throughout a related series of queries. Symbol IDs and source paths are relative to that configuration.

## Analyse before editing

### 1. Identify the target

```sh
metalmark -symbols
```

Find the declaration by name, file and kind. Use its exact reported `id` in subsequent commands.

When `jq` is available, filter large reports locally.

```sh
metalmark -symbols | jq '
  .symbols[]
  | select(.name == "getUser" and .file == "src/user.ts")
'
```

An example symbol ID:

```text
function:src/user.ts#getUser
```

Do not construct symbol IDs manually. Method names, encoded characters, overloads and compiler-selected paths can affect their identity.

Use `inferredType` and `parameterSignatures` to understand existing contracts before proposing changes.

### 2. Establish the impact

Start with direct dependents.

```sh
symbol='function:src/user.ts#getUser'

metalmark -impact -symbol "$symbol" -max-depth 1
```

Expand to transitive dependents when the change could propagate beyond immediate consumers.

```sh
metalmark -impact -symbol "$symbol"
```

For large dependency trees, obtain a compact inventory first.

```sh
metalmark -impact -symbol "$symbol" -no-paths
```

Inspect the following fields:

- `dependents` identifies potentially affected declarations and files.
- `distance` gives the minimum number of dependency hops.
- `path` explains how a dependent reaches the selected target.
- `evidence` identifies the relevant source locations.
- `parallelEdges` records additional relationships between the same nodes.

Read the source at the reported locations before deciding which consumers require changes.

A dependent may remain compatible with the proposed change. Avoid editing every dependency automatically.

### 3. Investigate specific relationships

Restrict traversal when answering a focused question.

```sh
# Direct callers
metalmark -impact -symbol "$symbol" -edge-kind CALLS -max-depth 1

# Direct test consumers
metalmark -impact -symbol "$symbol" -edge-kind TESTS

# Tests reached through intermediary calls
metalmark -impact -symbol "$symbol" -edge-kind TESTS -edge-kind CALLS

# Files importing a package
metalmark -impact -symbol 'package:react' -edge-kind IMPORTS -max-depth 1
```

Available relationship kinds:

| Edge kind         | Relationship                                               |
| ----------------- | ---------------------------------------------------------- |
| `CALLS`           | Function calls, methods, constructors and tagged templates |
| `REFERENCES`      | Functions and methods used as values                       |
| `IMPORTS`         | Module and package dependencies                            |
| `TYPE_DEPENDS_ON` | Explicit and inferred type dependencies                    |
| `READS`           | Variable and property reads                                |
| `WRITES`          | Variable and property writes                               |
| `RENDERS`         | JSX and TSX component usage                                |
| `EXTENDS`         | Class and interface inheritance                            |
| `IMPLEMENTS`      | Interface implementations                                  |
| `TESTS`           | Recognised test invocations                                |
| `IPC`             | Electron communication and bridge dependencies             |

Use unrestricted impact analysis when assessing the overall consequences of a change. Restricting traversal to `CALLS` can hide callbacks,
type dependencies, JSX consumers and other relationships.

For multiple targets, repeat `-symbol`. Add `-per-target` when each target's impact needs to remain distinguishable.

```sh
metalmark -impact \
  -symbol 'function:src/user.ts#getUser' \
  -symbol 'function:src/user.ts#updateUser' \
  -per-target
```

## Simulate changes in memory

When Metalmark supports the proposed transformation, run an experiment before modifying source files.

Each experiment performs one virtual transformation and compares the resulting compiler diagnostics and dependency graph against the
baseline.

### Change a return type

```sh
metalmark -experiment -symbol "$symbol" -return-type 'User | undefined'
```

### Replace parameters

```sh
metalmark -experiment -symbol "$symbol" -parameters 'id: string, active: boolean'
```

Supply parameters without enclosing parentheses. Use `-parameters ''` to simulate removing every parameter.

### Delete a function

```sh
metalmark -experiment -symbol "$symbol" -delete-function
```

### Add or change an interface property

```sh
metalmark -experiment \
  -symbol 'interface:src/user.ts#User' \
  -interface-property email \
  -property-type 'string | null'
```

### Rename a function

```sh
metalmark -experiment -symbol "$symbol" -rename findUser
```

### Move a function

```sh
metalmark -experiment -symbol "$symbol" \
  -move-to src/services/user.ts -mode coordinated
```

### Remove an import

```sh
metalmark -experiment -remove-import 'src/user.ts:1:1'
```

Import removal uses the one-based starting location of the import declaration. The file path is relative to the selected configuration
directory.

### Choose the transformation mode

Rename and move operations support two modes:

- `isolated` changes the declaration independently. This is the default.
- `coordinated` also updates supported, statically resolved references.

Use isolated mode to discover consumers that would break. Use coordinated mode to evaluate the proposed refactoring with reference updates.

Function transformations have declaration-specific restrictions. Return-type changes require a top-level TypeScript function with a single
signature. Moves require a supported exported function and an existing destination module.

If an experiment is unsupported, continue with impact analysis and source inspection. Do not treat a rejected experiment as a successful
validation.

## Interpret experiment results

Examine every relevant field before implementing the change.

| Field                       | Meaning                                                             |
| --------------------------- | ------------------------------------------------------------------- |
| `introducedDiagnostics`     | Compiler diagnostics introduced by the transformation               |
| `resolvedDiagnostics`       | Existing diagnostics removed by the transformation                  |
| `graphDelta.addedNodeIds`   | New dependency graph nodes                                          |
| `graphDelta.removedNodeIds` | Removed dependency graph nodes                                      |
| `graphDelta.addedEdges`     | New dependency relationships                                        |
| `graphDelta.removedEdges`   | Removed dependency relationships                                    |
| `affectedMdxReferences`     | Tracked MDX references affected by the transformation, when present |

**A successful exit code does not mean the proposed change is safe.**

An experiment can exit successfully while reporting new compiler errors.

For each introduced diagnostic:

1. Inspect the reported source location.
2. Determine why the proposed contract is incompatible.
3. Identify the smallest appropriate correction.
4. Reconsider the proposed transformation if its consequences exceed the intended scope.

When several implementation approaches are viable, compare their experiments before choosing one. Consider the introduced diagnostics,
affected consumers, dependency changes, and intended behaviour.

Experiments operate in memory. They do not apply changes to source files.

## Explore dependencies

Use the complete graph when investigating outgoing dependencies, module boundaries or relationships that impact traversal alone cannot
explain.

```sh
metalmark -graph
```

Edges point from the dependent (`from`) towards its dependency (`to`).

```sh
# What does this symbol depend on?
metalmark -graph | jq --arg id "$symbol" '
  .edges[] | select(.from == $id)
'

# What depends directly on this symbol?
metalmark -graph | jq --arg id "$symbol" '
  .edges[] | select(.to == $id)
'
```

Use the `nodes` array to discover IDs for files, packages, IPC channels, bridges and other graph nodes that do not appear in the symbols
report.

For invocation-level evidence:

```sh
metalmark -calls -include-unresolved
```

Inspect `unresolvedCalls` when expected callers are absent.

- `unsupported-scope` identifies invocation sites outside the resolver's supported scopes.
- `no-local-target` identifies invocations without a resolved local target, including external and dynamic calls.

For circular dependencies:

```sh
metalmark -cycles
```

Inspect the participating declarations and relationship kinds before recommending architectural changes.

## Implement and verify

When the user has requested implementation:

1. Apply the intended change.
2. Update consumers whose contracts or behaviour require adjustment.
3. Compare the actual changes with the predicted impact.
4. Investigate unexpected dependencies or diagnostics.
5. Run the project's typecheck and relevant tests.

Use Metalmark's Git comparison to inspect the resulting changes.

```sh
# All working tree changes
metalmark -diff -base HEAD -head WORKTREE

# Staged changes
metalmark -diff -base HEAD -head INDEX

# Most recent commit
metalmark -diff -base HEAD^ -head HEAD

# Two revisions
metalmark -diff -base main -head candidate

# Proposed patch
metalmark -diff -base HEAD -patch ./proposal.patch
```

Review:

- `changes` for added, modified, and deleted declarations.
- `dependents` for affected consumers across both snapshots.
- `edges` for relevant dependency relationships.
- `cycles` for circular dependencies involving changed declarations.
- `diagnostics.baseline` and `diagnostics.head` for compiler problems.

A rename or move can appear as a deletion and an addition.

`WORKTREE` includes staged, unstaged and non-ignored untracked source changes. Account for pre-existing user changes when attributing
results.

For pull request reviews, select the appropriate comparison base. Metalmark compares the specified revision endpoints directly.

When Git comparison is unavailable, continue with symbol analysis, source inspection, typechecking and relevant tests.

## Analysis limitations

Metalmark provides static evidence. Runtime behaviour still requires verification.

- Check `diagnostics` on every applicable report. Partial reports can return exit status 0.
- An empty impact result means no dependents were found within the selected graph and traversal constraints.
- Dynamic property access, runtime dispatch, reflection and unsupported callback patterns can conceal dependencies.
- Dependencies outside the selected compiler project may be absent.
- `TESTS` relationships identify recognised static test invocations. Additional tests may exercise the affected behaviour.
- Experiments require semantic checking and reject configurations using `noCheck`.
- Coordinated transformations leave MDX sources unchanged. Inspect affected MDX references separately.

When results conflict with source code or expected behaviour, investigate the discrepancy using source inspection, repository search,
compiler diagnostics and tests.

## Context management

Keep analysis proportional to the task.

- Prefer targeted impact queries over loading the complete graph.
- Filter large JSON reports locally before bringing them into context.
- Preserve diagnostics when filtering results.
- Follow source evidence to relevant files and lines.
- Expand traversal depth when the initial results justify further analysis.
- Reuse relevant results while the analysed source remains unchanged.
- Refresh analysis after source changes invalidate previous results.

## Reporting findings

Communicate the findings that affect the user's decision or the implementation.

When relevant, include:

- The declaration being changed.
- Direct and significant transitive dependents.
- Source locations explaining important relationships.
- Compiler errors predicted by experiments.
- Consumers requiring modification.
- Tests selected and validation results.
- Remaining uncertainty or gaps in analysis.

Distinguish predicted consequences from observed compiler errors and verified runtime behaviour.

Avoid dumping raw JSON unless requested.
