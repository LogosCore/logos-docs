---
title: "Build Recipes"
---

A **build recipe** is a saved, reusable directed acyclic graph (DAG) of build
and bundle steps that core runs end to end, keeping only any minion builds at
its roots and **one** final `bundle` build for its output.

Factories and the control-plane wire protocol do not change: core runs a recipe
by sending standard [`factory.build`](../minion-build/#factorybuild) requests to
registered factory instances as each step's upstream inputs become ready, and
discards intermediate bundle outputs once downstream steps have consumed them.

## Why recipes exist

Packaging a payload for delivery often chains several independent targets across
factories — compiling a minion binary, wrapping it with a decoy document into an
archive, placing the archive inside a disk image, and embedding the disk image
in an HTML smuggler. Running each step by hand requires waiting for every build
in turn and leaves intermediate build records and artifacts cluttering the
operation's builds list.

A recipe captures that graph once, shares it across operations, validates edges
against factory schemas while the operator wires it on an interactive canvas,
prompts only for per-run inputs when executed, and keeps the operation's builds
table down to what matters: the minion build(s) that sessions connect back to,
and the single final delivery artifact.

## Graph model

A recipe is a single-sink DAG: one or more root nodes feed one or more `bundle`
nodes, ending in **one sink node** (a `bundle` node with no outgoing edges)
whose output becomes the stored final artifact.

```mermaid
flowchart LR
    M["Minion node (alpha · windows-exe)"] -->|"exe (windows/amd64)"| Z["Bundle node (packer · zip)"]
    I["Input slot (Decoy PDF)"] -->|"file"| Z
    Z -->|"zip (any/any)"| D["Bundle node (packer · iso)"]
    D -->|"iso (any/any)"| H["Sink bundle node (packer · html)"]
    H --> A["Final bundle build (.html)"]
```

### Node kinds

| Kind | Role in the graph | Upstream edges | What running it keeps |
|---|---|---|---|
| `minion` | Root node. Runs a factory target of `kind: "minion"`. | None. | A normal `minion` [build](../minion-build/#build-records-and-minions) and its minion, so sessions link to it as usual. |
| `input` | Root node. Represents an external artifact supplied at run time: an existing build in the operation or an uploaded file. | None. | Nothing of its own; feeds downstream `bundle` slots. |
| `bundle` | Internal or sink node. Runs a factory target of `kind: "bundle"`. | One or more incoming edges bound to the target's declared `inputs` slots. | **Intermediate `bundle` node:** nothing (its output is temporary and discarded once downstream steps finish). **Sink `bundle` node:** one `bundle` build holding the final downloadable artifact. |

Graph invariants enforced when saving or running a recipe:

- **Acyclic and connected to the sink**: every node has a directed path to the
  single sink node; cycles and disconnected islands are refused.
- **Sink is a `bundle` node**: a single `minion` node with no `bundle` steps is
  an ordinary build, not a recipe. A recipe has at least one `bundle` node,
  which is or leads to the sink.
- **Bounds**: at most 32 nodes and 64 edges per recipe.
- **Slot arity**: every required `inputs` slot on each `bundle` node is wired
  from upstream `minion`, `input`, or `bundle` nodes; a slot without
  `multiple: true` accepts at most one incoming edge, and a `multiple: true`
  slot respects `max_items`.

### Edges and intermediate filenames

An edge connects a source node's artifact output to a named `inputs` slot on a
downstream node, at a deterministic position within that slot (for
`multiple: true` slots).

Each edge carries an optional **filename override** (fixed in the recipe or
exposed as a run-time input):

- When unset, the downstream factory receives the upstream artifact under its
  emitted filename (for example `agent.exe`).
- When set (for example `Updater.exe`), the downstream build request receives
  that filename in `input_artifacts` without renaming any stored upstream minion
  build artifact.
- Within a `multiple: true` slot, duplicate resolved filenames are refused
  before dispatching the step.

## Scope and ownership

Saved recipes are **global across Logos** (like community skills), so an
operator designs a delivery chain once and runs it in any operation they have
operator access to:

- **Visibility**: every authenticated user can list and read saved recipes.
- **Ownership**: any user with operator privileges (or an admin) can create a
  recipe or **duplicate** an existing one; only the recipe's creator or an admin
  can update or delete it.
- **Ad-hoc runs**: an operator can also build a graph on the canvas and click
  **Run now…** immediately without saving it first. Recipes cannot be executed
  in the shared Public operation.

## Parameter binding: Fixed in Recipe vs. Ask on Run

To keep recipes reusable across operations and across runs, every configurable
setting on a node uses one of two binding modes:

| Binding | Meaning | Used for |
|---|---|---|
| **Fixed in Recipe** | Value is saved in the recipe node and used on every run without prompting. | Reusable technique settings: target architecture, sleep/jitter defaults, archive options, ISO volume label, HTML template, compression, command selection. |
| **Ask on Run** | Exposed on the consolidated **Run Recipe** form when an operator starts a run (optionally with a default value and prompt label). | Per-run values (such as an archive password or disguised filename) and **all operation-bound references**. |

### Sensitive and operation-bound fields are always Ask on Run

Because channel endpoints, credentials, build files, and existing builds belong
to a single operation — and global recipes are readable across users — a global
recipe never hardcodes secrets or operation-scoped items:

- **`minion` node connections**: bound at run time in the target operation
  (from that operation's endpoints or entered inline).
- **`secret` fields** (for example an archive or stager password): prompted at
  run time so cleartext secrets are never stored in shared global recipes.
- **`credential` / `credential_list` fields**: bound at run time from the target
  operation's credentials.
- **`file` fields** (for example a signing certificate or icon): bound at run
  time from the target operation's build files or uploaded on the spot.
- **`input` root nodes**: bound at run time to an existing succeeded build in
  the target operation or a user-uploaded file (subject to the downstream slot's
  `allow_files`, `file_metadata`, and platform rules), with an optional
  **Name inside bundle** override.

When an operator clicks **Run** on a saved recipe, the UI shows one consolidated
form grouping only the **Ask on Run** fields by node.

## Two-pass compatibility checking

Artifact compatibility between connected nodes is checked twice: statically on
the canvas while editing, and dynamically between steps when the recipe runs.

### Pass 1: Static check (design time)

Before any build runs, only a target's declared `BuildTarget` schema is known —
not the runtime `metadata` values or `optional_traits` a specific build will
emit. When wiring node $A \to$ slot $S$ of node $B$ (and when filtering the `+`
quick-add menu on node $A$'s output), static validation checks:

| Rule | Static check on $A \to (B, S)$ |
|---|---|
| **Format** | If $S.\text{accepts.formats}$ is non-empty, $A$'s `target.format` must be in it (for an `input` root node, its accepted formats are intersected with $S$'s). |
| **Platform** | If $S.\text{accepts.platforms}$ is non-empty, $A$'s chosen platform (or at least one shared platform when `platform_from` links them) must match (`"any"` matches either half when listed). Generic containers such as `zip` emit `platform: "any/any"`, so steps after an archive match against `"any/any"`. |
| **Required traits** | Every trait in $S.\text{accepts.traits}$ must appear in $A.\text{traits} \cup A.\text{optional\_traits}$. If a required trait is only in $A.\text{optional\_traits}$, the canvas allows the edge with a hint that the trait depends on $A$'s build settings. |
| **Excluded traits** | No trait in $S.\text{accepts.exclude\_traits}$ may appear in $A$'s guaranteed `target.traits`. |
| **Required metadata** | Allowed statically with a hint when $S.\text{accepts.metadata}$ is non-empty, because metadata keys and values are produced at build time. |

Edges failing the static format, platform, or guaranteed-trait rules are refused
in the editor and when saving or running a recipe.

### Pass 2: Dynamic check (runtime)

As soon as an upstream step finishes and reports its `BuildArtifactResult`
(`format`, `platform`, `traits`, `metadata`), core runs the full
`InputSpec.Accepts` check (including `exclude_traits` against actual emitted
traits and every key in `accepts.metadata`) before dispatching any downstream
step that consumes it. If the runtime output does not satisfy the downstream
slot, the run fails at that step (`inputs`) with a message naming the node,
slot, and missing requirement.

## Running a recipe

```mermaid
sequenceDiagram
    autonumber
    participant OP as Operator
    participant CORE as Core
    participant F1 as Minion factory
    participant F2 as Bundle factory
    OP->>CORE: runBuildRecipe (operationId, recipe or graph, run inputs)
    CORE->>F1: factory.build (minion node)
    F1->>CORE: upload minion artifact + factory.build.result
    CORE->>F2: factory.build (intermediate bundle node 1)
    F2->>CORE: upload intermediate output + factory.build.result
    CORE->>F2: factory.build (sink bundle node 2)
    F2->>CORE: upload final artifact + factory.build.result
    CORE-->>OP: minion build(s) + 1 final bundle build SUCCEEDED
```

### Outcomes, progress, and logs

- **Builds created**:
  1. Each `minion` root node produces a standard `minion` build in the
     operation. Sessions opened by the deployed payload link to this `minion`
     build, and **Allow / Disable new sessions** on it governs callbacks
     regardless of how many bundle steps wrapped it.
  2. The bundle chain as a whole produces **one** `bundle` build in the
     operation holding the final artifact, with **Built from** / **Bundled
     into** lineage linking root input builds (including any `minion` builds
     from the same run) directly to the final bundle. Intermediate bundle steps
     leave neither build rows nor stored artifacts behind.
- **Pipeline and logs**: the final `bundle` build's **Pipeline** view shows
  every build and bundle step in topological order, and streams live logs
  grouped under each step's header (`=== [2/3] packer · zip ===`) so any failure
  points straight to the step that produced it.
- **Parallel branches and timeouts**: independent branches whose inputs are
  ready can run concurrently, and each step gets its own build deadline when
  dispatched.
- **Failure and cancellation**: if any step fails, remaining dependent steps are
  marked `SKIPPED`, any other running steps are cancelled, temporary outputs are
  discarded, and the final `bundle` build ends as `FAILED`. Cancelling the build
  stops whichever step is currently running and cleans up temporary outputs.

## Factory updates and "Build again"

- **Schema drift and offline factories**: each node records the factory module,
  target, and schema version it was configured against. Opening or running a
  recipe checks every node against currently registered `factoryKinds`:
  - If a required factory has no running instance, the node is badged offline
    and **Run** is disabled.
  - If a target was removed or an edge is no longer compatible under the
    factory's current schema, the node or edge is flagged to be updated in the
    editor.
  - If `schema_version` advanced with new required fields, the node is flagged
    so the operator can supply values or mark them **Ask on Run**.
- **"Build again" isolation**: a recipe-produced `bundle` build keeps the graph
  and non-secret settings that produced it, so clicking **Build again** on it
  works even if the saved recipe was later edited or deleted.

## Operator UI and API

- **In Builds (`/builds`)**:
  - **`Builds | Recipes` switch**: toggles between the operation's builds list
    and the global recipes library (**Run recipe…**, **Edit** / **View**,
    **Duplicate**, **Copy as JSON**, **Download as JSON**, **Delete**,
    **Import**, **New recipe**).
  - **Interactive Recipe Editor**: node-and-wire canvas with typed input/output
    ports, live edge compatibility feedback, a **`+` button** on output ports
    that lists compatible `bundle` targets and connects them automatically,
    read-only inspection with **Duplicate to edit** for recipes owned by other
    operators, and a side inspector for node settings, **Fixed / Ask on Run**
    toggles, and edge filename overrides.
  - **Portable JSON export and import**: recipes export as formatted JSON
    (`"format": "logos.build-recipe.v1"`, `<slug>.recipe.json`) and import back
    from pasted text or a `.json` file, automatically flagging factory schema
    version drift, unknown fields, or legacy fixed secrets switched to **Ask on
    Run**.
  - **Quick triggers**: **New build → From recipe**, and **Bundle with recipe**
    in a succeeded build's context menu and details header (listing recipes with
    a compatible `input` root slot and pre-filling it).
- **GraphQL**: `buildRecipes` and `buildRecipe` queries; `createBuildRecipe`,
  `updateBuildRecipe`, `deleteBuildRecipe`, and `runBuildRecipe` mutations (Web
  and personal API keys; MCP agents use single-step `create_build` with
  `inputs`).

## Design notes

- **Orchestrated by core, invisible to factories.** Teaching factories about
  multi-step pipelines would either make modules call one another (breaking
  [Modules do not call each other](../../architecture/#communication-model)) or
  push pipeline state into `factory-core`. Orchestrating in core reuses
  `factory.build`, `target.inputs`, and signed HTTP transfer links with zero
  changes to modules.
- **Separate minion builds from the single final bundle build.** A minion's
  build id is its data-plane identity and holds its keys, commands, and session
  switch, whereas a delivery bundle is an outer wrapper. Keeping root `minion`
  builds as ordinary minion builds while collapsing $N$ bundle steps into one
  final `bundle` build avoids coupling session state to packaging, supports
  multi-minion archives naturally, and lets operators re-bundle an existing
  minion build into new recipes without recompiling.
- **Saved recipes alongside "Build again".** Single-step presets were
  unnecessary because one build already holds one factory's settings for **Build
  again** ([Minion Build](../minion-build/#design-notes)). A multi-step DAG
  spans multiple factories, discards intermediate outputs, and separates global
  fixed settings from operation-scoped run inputs — structure a single factory
  build cannot express on its own.
