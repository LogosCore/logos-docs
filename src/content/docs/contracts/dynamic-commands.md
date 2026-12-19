---
title: "Dynamic Commands"
---

:::caution[Draft]
An agreed design, not built yet.
:::

A factory may allow commands to be **added to** and **removed from** a live
session after its minion is already running. A minion can start with only its
required commands (`sleep`, `exit`) — a minimal binary in memory — and load
capabilities (`ls`, `socks`, `run-object`) when an operator needs them, then
unload them when that phase of work is over.

Support is declared with separate **`add`** and **`remove`** flags at the
factory, target or individual command level, and an operator can turn the
runtime loader off when building a minion to produce a purely static artifact.
On the data plane, **the minion is the source of truth** for which commands it
currently holds: it reports its active `op` list in [`hello`](../minion-messages/sessions/#hello)
and refreshes it with [`command_update`](../minion-messages/sessions/#commands)
whenever commands are loaded or unloaded, the same way it reports its
connections with `hello.connections` and `connection_update`.

| Step | Direction | Contract | What happens |
|---|---|---|---|
| 1. Queue `load` or `unload` | Operator → Core | Console, UI or API | Core checks the session's loader support, command flags and active tasks, and records a `load` or `unload` task on the session. |
| 2. Prepare payload (when needed) | Core → Factory | `factory.commands.prepare` (AMQP RPC) | On `add`, and on `remove` when `remove_prepare` is declared, the factory builds the module or teardown payload (inline or uploaded via HTTP link), or refuses if incompatible. |
| 3. Deliver control item | Core → Minion | [`command_ctl`](../minion-messages/tasks-and-results/#adding-and-removing-commands) (`t` 34) | Carries `action` (`add` or `remove`), target `ops`, and any payload (inline bytes, or a `file-offer` pulled in `chunk`s). |
| 4. Apply and report truth | Minion → Core | [`command_update`](../minion-messages/sessions/#commands) (`t` 33) + `result` | The minion loads or unloads the ops, reports its new full `op` list in `command_update`, and ends the `load` / `unload` task with `result`. |

```mermaid
sequenceDiagram
    participant O as Operator
    participant C as Core
    participant F as Factory
    participant M as Minion
    O->>C: load ls rm
    C->>F: factory.commands.prepare (action: add, commands: [ls, rm])
    F->>C: PUT compiled module at upload_url
    F-->>C: payload_uploaded: true
    C->>M: command_ctl (add, ops: [3, 6], file-offer)
    M->>C: ack (task) + ack (xfer, next: 0)
    C-->>M: chunk (bytes, sha256)
    M->>M: verify sha256, load ops 3 and 6
    M->>C: command_update (ops: [1, 2, 3, 6]) + result (ok: true)
    C->>O: ls and rm active on the session
```

## Declaring `dynamic_commands`

A factory declares dynamic command support in its [build
schema](../minion-build/#the-build-schema) at up to three levels — the schema,
a `minion` target, and an individual command — with `add` and `remove`
controlled independently:

```json
{
  "dynamic_commands": {
    "add": true,
    "remove": true,
    "remove_prepare": false
  },
  "targets": [
    {
      "id": "windows-exe",
      "format": "exe",
      "platforms": ["windows/amd64"],
      "dynamic_commands": { "add": true, "remove": true }
    },
    {
      "id": "linux-static",
      "format": "elf",
      "platforms": ["linux/amd64"],
      "dynamic_commands": { "add": false, "remove": false }
    }
  ],
  "commands": [
    { "id": "sleep", "op": 1, "required": true },
    { "id": "exit", "op": 2, "required": true },
    { "id": "ls", "op": 3, "default": true, "action": "list_dir", "result": "dir_listing" },
    {
      "id": "process-hook",
      "op": 20,
      "label": "Early process hook",
      "dynamic_commands": { "add": false, "remove": false }
    },
    {
      "id": "run-object",
      "op": 30,
      "label": "Run COFF object",
      "dynamic_commands": { "add": true, "remove": true, "remove_prepare": true }
    }
  ]
}
```

| Field | Where | Meaning |
|---|---|---|
| `add` | schema, target, command | Optional (`false` by default at schema root; inherits parent when omitted on target or command). `true`: the command can be hot-loaded into a live session whose build includes the command loader. |
| `remove` | schema, target, command | Optional (`false` by default at schema root; inherits parent when omitted on target or command). `true`: the command can be unloaded from a live session whose build includes the command loader. |
| `remove_prepare` | schema, target, command | Optional (`false` by default; inherits parent when omitted, applies only where effective `remove` is `true`). `true`: core calls `factory.commands.prepare` (`action: "remove"`) before sending `command_ctl` to the minion, so the factory can produce a teardown payload or validate removal. `false`: core sends `command_ctl` (`remove`) straight to the minion with no factory call. |

### Resolution and validation rules

- **Independent inheritance.** Each of `add`, `remove` and `remove_prepare`
  resolves from `command.dynamic_commands` → `target.dynamic_commands` →
  `schema.dynamic_commands` → `false`. A factory can enable `add` without
  `remove` (for runtimes that can load code at runtime but cannot cleanly free
  it), `remove` without `add` (for baked-in commands that can wipe themselves
  from memory once used), or both.
- **`minion` targets only.** `dynamic_commands` is refused on a pure-bundle
  schema and on `"bundle"` targets.
- **`required` commands cannot be removed.** A command with `required: true` is
  always built in and its effective `remove` is clamped to `false`; explicitly
  setting `dynamic_commands.remove: true` on a `required` command refuses
  registration.
- **`legacy` commands cannot be added.** A command with `legacy: true` has its
  effective `add` clamped to `false` (explicit `dynamic_commands.add: true` is
  refused); `remove` stays allowed so a minion built before the command was
  retired can still unload it.
- **Op-less composites have no `dynamic_commands`.** A [`composite`
  command](../task-outsourcing/#a-composite-command) with no `op` of its own
  lives in core, never on a minion: declaring `dynamic_commands` on it is
  refused. Its availability on a session follows whether every command in its
  `uses[]` is currently loaded on the minion ([Composites and
  actions](#composites-actions-and-active-tasks)). A composite *with* an `op`
  carries minion code of its own and follows the rules of any other command.
- **When a target has a command loader.** A `minion` target supports the
  command loader whenever at least one non-legacy command on that target has
  effective `add: true` or `remove: true`.

## Building with or without the loader

On any target that supports the command loader:

- **In the build form** (and on a minion step in a [build
  recipe](../build-recipes/)), **Command loader** is **on** by default. An
  operator may turn it **off** when building a minion to omit the runtime
  loader and produce a static binary whose commands never change.
- **Minimal initial command set.** The operator may leave every non-required
  command unchecked (or pick **Required only** in the build form) and load the
  rest later on demand. Commands whose effective `add` is `false` are marked
  **static only** in the picker so the operator knows they cannot be added
  after the build.
- **In [`factory.build`](../minion-build/#factorybuild)**: `command_loader` is
  `true` when the target supports dynamic commands and the operator kept the
  loader enabled, and omitted (`false`) when turned off or unsupported. In a
  [minion config](../minion-build/#the-minion-config), key `11` carries `true`
  when `command_loader` is enabled and is absent otherwise.
- **In sessions of the build**: when `command_loader` was turned off for the
  build, neither `load` nor `unload` is offered on its sessions, even though
  other builds of the same target support them.

## `factory.commands.prepare`

Over the control plane, on the factory instance's `rpc_queue`
(`logos.factory.rpc.<instance>`), in the [AMQP envelope](../amqp-envelope/).
Core calls `factory.commands.prepare` whenever:

- an operator queues `load` (`action: "add"`), or
- an operator queues `unload` (`action: "remove"`) and at least one command in
  the batch has effective `remove_prepare: true`.

Core picks an online instance of the session's factory kind whose schema covers
the requested commands (or the build's pinned development instance alone, when
the build was pinned to one). An instance at capacity replies with error code
`busy`, and core tries another; any other RPC error ends the `load` or `unload`
task `failed` with the factory's message before anything is sent to the minion.
The call timeout is up to 10 minutes (`deadline`), matching
[`factory.preprocess`](../task-processing/).

### Request `payload`

```json
{
  "task_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "operation_id": "6a1f3c0e-2d4b-4e8f-9a7c-5b3d1e0f2a9c",
  "session_id": "1b4e28ba-2fa1-41d2-883f-0016d3cca427",
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "deadline": "2026-10-26T14:25:00Z",
  "action": "add",
  "commands": ["ls", "rm"],
  "ops": [3, 6],
  "current_commands": ["sleep", "exit"],
  "current_ops": [1, 2],
  "target": "windows-exe",
  "platform": "windows/amd64",
  "os": "windows",
  "arch": "amd64",
  "hello_version": "1.4.0",
  "hello_x": { "loader_abi": 2 },
  "build": {
    "schema_version": 3,
    "factory_version": "0.12.0",
    "values": { "debug": false },
    "artifact_metadata": { "loader_abi": 2, "symbol_seed": "9a1f04c2" },
    "sidecars": {
      "link.map": {
        "filename": "WinTelemetry.map",
        "size": 418920,
        "sha256": "9f2c41d0e5a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2",
        "media_type": "text/plain",
        "url": "/api/factory/builds/5b0c4f6e-…/sidecars/link.map?expires=1793025060&sig=…"
      }
    }
  },
  "upload_url": "/api/factory/tasks/7c9e6679-7425-40de-944b-e07fc1f90ae7/payload?expires=1793025060&sig=…",
  "actor": { "type": "user", "id": "f140266c-…", "name": "admin" }
}
```

| Field | Meaning |
|---|---|
| `task_id`, `operation_id`, `session_id`, `build_id` | The `load` or `unload` task, its operation, its session, and the session's build id. |
| `deadline` | When core stops waiting for the reply. |
| `action` | `"add"` or `"remove"`. |
| `commands`, `ops` | The commands being added or removed in this task, in schema order, by `id` and by `op`. |
| `current_commands`, `current_ops` | The commands the minion currently reports having, by `id` (where known to the schema) and by `op`. |
| `target`, `platform` | The session's build target and platform. |
| `os`, `arch`, `hello_version`, `hello_x` | What the minion reported in its latest [`hello`](../minion-messages/sessions/#hello) (`os`, `arch`, optional `version`, optional `x`). |
| `build` | Context from the build that produced the minion: `schema_version`, `factory_version`, non-file `values`, any [`artifact_metadata`](../minion-build/#artifact-descriptor-and-metadata) the build reported, and any [`sidecars`](../minion-build/#build-sidecars) (each with a signed download `url` valid until `deadline + 1m`). Available even if the build record or its artifact was later deleted. |
| `upload_url` | Signed HTTP `PUT` path on core (valid until a minute past `deadline`, capped at core's artifact size limit) where the factory uploads a payload larger than 16 KiB. |
| `actor` | Who queued the `load` or `unload` task. |

### Reply `payload`

Small inline payload (16 KiB at most):

```json
{
  "payload": "<base64, up to 16 KiB>"
}
```

Uploaded payload (larger than 16 KiB, `PUT` to `upload_url` with
`Content-Length` before replying):

```json
{
  "payload_uploaded": true
}
```

No payload bytes needed (for example, a `remove` hook that validated or logged
the removal and leaves the minion to drop the `ops` by number):

```json
{}
```

- `payload` and `payload_uploaded: true` are mutually exclusive.
- Core never interprets the payload bytes: their format (a single multi-op
  archive, a table of `(op, code)` entries, a reflective library, bytecode or
  script source) is entirely between the factory and its minions.
- **Compatibility across factory upgrades.** A session opened by an older build
  may ask a newer factory release to load a newly added command. The factory
  checks `build.factory_version`, `build.artifact_metadata`, `hello_version` or
  `hello_x` and replies with `validation_failed` (with an explanation for the
  operator) when the running minion's loader ABI cannot run the module.

## Console, UI and API

`load` and `unload` are core's own commands (alongside `help`, `rehello`,
`max_tasks`, `connect` and `disconnect`); no factory declares them in
`commands` or `factory_commands`.

| Command | Available when | Arguments | Effect |
|---|---|---|---|
| `load <command…>` | Session's build has `command_loader` on, and the target has at least one command with `add: true` | One or more command `id`s | Prepares (via the factory) and delivers `command_ctl` (`add`) to the minion. |
| `unload <command…>` | Session's build has `command_loader` on, and the target has at least one command with `remove: true` | One or more command `id`s | Optionally prepares (when `remove_prepare` is `true`) and delivers `command_ctl` (`remove`) to the minion. |

- **Task history.** Every `load` and `unload` is a task of the session, showing
  who queued it, factory preparation, file transfer progress (when chunked),
  and the minion's output or error message. Stopping the task cancels an
  in-progress factory wait or minion transfer (`cancel`).
- **In the session UI.** The session's **Commands** view lists what the minion
  currently holds (marking `required`, built-in and dynamically loaded
  commands, with **Unload** where `remove` is `true`), what else the factory's
  latest schema offers for the session's target and platform (with **Load**
  where `add` is `true`), and any `Adding…` or `Removing…` tasks in flight.
- **No overlap per command.** Core refuses queuing a `load` for a command the
  minion already holds, an `unload` for one it does not hold, or a second
  `load` / `unload` touching a command that already has an unfinished `load` or
  `unload` task on the session.

## Composites, actions and active tasks

- **Views and actions follow the minion's active commands.** Views driven by
  [actions](../task-results-and-actions/) — the file browser, registry browser,
  process list, tunnels, delegates and connection controls — light up as soon
  as `command_update` reports a command serving that action, and turn off when
  the last command serving it is unloaded.
- **Op-less composites.** An op-less [`composite`
  command](../task-outsourcing/#a-composite-command) becomes available on a
  session whenever the minion holds every command in its `uses[]`, and
  unavailable as soon as any of them is unloaded.
- **Loading a composite.** Asking `load` to add a composite command (with or
  without an `op` of its own) automatically includes any missing commands from
  its `uses[]` in the batch; if any missing dependency has effective `add:
  false`, core refuses the `load` at once, naming the static dependency.
- **Unloading a busy command.** Core refuses `unload` when any command in the
  batch has an unfinished task on the session — a running command, an open
  tunnel or delegate, or an active composite task using it — telling the
  operator to stop that task first. Because the minion owns its execution state,
  the minion also refuses unloading an `op` still executing on the host.

## Design notes

- **The minion owns its command set.** A load can fail half-way through a
  batch, a process crash on a persisted session wipes everything that lived in
  RAM, and a minion may unload idle modules on its own timer. Having the minion
  report its full `op` list in `hello` and `command_update` — rather than core
  flipping flags when tasks end — keeps one source of truth, identical to
  [`connections` and `connection_update`](../minion-messages/sessions/#connections).
- **`remove_prepare` is opt-in.** Most loaders free a command by `op` number
  alone, and an operator unloading a sensitive capability from memory should
  not be blocked when every instance of that factory is offline. Factories that
  genuinely need a custom teardown stub or unhook payload opt in with
  `remove_prepare: true`.
- **A dedicated wire item (`command_ctl`), not a synthetic command `op`.**
  Using item `34` keeps the entire `1..65535` `op` space for the factory's own
  commands, bypasses `get_tasks` and `max_tasks` (so commands can be loaded or
  unloaded while task slots are full or paused at `0`), and still reuses
  `task-id` for `ack`, `cancel`, `result` and pull-based `chunk` transfers over
  small-message channels.
