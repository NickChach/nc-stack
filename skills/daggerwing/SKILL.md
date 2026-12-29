---
name: daggerwing
description:
    Use Daggerwing proactively to plan, implement and review TypeScript changes in projects with daggerwing.json. Interpret, write, validate
    and troubleshoot architecture policies, file ownership, classifications, public entry points, dependency rules and cycles.
---

# Daggerwing

This skill targets **Daggerwing v0.1.0**.

Daggerwing checks a TypeScript project's static dependencies against a version 1 architecture policy. Use it to decide where code belongs,
which dependencies it may introduce and how to verify the result. Keep reviews and planning read-only. Only create or change a policy when
the task calls for it.

- For source changes, follow **Choose a check** and **Plan and verify a change**.
- For policy work, start with **Read and design a policy**, then consult **Policy language** and **Complete Commerce policy**.
- To investigate a result, follow **Test the intent** and **Interpret the evidence**.

## Choose a check

Work in the directory containing the target `daggerwing.json`. Daggerwing reads only that policy, without searching parent directories. In a
repository with multiple policies, identify the one governing the requested code by checking its `project` and `scope`. If no policy exists,
report that limitation when relevant.

### Installation and availability

Daggerwing v0.1.0 requires Linux and Node.js `>=26.15.1 <27`. Keep npm optional dependencies enabled for the native TypeScript compiler.
Inspection and checking require the target project's dependencies to be installed.

Check for a project-local executable first, then one on `PATH`.

```sh
test -x ./node_modules/.bin/daggerwing
command -v daggerwing
```

| Installation  | Invocation                                  |
| ------------- | ------------------------------------------- |
| Project-local | `./node_modules/.bin/daggerwing`            |
| Global        | `daggerwing`                                |
| Source build  | Absolute path to Daggerwing's `dist/cli.js` |
| Temporary     | `npx daggerwing@preview`                    |

If no executable is available, follow the user's and repository's installation policies. Obtain any required approval before downloading
[daggerwing on npm](https://www.npmjs.com/package/daggerwing) ([GitHub](https://github.com/NickChach/daggerwing)), including through npx.
The preview tag can move. Use `npx daggerwing@0.1.0` for this exact release. Only install persistently when explicitly requested.

### Run the CLI

Stay in the policy directory and substitute the selected invocation for `daggerwing` below. Run `daggerwing -help` alone to confirm
available commands. If a command cannot run, identify the blocker and distinguish manual observations from verified results.

| Question                                        | Command                | Evidence                                                             |
| ----------------------------------------------- | ---------------------- | -------------------------------------------------------------------- |
| Is the policy valid, even without source files? | `daggerwing -validate` | `diagnostics` and policy paths                                       |
| Who owns a file and where can consumers enter?  | `daggerwing -inspect`  | `files`, `components`, `classifications`, `interfaces`, `selections` |
| Which rules hold or fail?                       | `daggerwing -check`    | `results`, `findings`, `diagnostics`                                 |

Append `-strict` to inspection or checking for sign-off, CI or when incomplete coverage should block success. A check already validates and
maps the project. Run inspection separately for mapping details.

Parse the single JSON report on stdout even on nonzero exits. Preserve the exit code and keep analyser stderr separate. Reserve `-human` for
a requested text check. Read top-level `status` and `diagnostics` first. Early failures can omit project data.

## Plan and verify a change

- **Placement.** Inspect an analogous file. Look up its exact `files[].file`, confirm `scope` is `governed`, then check `ownership.state`
  and `candidates`. Only `assigned` establishes one owner. Check each relevant `classifications` dimension independently. Use policy
  patterns to predict placement for a new path and verify it once it exists.
- **Dependencies.** Read the applicable constraints and their rationale on both sides of the change. Find the destination's `bound` entry
  points in `interfaces`. Check the resolved operation as well as the import. A public entry point can re-export a forbidden implementation.
  Selector counts in `selections` precede relationship filtering.
- **Comparison.** Capture a baseline before changing dependencies, moving files or editing rules. Repeat the relevant checks under the same
  options afterwards. Verify each new or moved path, its intended owner and layer, and affected entry points even on exit 0. For absent
  files, check the selected TypeScript project and policy scope. For a review without a baseline, avoid attributing existing findings to the
  patch.
- **Repair.** Prefer a change that respects the declared boundary. Keep policy edits within the user's scope. Never relax a rule or exclude
  a file just to clear a finding.

## Read and design a policy

Read an existing policy in this order. When writing one, use the same questions to turn the intended architecture into testable rules.

1. **Which files count?** Start with the files reported for one TypeScript project. Apply top-level `scope` to find governed files. A glob
   cannot add a file missing from the source inventory.
2. **Who owns each file?** Components represent units of ownership. A declaration inherits its file's owner. Treat description text as
   design context. The patterns determine the actual mapping.
3. **What else describes it?** Classify files independently by layer, runtime or another dimension. A Payments file can be both
   infrastructure and server-side without acquiring two owners.
4. **How may consumers enter?** An interface names public files. An `access-through` constraint determines which consumers must use them.
   Check resolved calls separately when a public file can re-export a private implementation.
5. **What dependency would constitute a violation?** Name a concrete source, relationship and destination. Decide whether to prohibit that
   combination, restrict all destinations in a scope, enforce entry points or prevent a component cycle. State a permitted example too.

For each existing constraint, explain in plain language who it governs, which operations it observes, which destinations it permits or
prohibits, and what happens on violation. Expand omitted defaults. Flag any difference between the stated rationale and the actual
selection. Preserve unrelated rules when editing.

When renaming a component, follow references in `requiredFor.component`, interface owners, both selectors and `acyclic.components`. When
renaming an interface or a classification value, update the corresponding `interface` or `classification` references. A file move can also
invalidate literal entry points and path selectors even if every ID still resolves.

## Policy language

### Document and defaults

Write one UTF-8 JSON object. For a single component, start with this minimal policy.

```json
{
	"version": 1,
	"components": { "app": { "include": ["src/**"] } },
	"constraints": []
}
```

This maps files and enforces no dependency rules. Other reported files under the policy root are still governed and may be unassigned. Set
`scope.include` to restrict governance.

| Top-level key         | Type and meaning                                          | When absent            |
| --------------------- | --------------------------------------------------------- | ---------------------- |
| `version`             | Number exactly equal to `1`. The string `"1"` is invalid. | Required               |
| `components`          | Nonempty object keyed by component ID                     | Required               |
| `constraints`         | Array of constraint objects, possibly empty               | Required               |
| `project`             | Literal path to one TypeScript configuration              | `"./tsconfig.json"`    |
| `scope`               | File selection object                                     | `{}`                   |
| `classifications`     | Object keyed by dimension ID                              | `{}`                   |
| `interfaces`          | Object keyed by interface ID                              | `{}`                   |
| `name`, `description` | Each accepts text                                         | No name or description |
| `$schema`             | Text for editor tooling. Ignored during evaluation.       | No hint                |

Apply these conventions throughout the document.

- **Text** is a string containing at least one character other than space, tab, carriage return or newline.
- **IDs** match `^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$`. For example, `payments-api` is valid and `Payments_API` is invalid. References must
  resolve in the correct collection, regardless of declaration order. Value IDs belong to their dimension.
- **List** below means a nonempty JSON array, even for one item. **Choice** means one value or a list of alternatives. Only arrays
  explicitly allowed to be empty accept `[]`.
- Objects are strict and case-sensitive. Omit optional keys to use their defaults. Reject unknown or duplicate keys, comments, trailing
  commas, unpaired Unicode surrogates and `null`. Validate the original document before reserialising it because a JSON parser can silently
  discard duplicate keys.

### Editor schema

If available, locate `daggerwing.schema.json` beside the actual built `cli.js`. For a command on PATH,
`readlink -f "$(command -v daggerwing)"` resolves a symlink. In a source build the schema is `dist/daggerwing.schema.json`. With editor
setup in scope, point `$schema` at the matching file relative to the policy, for example `"./dist/daggerwing.schema.json"` if it exists
there. The CLI works without it. Use the schema for field names and types, then run `-validate` for document integrity, references and
compatible endpoints.

### Paths and file selection

Resolve every path from the policy directory, even with `"project": "config/tsconfig.json"`. Use nonempty relative paths with `/` separators
and at most one leading `./`. Reject absolute paths, drive prefixes, backslashes, NUL, empty segments, trailing slashes and internal `.` or
`..` segments. Literal paths cannot contain `*` or `?`.

Patterns match the whole path, case-sensitively, including dotfiles. Characters such as `!`, brackets and braces are literal.

| Pattern           | Meaning                                                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `src/*.ts`        | `*` consumes zero or more characters within one segment.                                                                    |
| `src/v?/index.ts` | `?` consumes one Unicode code point within a segment.                                                                       |
| `src/**/Order.ts` | `**` consumes zero or more complete segments, including the direct case `src/Order.ts`. It must occupy a segment by itself. |

Top-level `scope` accepts three optional keys.

- `include` takes a list of patterns. Any match qualifies. Omission selects all reported files under the policy root.
- `exclude` takes an array of patterns, default `[]`. Any match wins over inclusion. Excluded files can still be dependency targets.
- `unassigned` takes `"error"` to fail on missing owners, `"warning"` (default) to report them or `"ignore"` to count them silently. Strict
  mode does not promote the default warning to an error. Unknown ownership can still leave rule coverage incomplete.

Each `components.<id>` requires an `include` list of patterns and accepts `exclude` (default `[]`) and optional `description` text. These
exclusions affect only that component. A component may be empty. Multiple owners fail even if one pattern is narrower. If a broad component
includes another's subtree, exclude that subtree from the broad component to keep it governed.

### Classifications

Each `classifications.<dimension>` requires a nonempty `values` object keyed by value ID. Each value accepts only a required `include` list
of patterns and optional `exclude` array (default `[]`). A governed file can match at most one value per dimension. Different dimensions are
independent.

The optional `requiredFor` object controls where a value is mandatory.

| Setting                                                        | Effect                                                                           |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Key omitted                                                    | Assignment is optional. Matching files still receive values.                     |
| `{}`                                                           | Every governed file needs a value, including unassigned files.                   |
| `{"component":["orders","payments"]}`                          | Require a value for either owner. `component` accepts a choice of component IDs. |
| `{"component":"payments","exclude":["src/payments/index.ts"]}` | Exempt the index from the requirement. It can still receive a matching value.    |

Both fields are optional. Without `component`, all governed files qualify. Without `exclude`, no files are exempt. `exclude` accepts an
array of patterns, including `[]`.

### Interfaces

Each `interfaces.<id>` requires one `component` ID and an `entryPoints` list of literal file paths. Optional `description` takes text. For
example, `"entryPoints": ["src/payments/index.ts", "src/payments/refunds.ts"]` lets consumers enter through either file. Inspection checks
each path individually.

| State          | Meaning                                                                             |
| -------------- | ----------------------------------------------------------------------------------- |
| `bound`        | The declared owner uniquely owns this governed file.                                |
| `invalid`      | The file is present but outside governance, disputed or owned by another component. |
| `planned`      | The file is absent and the component has no implementation yet.                     |
| `missing`      | The file is absent from the inventory of an implemented component.                  |
| `undetermined` | Incomplete evidence prevents a decision.                                            |

### Constraints

Each item in `constraints` requires a unique `id` and a `type` from the table. All four types accept optional `description` and `rationale`
text and `severity` of `"error"` (default) or `"warning"`. Severity controls failure on a violation. It does not change matching or
coverage. These are the only shared fields.

| Type             | Additional required keys | Additional optional keys                 | What violates it                                                                                                                          |
| ---------------- | ------------------------ | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `forbid`         | `from`, `to`             | `scope` (default `all`), `relationships` | An in-scope dependency matches both selectors.                                                                                            |
| `allow-only`     | `from`, `to`, `scope`    | `relationships`                          | An in-scope dependency from a selected source fails the destination selector.                                                             |
| `access-through` | `from`, `interface`      | None                                     | A selected consumer outside the named interface's component imports a file in that component other than one of the declared entry points. |
| `acyclic`        | None                     | `components`, `relationships`            | Dependencies between distinct selected components form a directed cycle.                                                                  |

- `from` and `to` each take one selector object. `interface` takes one interface ID. `access-through` requires a file-capable source and
  covers every import form, including re-exports. It checks the resolved target file.
- `acyclic.components` takes a list of component IDs. Omit it to cover all present and future components. An explicit list limits the graph
  to those components. A path through an omitted component cannot close a cycle in that graph. Mixed relationship kinds can form a cycle.
- All applicable constraints apply together. Rule order gives no precedence. Two overlapping allowlists require the destination to satisfy
  both. To allow either of two components in one rule, use `"to": {"component": ["orders", "payments"]}`. An empty destination selection
  permits nothing in an allowlist's scope.

Constraint `scope` is a string describing dependencies. Top-level `scope` is the file selection object.

| Value             | Dependencies considered                                                        |
| ----------------- | ------------------------------------------------------------------------------ |
| `all`             | Any destination, including packages and files outside governance               |
| `internal`        | Same component on both sides                                                   |
| `cross-component` | Different governed components                                                  |
| `external`        | Resolved packages, including Node built-ins. An excluded file is still a file. |

For a rule about which **other components** a component may use, choose `cross-component`. With `all`, the same allowlist can accidentally
prohibit internal calls and external imports.

### Selectors

Use `{"all":true}` alone for unrestricted selection. Otherwise supply at least one field below. All supplied fields must match together.
Alternatives within a choice are combined with OR. Sources come from governed files. Targets can extend beyond governance.

| Field            | Accepted value                                                 | Matches                                            |
| ---------------- | -------------------------------------------------------------- | -------------------------------------------------- |
| `component`      | Choice of component IDs                                        | Elements owned by any listed component             |
| `classification` | Nonempty object mapping dimension IDs to a choice of value IDs | Every specified dimension must match               |
| `file`           | Choice of path patterns                                        | Files and elements in those files                  |
| `kind`           | Choice of element kinds below                                  | Exact kind                                         |
| `name`           | Choice of text strings                                         | Exact declaration names as reported by Metalmark   |
| `package`        | Choice of text strings, only in `to`                           | Exact resolved package names such as `node:crypto` |

For example, `{"classification":{"layer":["application","infrastructure"],"runtime":"server"},"kind":["function","method"]}` selects
server-side functions or methods in either layer. Use plural `classifications` to define dimensions and singular `classification` to select
them. A name alone can match unrelated declarations. Add a component or file to narrow it.

### Relationships and compatible endpoints

With `relationships` omitted, the defaults are `IMPORTS`, `CALLS`, `TYPE_DEPENDS_ON`, `EXTENDS`, `IMPLEMENTS`, `READS`, `WRITES`,
`REFERENCES` and `RENDERS`. Include `IPC` and `TESTS` explicitly when needed. A supplied list **replaces** the defaults. Each entry is a
relationship name or an object with required `kind`. Only `IMPORTS` accepts the optional `importKind` field.

For example, `"relationships": ["CALLS", {"kind":"IMPORTS","importKind":["runtime","dynamic"]}]` covers calls and two import forms.
`importKind` accepts a choice of `type-only`, `runtime`, `side-effect`, `dynamic` and `require`. Omit it for all forms. Filters apply to
each occurrence. A bare `"IMPORTS"` alongside a filtered import also selects all forms.

The following groups abbreviate the table. In JSON, use actual element kinds, never the group labels.

- **Declarations** comprise `function`, `class`, `interface`, `type-alias`, `enum`, `enum-member`, `variable`, `method` and `property`.
- **Local** includes declarations, `file` and `ipc-handler`.
- **Runtime** includes local kinds except `interface` and `type-alias`.
- **Callable** includes `function`, `method`, `class`, `variable` and `property`.
- The remaining kinds are `package`, `ipc-channel` and `ipc-bridge`. Packages have no component, file or classification. IPC channels and
  bridges are outside the local group.

| Relationship      | Possible source                                        | Possible target                                        |
| ----------------- | ------------------------------------------------------ | ------------------------------------------------------ |
| `IMPORTS`         | `file`                                                 | `file`, `package`                                      |
| `CALLS`           | Runtime                                                | Callable                                               |
| `TYPE_DEPENDS_ON` | Local                                                  | Declarations                                           |
| `EXTENDS`         | `class`                                                | `class`                                                |
| `EXTENDS`         | `interface`                                            | `class`, `interface`, `type-alias`                     |
| `IMPLEMENTS`      | `class`                                                | `class`, `interface`, `type-alias`                     |
| `READS`           | Runtime                                                | `variable`, `property`, `class`, `enum`, `enum-member` |
| `WRITES`          | Runtime                                                | `variable`, `property`                                 |
| `REFERENCES`      | Runtime                                                | `function`, `method`                                   |
| `RENDERS`         | `file`, `function`, `class`, `variable`, `ipc-handler` | `function`, `class`, `variable`                        |
| `IPC`             | Runtime                                                | `ipc-channel`, `ipc-bridge`, `ipc-handler`             |
| `IPC`             | `ipc-handler`                                          | Callable                                               |
| `TESTS`           | `file`                                                 | Callable                                               |

Check the source and target **on the same row**. A `CALLS` rule can target `{"kind":"function","name":"refundWithProvider"}`. An `IMPORTS`
rule for the provider module can target `{"file":"src/payments/infrastructure/provider.ts"}`. To govern external packages use `IMPORTS` and
a package selector. A call to an imported function does not have a package as its `CALLS` target.

## Complete Commerce policy

Assume Orders imports `refund` from the Payments index. The index re-exports the application function, which calls the provider and records
the refund. The project includes these five files.

| Path                                      | Owner    | Layer          | Runtime |
| ----------------------------------------- | -------- | -------------- | ------- |
| `src/orders/CancelOrder.ts`               | orders   | absent         | server  |
| `src/payments/index.ts`                   | payments | absent         | server  |
| `src/payments/application/refund.ts`      | payments | application    | server  |
| `src/payments/application/audit.ts`       | payments | application    | server  |
| `src/payments/infrastructure/provider.ts` | payments | infrastructure | server  |

```json
{
	"version": 1,
	"name": "Commerce",
	"project": "./tsconfig.json",
	"scope": {
		"include": ["src/**"],
		"unassigned": "error"
	},
	"components": {
		"orders": { "include": ["src/orders/**"] },
		"payments": { "include": ["src/payments/**"] }
	},
	"classifications": {
		"layer": {
			"requiredFor": {
				"component": "payments",
				"exclude": ["src/payments/index.ts"]
			},
			"values": {
				"application": { "include": ["src/payments/application/**"] },
				"infrastructure": { "include": ["src/payments/infrastructure/**"] }
			}
		},
		"runtime": {
			"requiredFor": {},
			"values": {
				"server": { "include": ["src/orders/**", "src/payments/**"] }
			}
		}
	},
	"interfaces": {
		"payments-api": {
			"component": "payments",
			"entryPoints": ["src/payments/index.ts"]
		}
	},
	"constraints": [
		{
			"id": "payments-entry",
			"type": "access-through",
			"from": { "component": "orders" },
			"interface": "payments-api"
		},
		{
			"id": "orders-provider-calls",
			"type": "forbid",
			"severity": "error",
			"from": { "component": "orders" },
			"to": {
				"component": "payments",
				"classification": { "layer": "infrastructure" },
				"kind": "function"
			},
			"relationships": ["CALLS"],
			"rationale": "Refunds must pass through the Payments application layer for auditing."
		},
		{
			"id": "orders-external-imports",
			"type": "allow-only",
			"scope": "external",
			"from": { "component": "orders" },
			"to": { "package": "node:crypto" },
			"relationships": ["IMPORTS"]
		},
		{
			"id": "business-cycles",
			"type": "acyclic"
		}
	]
}
```

### Test the intent

Use these commands from the policy directory. Check each report before interpreting the next.

```sh
daggerwing -validate
daggerwing -inspect -strict
daggerwing -check -strict
```

Expect all five files to have owners, three to have layers and all five to have the server runtime. The Payments index should be bound and
all four rules satisfied. This baseline assumes Orders imports no packages. An informational `EMPTY_SELECTION` for `node:crypto` is expected
if the package is absent.

For a new or revised policy, predict which rule should catch a specific breach. When permitted, try one change at a time in an isolated
fixture and restore the baseline between cases. Check the actual constraint ID, relationship and evidence location. A failure from an
unrelated mapping error proves nothing about the intended rule.

| Rule                      | Permitted case                                           | Change that should violate it                                                                                                                       |
| ------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `payments-entry`          | Orders imports from the Payments index.                  | Import `refund` directly from `payments/application/refund.ts`. The call still reaches the application layer. The import bypasses the entry point.  |
| `orders-provider-calls`   | Orders calls the application function through the index. | Re-export `refundWithProvider as refund` through that same index. The import stays valid. The resolved call now reaches infrastructure.             |
| `orders-external-imports` | Orders imports only `node:crypto` or no package.         | Add a resolved `node:fs` import in Orders. A missing package resolution may yield uncertainty instead.                                              |
| `business-cycles`         | Orders depends on Payments.                              | Add an import from the Payments provider back to Orders. Expect a closed Orders → Payments → Orders witness, possibly starting at either component. |

Check the limits of each claim. The prohibition above targets functions. Remove `"kind": "function"` from its destination if the intended
restriction covers every callable kind, including methods. Even the broader rule cannot prove the application actually records a refund.
Verify that behaviour separately.

## Interpret the evidence

Join `results` and `findings` by `constraint` and match it to the policy's `id`. Read each result's `severity`, `status` and `coverage`
independently. A `warning` violation remains visible even on a successful check. A `violated` rule can have `partial` coverage if other
evidence is missing. In strict mode, a coverage gap blocks success even for a warning rule.

- `violated` has proof. Cite the rule, source, relationship, target and one-based `evidence` location. For a cycle, follow the closed
  `witness` in order and cite a site per step. The steps may involve different files within a component.
- `indeterminate` means missing evidence could change the decision. Identify the affected rule and site from `unresolved` or mapping
  diagnostics, explain the reason and suggest the next check. Possible implementations alone cannot prove a violation. Report partial
  coverage even alongside a confirmed violation.
- `not-applicable` means no eligible source or too few implemented components for a cycle. Check whether that matches the intended scope.
  `satisfied` concerns the selected static evidence and can occur with no outgoing dependencies.

| Exit | Interpretation                                                                          |
| ---- | --------------------------------------------------------------------------------------- |
| 0    | Success. Check warnings and, without strict mode, unresolved coverage.                  |
| 1    | Mapping error or error-level violation. This takes precedence over incomplete coverage. |
| 2    | Missing or invalid policy. Check the working directory and diagnostic `path`.           |
| 3    | Strict mode found mapping gaps or partial rule coverage, including warning rules.       |
| 4    | Invocation or operational failure. Check arguments, diagnostics and analyser stderr.    |

Report the relevant change, evidence and remaining uncertainty. For example, “The public import still passes `payments-entry`, but
`orders-provider-calls` fails at `src/orders/CancelOrder.ts:5:8`. The new re-export sends `cancelOrder` directly to `refundWithProvider`,
bypassing the audit step.” Verify the explanation against the code. A passing architecture check alone cannot establish runtime behaviour or
whether a component fulfils its intended responsibility.

### Diagnose a failed or misleading check

Follow `diagnostics[].path` as a JSON pointer. For instance, `/constraints/1/to/kind` points to the destination kind of the second
constraint. Use `file`, `line` and `column` for source sites. Fix the earliest failing stage, then repeat the relevant checks.

| Diagnostic or symptom                                      | What to check                                                                                                                                                                                          |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `POLICY_NOT_FOUND`, `POLICY_READ_FAILED`                   | Confirm the working directory, exact filename and read access.                                                                                                                                         |
| `INVALID_ENCODING`, `INVALID_JSON`, `DUPLICATE_KEY`        | Inspect the raw UTF-8 bytes or original text. Remove malformed syntax and resolve repeated keys before parsing and rewriting.                                                                          |
| `UNSUPPORTED_VERSION`, `INVALID_VALUE`, `UNKNOWN_PROPERTY` | Check numeric version, field spelling, scalar versus array and allowed keys for that operator. For instance, remove `relationships` from `access-through`.                                             |
| `UNKNOWN_REFERENCE`, `DUPLICATE_ID`                        | Resolve IDs in the correct collection, including values within their dimension. Give each constraint its own ID.                                                                                       |
| `IMPOSSIBLE_ENDPOINTS`                                     | Compare selectors, owner scope and relationship rows. A function cannot originate an import. Two different owners cannot form an internal edge.                                                        |
| `UNREACHABLE_RELATIONSHIP_TARGET`                          | One selected relationship can occur but cannot reach an allowed target. Check whether denying every occurrence of that kind was intentional.                                                           |
| `EMPTY_SCOPE`, unexpected file counts                      | Inspect `project`, TypeScript inclusion and policy paths. Compare `summary.sourceFiles`, `governedFiles` and file states `outside-root`, `not-included`, `excluded` or `governed`.                     |
| `EMPTY_COMPONENT`, `UNASSIGNED_FILE`, `AMBIGUOUS_OWNER`    | Compare exact paths and owner candidates. Distinguish planned components from stale patterns. Resolve ownership gaps or overlaps at the intended boundary.                                             |
| `PATH_COLLISION`                                           | Compare `sourceId` values for the same reported path. Resolve the conflicting source identities before trusting the mapping.                                                                           |
| `CLASSIFICATION_CONFLICT`, `REQUIRED_VALUE_MISSING`        | Check the dimension's value patterns and `requiredFor`. An optional `absent` value differs from a required `missing` value.                                                                            |
| `INVALID_ENTRY_POINT`, `MISSING_ENTRY_POINT`               | Check literal paths, inventory, scope and unique ownership. A second bound path does not excuse a broken one.                                                                                          |
| `EMPTY_SELECTION`, unexpected `not-applicable`             | Inspect the constraint's `from` and `to` counts for `matches` and `uncertain`. These count selector matches before relationship filtering. Check the actual declaration name, kind and classification. |
| `UNCERTAIN_COVERAGE`, `ANALYSER_DIAGNOSTIC`                | Inspect `coverageGap`, the original diagnostic in `origin` when present, inventory gaps and unresolved ownership. An owned file may still lack usable dependency evidence.                             |
| `ANALYSIS_FAILED`, `INVALID_OUTPUT`                        | Check analyser stderr, project configuration, available dependencies and subprocess permissions. Report the operational failure separately from policy findings.                                       |

For a partial rule, inspect `results[].unresolved`. For a computed import, identify the expression and which possible destinations would
matter. For a call, read `reason`, `destination`, supporting `evidence` and any `implementation` candidates. An exhaustive candidate set can
narrow the uncertainty. A partial set leaves other targets possible. A verified library call can be outside local call analysis while its
import remains subject to policy.

Report confirmed breaches and unresolved questions separately. State what concrete evidence would resolve each gap, such as a missing
project file, a resolvable module specifier or a confirmed call target. A successful strict result describes coverage of the selected static
evidence only.
