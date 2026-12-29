---
name: metalmark
description:
    Use Metalmark proactively to trace TypeScript and Vue 3 dependencies, assess change impact, prioritise tests and simulate refactors.
---

# Metalmark

This skill targets **Metalmark v0.7.1**. The CLI uses the TypeScript compiler to produce local JSON reports.

Use Metalmark to inform implementation decisions, reduce unnecessary source exploration and verify assumptions before editing code.
Permission to analyse code does not grant permission to modify it.

## When to use Metalmark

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

Prefer the project-local executable, then an executable on `PATH`. Check both before considering a download.

```sh
test -x ./node_modules/.bin/metalmark
command -v metalmark
```

Metalmark v0.7.1 requires Linux, Node.js `>=26.15.1 <27` and npm optional dependencies for the native TypeScript compiler. Git comparisons
also require Git and a repository with at least one commit.

```sh
node --version
node -p "process.platform"
```

If neither executable is available, follow the user's and repository's installation policies. Obtain any required approval before
downloading [metalmark on npm](https://www.npmjs.com/package/metalmark) ([GitHub](https://github.com/NickChach/metalmark)), including
temporary execution through npx. Only install persistently when explicitly requested.

| Installation  | Invocation                      |
| ------------- | ------------------------------- |
| Project-local | `./node_modules/.bin/metalmark` |
| Global        | `metalmark`                     |
| Temporary     | `npx metalmark@preview`         |

The `preview` tag can move. Use `npx metalmark@0.7.1` when the exact release is required. If optional dependencies were omitted, retry with
`npx --include=optional metalmark@0.7.1 -help` subject to the same permissions.

For an explicitly requested installation of this release, use `npm install --save-dev metalmark@0.7.1` locally or
`npm install --global metalmark@0.7.1` globally.

Substitute the selected invocation for `metalmark` below. Check its help because preview releases can differ.

```sh
metalmark -help
metalmark -calls -help
metalmark -graph -help
metalmark -impact -help
metalmark -tests -help
metalmark -experiment -help
```

If Metalmark cannot run, explain the limitation and continue with available compiler and source inspection tools.

## Getting started

Run Metalmark from the TypeScript project directory.

```sh
metalmark -inspect
```

Commands default to `./tsconfig.json`. Select another configuration with `-project`.

```sh
metalmark -inspect -project ./packages/api/tsconfig.json
```

Check `configFiles`, `rootFiles`, `sourceFiles`, `projectReferences` and `diagnostics`. For a `SOLUTION_CONFIG` warning, analyse the
relevant referenced projects individually. For test selection, choose a config that loads both application and test sources.

Paths and symbol IDs are relative to the selected config directory. Repeat `-project` on each related command and rediscover IDs with
`-symbols` whenever you switch configs.

### Projects with content mappers

Start with `-inspect` without enabling external code. A file can appear in `sourceFiles` even when TypeScript skipped its contents. For
registered mappers, check each `contentMappers` entry for `package`, optional `version`, `status` (`disabled`, `active` or `failed`),
`mappedSourceCount`, `mappedFiles` and `incompleteFiles`. Review diagnostics even for successfully mapped files.

Only use `-run-external-code` when execution is authorised and you trust the project and its installed mappers. The flag lets TypeScript
launch programs with your user permissions. Neither Git snapshots nor in-memory experiments sandbox those programs. Metalmark does not
install mappers. For example, a Vue project may already register `@vue/content-mapper` in its tsconfig.

```sh
# Only for a trusted project and mapper
metalmark -inspect -project ./tsconfig.app.json -run-external-code
metalmark -graph -project ./tsconfig.app.json -run-external-code
```

Repeat the flag on each authorised command that needs mapped sources. Otherwise report the coverage gap and inspect those files directly.

Check that the expected sources appear in `mappedFiles`. A type error can coexist with a successful transform. If startup fails, check
`incompleteFiles` for affected sources. Follow `MISSING_SOURCE_MAPPING` to copied code that may have missing dependencies. Use original
document paths and one-based UTF-16 locations. Metalmark can omit inferred types that rely on generated code. A mapped callee alone cannot
establish a call.

### Trace Vue 3 template dependencies

When the task depends on Vue 3 template analysis, check whether `@vue/content-mapper` is installed and registered in the selected TypeScript
configuration. If either step is missing, explain which template dependencies the mapper can trace and ask for approval only for the missing
steps. If it is installed but unregistered, ask only to configure it.

Obtain authorisation before installing packages or changing project configuration. Treat permission to run external code
(`-run-external-code`) separately. If the user declines, continue with the available analysis and report any coverage gaps.

For Vue 3 TypeScript components, the same opt-in also loads the registered `@vue/content-mapper` parser into Metalmark's process. Use the
component's file ID from `-graph` to find its parents. Template relationships belong to the component file, even when a handler is defined
in an external script.

```sh
# Which components directly render Card.vue? Substitute its exact graph ID.
metalmark -impact -project ./tsconfig.app.json -run-external-code \
  -symbol 'file:src/Card.vue' -edge-kind RENDERS -max-depth 1
```

- An import alone creates no `RENDERS` edge. Check the opening tag at the reported location.
- For handler changes, include both `REFERENCES` for `@click="save"` and `CALLS` for `@click="save()"`.
- For prop or binding changes, start with unrestricted impact. A path from a parent component to an imported props type can cross `RENDERS`,
  `READS` and `TYPE_DEPENDS_ON` through typed `defineProps`. Check `WRITES` for supported `v-model` bindings.
- Review diagnostics alongside graph, impact and test results. Inspect unresolved `:is` choices (`VUE_DYNAMIC_COMPONENT`) and external
  templates (`VUE_UNSUPPORTED_TEMPLATE` at `src`) manually. Keep resolved dependencies and flag any remaining coverage gaps.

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

For nested functions and callbacks, search by file and qualified name. A nested function can have the ID
`function:checkout.ts#checkout::calculate`. Look for `::<return>` on returned callables, `::<callback>` on inferred inline callbacks and
`::<iife>` on immediately invoked functions. Copy IDs exactly and quote them in the shell. Check the declaration location when names repeat
because reordering same-named scopes can change suffixes such as `#2`.

Use scoped IDs for dependency queries. Function transformations still require top-level declarations.

Use `inferredType` and `parameterSignatures` to understand existing contracts. A parameter type can be `null` if unresolved or if printing
it would expose generated names.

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

| Edge kind         | Relationship                                               |
| ----------------- | ---------------------------------------------------------- |
| `CALLS`           | Function calls, methods, constructors and tagged templates |
| `REFERENCES`      | Functions and methods used as values                       |
| `IMPORTS`         | Module and package dependencies                            |
| `TYPE_DEPENDS_ON` | Explicit and inferred type dependencies                    |
| `READS`           | Variable and property reads                                |
| `WRITES`          | Variable and property writes                               |
| `RENDERS`         | JSX, TSX and statically resolved Vue template components   |
| `EXTENDS`         | Class and interface inheritance                            |
| `IMPLEMENTS`      | Interface implementations                                  |
| `TESTS`           | Recognised test invocations                                |
| `IPC`             | Electron communication and bridge dependencies             |

Use unrestricted impact analysis when assessing the overall consequences of a change. Restricting traversal to `CALLS` can hide callbacks,
type dependencies, component consumers and other relationships.

For multiple targets, repeat `-symbol`. Add `-per-target` when each target's impact needs to remain distinguishable.

```sh
metalmark -impact \
  -symbol 'function:src/user.ts#getUser' \
  -symbol 'function:src/user.ts#updateUser' \
  -per-target
```

## Prioritise tests

Use `-tests` to decide which test files to run first. Use `-impact -symbol "$symbol" -edge-kind TESTS` for direct test calls to a symbol.
The example assumes `test/tsconfig.json` includes the application and its tests.

```sh
# Before editing, copy the ID from the test project's symbol report
metalmark -symbols -project test/tsconfig.json
metalmark -tests -project test/tsconfig.json -symbol 'function:../src/user.ts#getUser'

# After editing, compare HEAD with WORKTREE by default
metalmark -tests -project test/tsconfig.json

# Staged changes only
metalmark -tests -project test/tsconfig.json -base HEAD -head INDEX
```

Repeat `-symbol` for multiple targets without Git. Do not mix symbols with Git options. For a review, use the same `-base` and `-head` or
`-patch` as the `-diff` comparison below.

- Confirm `targetIds` and check `warnings`. Symbol queries can include a `diagnostics` array. Git queries report `diagnostics.baseline` and
  `diagnostics.head`.
- Read `tests` in order of minimum `distance`, then config-relative `file`. Each entry in `reasons` explains one reachable target with a
  shortest `path` starting at a `TESTS` edge. Follow its evidence through any helpers.
- In Git mode, each reason's `snapshot` identifies the shorter path, favouring `head` on ties. A `baseline` path may refer to a deleted
  test. Check that the file still exists before running it.

Metalmark recognises imported Vitest, `node:test` and Playwright (`@playwright/test`) registrations with inline callbacks. It follows inline
callbacks passed to calls and constructors inside tests. Vitest supports parameterised tests and suites with `.each` and `.for`, including
tagged tables, and the modifiers `.concurrent`, `.sequential` and `.fails`. Each table call site contributes one location regardless of row
count.

An import alone cannot qualify a file. Metalmark excludes `.skip` registrations and recognises inline `{ skip: true }` in Vitest and Node.
For `node:test`, it recognises suite aliases and excludes skipped suites and subtests, including nonempty string skip reasons. Dynamic skip
conditions can remain eligible. Global registrations, hooks and named test callbacks can be missed.

The report is `advisory`. Metalmark does not execute tests. Run the relevant tests with the project's runner and include other tests when
coverage is uncertain. An empty ranking cannot justify skipping tests.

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

Experiments cannot directly edit mapped files. Even an edit to native TypeScript can be rejected when a required mapping is disabled or
fails. If an experiment is rejected, report the limitation and use impact analysis and source inspection.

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

Inspect introduced diagnostics at the edited locations and resolved diagnostics at the baseline locations. Compare the affected consumers
and graph changes before choosing a transformation. Experiments leave source files unchanged.

Use `-include-graph` when you need to inspect the edited project's signatures, inferred types or dependency evidence. Compare the returned
`graph` with a baseline from `-graph` even if `graphDelta` is empty.

```sh
metalmark -graph -include-unresolved
metalmark -experiment -symbol "$symbol" -parameters 'id: string, active: boolean' -include-graph -include-unresolved
```

In experiments, `-include-unresolved` requires `-include-graph` and adds `graph.unresolved` and `graph.callImplementations`. Compare the
implementation candidates with the baseline separately. A change in candidates alone can leave `graphDelta` empty.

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

### Investigate unresolved dependencies

When an expected relationship is missing, request the additional evidence and check diagnostics alongside it.

```sh
metalmark -graph -include-unresolved
```

Follow each relevant `unresolved` entry to its one-based source location. Columns count UTF-16 code units. Use `from` when present to
identify the enclosing declaration. For `IMPORTS`, check `importKind` and any literal `specifier`.

- `computed-specifier` gives no destination. Trace the expression passed to dynamic import or a recognised CommonJS loader.
- `relative-path` can leave an `IMPORTS` edge pointing to an unverified path. Check for a missing file or bundler asset.
- `unresolved-module` means module lookup found no target. Check the selected config and installed dependencies.
- `unknown-package` means external resolution yielded no usable package identity.

Missing inline type imports such as `import("pkg").T` can appear as `type-only` without a file import edge. For chained calls, distinguish
sites by their exclusive `endLine` and `endColumn`. An empty array cannot rule out runtime dependencies.

### Trace calls and callbacks

Use `-calls` to inspect individual invocations. Match `calls[].callerId` and `calleeId` to the symbol IDs and check the source location. A
call inside a returned function can appear under both the returned function and its enclosing declaration. Multiple owners at one site do
not imply multiple executions.

Metalmark can follow stable aliases, destructured factory results and known tuple positions. For an indexed constructor alias such as
`const Decoder = TextDecoder`, `new Decoder()` keeps a `CALLS` edge to `Decoder`. Check `calls[].globalConstructor` or the edge's
`evidence[].globalConstructor` for the underlying global, basis and destination. This evidence is available without `-include-unresolved`.
For calls without a local edge, check `evidence.global` for a global binding and `evidence.wellKnownSymbol` for a key such as `iterator`. A
known key alone cannot identify the receiver's implementation.

To investigate missing edges, group sites by destination and keep the ones that need source review.

```sh
metalmark -calls -include-unresolved | jq '{
  diagnostics,
  counts: (.unresolvedCalls | group_by(.destination) | map({destination: .[0].destination, sites: length})),
  review: [.unresolvedCalls[] | select(.reason == "unsupported-scope" or
    .destination == "project-local" or .destination == "dynamic" or .destination == "unknown")]
}'
```

Read `reason` and `destination` independently in `unresolvedCalls` and unresolved graph entries with `kind: "CALLS"`, including snapshot and
experiment graphs. With `no-local-target`, Metalmark visited the site without recording a local edge. With `unsupported-scope`, it skipped
the scope, even if it could identify the callee.

- For `project-local`, follow `evidence.declaration` when available to find the local callable missing an edge.
- For `dynamic`, trace the runtime choice. `evidence.signature` and `evidence.signatureCandidates` describe declared contracts. Even a
  `project-local` signature origin cannot establish the runtime implementation or add a call edge.
- For `unknown`, check diagnostics, lookup failures and missing source mappings.
- For `standard-library`, `node-builtin` and `external-dependency`, inspect `evidence.basis`, `module` and `package` when present. A
  signature's package can supply only the types. Count identified library calls separately from local edges.

Avoid deriving a resolution rate from graph edge counts. The graph groups repeated calls and handles recognised CommonJS loaders as imports.
The calls report retains those loader invocations. Both exclude `import()` from call analysis.

### Trace possible implementations

For indirect calls, inspect `callImplementations` in `-calls` or `-graph` with `-include-unresolved`. Check even when a `CALLS` edge already
identifies a variable. The function stored in it can vary. Match the file and full invocation range, including the exclusive end. Graph
records also identify the caller with `from`.

```sh
# Find sites where this declaration is a possible implementation
metalmark -graph -include-unresolved | jq --arg id "$symbol" '{
  diagnostics,
  sites: [.callImplementations[] | select(any(.candidates[]; .id == $id))]
}'
```

Follow `basis` back to the supplying arguments, branches or return values. Inspect each candidate's declaration location. Inline suppliers
can have `::<supplier>` IDs. Read `resolution` alongside `exhaustive` and any `limitations`.

- `resolved` identifies one implementation and `alternatives` identifies a complete set within the supported static flows. Neither
  establishes which code ran.
- `partial` leaves other possibilities open. An exported helper may have just one known callback and additional callers outside the project.
- `unknown` establishes no local implementation. A missing record also gives no assurance of coverage.

Report possible implementations separately from confirmed edges. Candidates add no edges for impact, cycles or test selection. When changing
a candidate, inspect the matching call sites and consider tests for their callers as well.

### Compare Git snapshots

Use two graphs for import-only edits or files without declarations. A change from `"./user"` to `"./user.js"` can leave `-diff` with an
empty `changes` array even when the import evidence differs. Compare `IMPORTS` edges including `evidence[].import`, unresolved sites and
diagnostics across the same endpoints used for review.

```sh
metalmark -graph -revision HEAD -include-unresolved
metalmark -graph -revision INDEX -include-unresolved
metalmark -graph -revision WORKTREE -include-unresolved
metalmark -graph -base HEAD -patch ./proposal.patch -include-unresolved
```

Plain `-graph` reads from disk without Git. Use `-revision` for a Git tree, staged files (`INDEX`) or the working tree (`WORKTREE`). For a
patch, omit `-revision` and use a Git revision as the base (default `HEAD`). Verify `snapshot.repository` and the requested revision or
patch. Check `tree` for history or `baseTree` for patches. The selected config must exist in each snapshot. Historical analysis uses the
current compiler and locally installed dependencies.

### Investigate circular dependencies

```sh
metalmark -cycles
```

Inspect the participating declarations and relationship kinds before recommending architectural changes.

## Implement and verify

When implementation is requested, edit the intended declaration and the consumers that need changes. Compare the result with the predicted
impact using `-diff`. Use `-tests` to prioritise validation, then run the project's typecheck and tests.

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

For each added, modified or deleted declaration in `changes`, review its `dependents`, `edges` and `cycles`. Compare each dependent's
`baseline` and `head` paths where present. Check `diagnostics.baseline` and `diagnostics.head` before drawing conclusions.

A rename or move can appear as a deletion and an addition. A redirected import can mark an unchanged caller as modified because its resolved
dependency changed.

The default comparison is `HEAD` to `WORKTREE`, including staged, unstaged and non-ignored untracked source changes. Account for
pre-existing edits. Choose the review base explicitly for pull requests because Metalmark compares endpoints directly. Both snapshots use
locally installed dependencies.

With `-run-external-code`, both snapshots must match the local project's mapper registrations, including inherited options. Metalmark
rejects path-based registrations and snapshots supplying their own `node_modules` files. With execution disabled, check the head diagnostics
for `MAPPER_CONFIGURATION_CHANGED` before interpreting differences in coverage.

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

- The declaration being changed.
- Direct and significant transitive dependents.
- Source locations explaining important relationships.
- Compiler errors predicted by experiments.
- Consumers requiring modification.
- Tests recommended, tests actually run and their results.
- Remaining uncertainty or gaps in analysis.

Distinguish predicted consequences from observed compiler errors and verified runtime behaviour.

Avoid dumping raw JSON unless requested.
