---
title: "Task Processing"
---

A command of a factory's build schema may declare **preprocess** and
**postprocess** steps: the factory's own code, in the factory module, runs
before the task goes to the minion, preparing what the minion gets, and after
the minion's result arrives, turning what the minion returned into the task's
output, data and files.

The command is still an ordinary command of the minion: built in with an
`op`, picked in a build, and sent on the wire as a single task. The minion
knows nothing of the processing around it. A command may declare `preprocess`
alone, `postprocess` alone, or both:

- **Preprocess** reads what the operator gave — the task's args, its input
  file, and the secrets of any credentials it names — and produces the args
  and files the minion actually receives, or fails the task before anything
  goes out. When what an operator fills in differs from what the minion reads
  on the wire (an object file, entry name and typed arguments packed into one
  binary blob), the command declares `wire_params` beside its operator
  `params`, and `preprocess` bridges the two. When the command also declares
  `postprocess`, `preprocess` may leave `ctx` bytes in core for `postprocess`
  to read (a symbol map, offsets, a per-task key) that never cross to the
  minion.
- **Postprocess** reads what the minion sent back — its `ok`, `err`, `exit`,
  raw `out` bytes, `data` and `files`, plus any `ctx` `preprocess` left — and
  produces the task's final `ok`, `err`, `exit`, `out`, `data` and `files`. A
  minion can return compact binary bytes or host-encoded output and keep no
  encoder for core's result shapes; the factory parses and shapes it in core's
  stead, and changing how it is parsed needs no new minion.

| Capability | Runs on | Subtasks | Wire args | Result | Contract |
|---|---|---|---|---|---|
| Plain command | the minion | none | the operator's `params`, numbered | the minion's | [Minion Build](../minion-build/#commands) |
| **Processed command** (`preprocess` / `postprocess`) | factory → minion → factory | none (1 call before, 1 after at most) | `params`, or `wire_params` made by `preprocess` | the minion's, or replaced by `postprocess` | this page |
| Composite command (`composite`) | factory ↔ minion (multi-step) | other commands in `uses` | `own_op` args in `params` | `own_op`'s, or the composite's when it has no `op` | [Task Outsourcing](../task-outsourcing/) |
| Factory command (`factory_commands`) | the factory alone | none | none (never goes to a minion) | the factory's | [Factory Commands](../factory-commands/) |

```mermaid
sequenceDiagram
    participant O as Operator
    participant C as Core
    participant F as Factory
    participant M as Minion
    O->>C: queue run-object (preprocess and postprocess)
    C->>F: factory.preprocess: operator args, input file link, upload link
    F->>C: PUT packed payload at upload link
    F-->>C: wire args (packed file id) and ctx (symbol table)
    C->>M: task: op 52, wire args by wire_params num
    M->>C: result: raw binary out, done
    C->>F: factory.postprocess: raw result, ctx, upload link
    F-->>C: ok, decoded table data, clear raw out
    C->>O: task done, structured table result
```

## Declaring `preprocess` and `postprocess`

A factory declares them on a command of its [build
schema](../minion-build/#commands):

```json
{
  "id": "run-object",
  "op": 52,
  "label": "Run an object file",
  "preprocess": true,
  "postprocess": true,
  "result": "table",
  "params": [
    { "key": "object", "type": "file", "label": "Object file", "required": true, "accept": [".o", ".obj"] },
    { "key": "entry", "type": "string", "label": "Entry function", "default": "go" },
    { "key": "args", "type": "string_list", "label": "Arguments" }
  ],
  "wire_params": [
    { "key": "pack", "num": 1, "type": "file", "label": "Packed payload", "required": true }
  ]
}
```

| Field | Meaning |
|---|---|
| `preprocess` | Optional. `true`: core calls the factory (`factory.preprocess`) before queuing the task for the minion. |
| `postprocess` | Optional. `true`: core calls the factory (`factory.postprocess`) once the minion sends the task's `done` part, before ending the task. |
| `wire_params[]` | Optional, with `preprocess` alone. The params the minion actually reads on the wire: field specs as a command's `params`, each with a `num` (1 to 65 535, unique in `wire_params`), one `file` at most, and no `stream` or `when`. Without `wire_params`, the minion reads `params`. |
| `api_scopes[]` | Optional (draft, [Factory API Access](../factory-api/#permission-scopes)). Permission tags granting `factory.preprocess` and `factory.postprocess` a short-lived `api_token` (`lgf_…`) to read the session, its build or the operation, and write findings, wiki pages or task-board items in the session's operation. |

- **An `op` is required.** `preprocess` and `postprocess` wrap a minion
  command's `op`; a command with no `op` is a [composite](../task-outsourcing/)
  or a [factory command](../factory-commands/).
- **Not a composite.** A command declares `composite` or
  `preprocess`/`postprocess`, never both. A composite's subtasks *may* target a
  command that declares `preprocess` or `postprocess`: core runs that
  command's hooks as it does for an operator's task, and since hooks queue no
  subtasks, nothing nests.
- **No tunnels, delegates or live streams.** Neither `preprocess` nor
  `postprocess` may be declared on a tunnel or delegate command (`opens`,
  `serves`, or those actions). `postprocess` also excludes commands whose
  results stream live while the task runs: `stream_file`, `event_sequence`
  and `media_stream`. `preprocess` without `wire_params` may appear on a
  command with a `stream` param: the stream stays bound to the task and goes
  to the minion unchanged.
- **`params` versus `wire_params`.**
  - **Without `wire_params`**, `params` are both what the operator fills in
    and what the minion reads: every param has a `num` (save core's own action
    params), as on a plain command. `preprocess` receives the resolved `args`
    by `params` key and returns replacement `args` by `params` key (or omits
    `args` to send them unchanged).
  - **With `wire_params`**, `params` are for operators, the UI, the console
    and the APIs alone: they carry **no `num`**, since nothing of `params`
    goes on the wire, and take no `stream`. `wire_params` are for the minion
    alone: the UI and `help` show `params` as how the command is called, while
    core validates `preprocess`'s output against `wire_params` and encodes it
    by `wire_params`' `num`.
  - **Numbering rule ([Architecture Rules](../../contributing/architecture-rules/), 7).**
    Every `num` in `wire_params` belongs to that wire param for good, as a
    plain command's `num` in `params` does: removing or renaming a wire param
    needs a new schema `version`. Operator-only `params` (when `wire_params`
    is present) carry no `num`; adding one with a default, or changing how
    `preprocess` packs them into the same `wire_params`, needs no new minion
    and no new `version`.
- **Actions work as usual.** A command with an
  [action](../task-results-and-actions/#running-an-action) (`list_dir`,
  `read_file`, `processes`, `screenshot`, `download_file`, `upload_file`,
  `delete_path`, and the rest save tunnels, delegates and `stream_file`)
  takes the action's params in `params` and declares the action's `result`.
  With `postprocess`, what `postprocess` returns is what core checks against
  that `result` and feeds to views such as the [file browser](../file-browser/)
  and [registry browser](../registry-browser/).
- **A schema that declares `preprocess` or `postprocess` needs a factory that
  serves it**: `factory-core` refuses to start when a command with
  `preprocess` has no `Preprocessor`, or one with `postprocess` has no
  `Postprocessor`.
- **Changing a hook's code needs no new minion**: the code lives in the
  factory module and runs for sessions of builds already deployed.

## A task's life

1. **Queued** as any task: by an operator in the console, the web app or the
   APIs, by core for an action, or by a composite as a subtask. Core checks
   the args against `params`, fills in defaults, and takes any [task
   file](../task-results-and-actions/#task-files) `params` name. A
   [scheduled](../minion-messages/tasks-and-results/#scheduled-tasks) task or
   one [awaiting
   approval](../minion-messages/tasks-and-results/#tasks-awaiting-approval)
   waits in core first, untouched, until its time or approval.
2. **Preprocessing** (`PREPROCESSING`), when `preprocess` is `true`: the task
   waits in core while core calls `factory.preprocess`, taking none of the
   minion's room ([Max
   tasks](../minion-messages/tasks-and-results/#max-tasks)). From the reply
   core validates the wire args (against `wire_params`, or `params` when
   there are none), prepares any file offer and credentials for the wire,
   encodes the CBOR wire args by `num`, keeps `ctx` when given, and moves the
   task to `QUEUED`. When `preprocess` changed the args or used `wire_params`,
   core keeps both the operator's `args` and the `wire_args` sent to the
   minion, and the task view shows both. Without `preprocess`, step 1 moves
   straight to `QUEUED`.
3. **On the minion** (`QUEUED` → `SENT` → `RUNNING`): core sends the task as
   an ordinary task ([Tasks](../minion-messages/tasks-and-results/#tasks)).
   - When `postprocess` is `false`, result parts show as they arrive, and the
     minion's `done` part ends the task (`DONE`) at once.
   - When `postprocess` is `true`, core collects the minion's result parts in
     raw form (within a task's 4 MiB output and data budget, answering `ctx`
     with `resume` as usual) and **holds them back** from the task's view, the
     file browser and the registry browser while the minion runs: raw bytes or
     unshaped maps meant for the factory do not appear half-way through, and
     core does not check the minion's parts against `result`.
4. **Postprocessing** (`POSTPROCESSING`), when `postprocess` is `true` and the
   minion's `done` part has arrived (whether the minion reported `ok: true`
   or `ok: false`): the task no longer counts against the minion's `max_tasks`
   room, and core calls `factory.postprocess` with what the minion returned
   and any `ctx` from `preprocess`.
5. **Ended** (`DONE`): core writes the task's final `ok`, `err`, `exit`,
   `out`, `data` and `files` from `postprocess`'s reply (keeping what the
   minion sent wherever the reply leaves a field alone), checks the final
   `data` against the command's `result` (keeping and flagging data that does
   not fit, as for any task), updates the file browser and registry browser
   when the command's result or action feeds them, drops any temporary files
   not kept on the task, and clears `ctx`.

- **When `postprocess` does not run.** If the task fails before or without a
  `done` part from the minion — refused in `preprocess`, too large for the
  connection's `max_message`, lost by the minion on `reack`, or stopped by an
  operator — there is no completed minion result to transform: core ends the
  task `FAILED` or `CANCELLED` without calling `factory.postprocess`.

### Stopping

- **During `PREPROCESSING`**: the task ends `CANCELLED` in core at once.
  Nothing ever goes to the minion, and if an in-flight `factory.preprocess`
  reply arrives afterwards, core discards it and drops any file it uploaded.
- **While `QUEUED`, `SENT` or `RUNNING` on the minion**: core cancels the task
  as any minion task
  ([Cancelling a task](../minion-messages/tasks-and-results/#cancelling-a-task)).
  Once cancelled, `factory.postprocess` is not called.
- **During `POSTPROCESSING`**: the minion's part is already over; the task
  ends `CANCELLED` in core at once, and any late `factory.postprocess` reply
  is discarded.

## The calls

Over the control plane: core calls the factory on its `rpc_queue`
(`logos.factory.rpc.<instance>`), as it calls it for builds, management and
composites, with `factory.preprocess` and `factory.postprocess`, request and
reply in the [AMQP envelope](../amqp-envelope/).

| `type` | Direction | Summary |
|---|---|---|
| `factory.preprocess` | core → factory | Prepare a task's wire args (and optional `ctx`) before it goes to the minion. |
| `factory.postprocess` | core → factory | Produce a task's final output, data, status and files from what the minion returned. |

### `factory.preprocess`

:::note[Status]
`operation_id`, `api_token` and `api_scopes` in the unified call header below
are part of [Factory API Access](../factory-api/) (draft, not built yet).
:::

Request `payload`:

```json
{
  "task_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "operation_id": "6a1f3c0e-2d4b-4e8f-9a7c-5b3d1e0f2a9c",
  "session_id": "1b4e28ba-2fa1-41d2-883f-0016d3cca427",
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "deadline": "2026-11-20T14:30:10Z",
  "command": "run-object",
  "args": {
    "object": "a3f1c8d0-6b2e-4f9a-8c1d-2e3f4a5b6c7d",
    "entry": "go",
    "args": ["whoami", "/all"]
  },
  "actor": { "type": "user", "id": "f140266c-…", "name": "admin" },
  "target": "agent",
  "platform": "windows/amd64",
  "os": "windows",
  "arch": "amd64",
  "files": {
    "a3f1c8d0-6b2e-4f9a-8c1d-2e3f4a5b6c7d": {
      "id": "a3f1c8d0-6b2e-4f9a-8c1d-2e3f4a5b6c7d",
      "name": "whoami.x64.o",
      "size": 14896,
      "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
      "url": "/api/factory/tasks/7c9e6679-7425-40de-944b-e07fc1f90ae7/files/a3f1c8d0-6b2e-4f9a-8c1d-2e3f4a5b6c7d?expires=1795185070&sig=…"
    }
  },
  "upload_url": "/api/factory/tasks/7c9e6679-7425-40de-944b-e07fc1f90ae7/files?expires=1795185070&sig=…"
}
```

| Field | Meaning |
|---|---|
| `task_id`, `operation_id`, `session_id`, `build_id` | The task, its operation, its session, and the session's build id ([Unified task call header](../factory-api/#unified-task-call-header)). |
| `deadline` | When core stops waiting for the answer: the call's timeout after it was sent. Its links and `api_token` last until a minute past it. |
| `command`, `args` | The command's `id`, and the task's args by `params` key, defaults filled in. A `file` param holds the file's id; a `credential` or `credential_list` param holds the credential id(s). |
| `actor` | Who queued the task; absent for a task core queued itself. |
| `target`, `platform` | The build's target and platform (`windows/amd64`, `any/any`). |
| `os`, `arch` | What the session's minion reported in its [`hello`](../minion-messages/sessions/#hello) (`arch` absent when the minion did not report one). |
| `files` | Every file `args` names, by id, each `{id, name, size, sha256, url}` with a signed link to fetch it whole. Absent when `args` names no file. |
| `credentials` | Every credential `args` names, by id, with its secret values ([What a module gets](../credentials/#what-a-module-gets)). Absent when `args` names none. For this call alone: never logged, kept or echoed ([Trust](#trust)). |
| `sidecars` | Any [build sidecars](../minion-build/#build-sidecars) of the session's build, by key, each `{filename, size, sha256, media_type, url}` with a signed link to fetch it whole. Absent when the build produced none. |
| `upload_url` | Where the factory may `PUT` a file for the task ([Files and credentials](#files-and-credentials)). |
| `api_token`, `api_scopes` | Present when the command declares [`api_scopes`](../factory-api/#declaring-api_scopes) and at least one scope is granted: a short-lived `lgf_…` bearer token for core's API in `operation_id`, and the effective scopes it grants. |

Reply `payload`:

```json
{
  "args": {
    "pack": "d4f9a1c2-5b3e-4c7d-8e9f-0a1b2c3d4e5f"
  },
  "ctx": "eyJzeW1ib2xzIjp7IjEiOiJHZXRVc2VyTmFtZVcifX0="
}
```

| Field | Meaning |
|---|---|
| `args` | Optional. The args to send to the minion, by `wire_params` key when the command declares `wire_params`, else by `params` key. When omitted and the command has no `wire_params`, core sends the task's own `args` unchanged; with `wire_params`, omitted means `{}` (valid only when every required wire param has a default). |
| `ctx` | Optional, only when the command also declares `postprocess`. Base64 bytes (64 KiB at most) core keeps on the task and passes back in `factory.postprocess`; never sent to the minion. |

- **Core checks `args`** as it checks an operator's: against `wire_params` (or
  `params`), defaults filled in, `file` ids naming either the task's own input
  file or a file the factory uploaded for the task, `credential` ids naming
  credentials of the operation (either from the task's args or resolved in the
  operation), and connection/removal checks where an action applies. A reply
  whose `args` fail validation, or that gives `ctx` when `postprocess` is not
  declared, ends the task `FAILED`, saying why.
- **An `error` reply** (such as `preprocess_failed` when the factory's code
  rejects the input) ends the task `FAILED` with its message before anything
  is sent to the minion, save for transient instance codes (`busy`,
  `validation_failed`, `unsupported_version`), which pass the call to another
  instance ([Which instance answers](#which-instance-answers)).

### `factory.postprocess`

Request `payload`:

```json
{
  "task_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "operation_id": "6a1f3c0e-2d4b-4e8f-9a7c-5b3d1e0f2a9c",
  "session_id": "1b4e28ba-2fa1-41d2-883f-0016d3cca427",
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "deadline": "2026-11-20T14:30:25Z",
  "command": "run-object",
  "args": {
    "object": "a3f1c8d0-6b2e-4f9a-8c1d-2e3f4a5b6c7d",
    "entry": "go",
    "args": ["whoami", "/all"]
  },
  "wire_args": {
    "pack": "d4f9a1c2-5b3e-4c7d-8e9f-0a1b2c3d4e5f"
  },
  "actor": { "type": "user", "id": "f140266c-…", "name": "admin" },
  "target": "agent",
  "platform": "windows/amd64",
  "os": "windows",
  "arch": "amd64",
  "ctx": "eyJzeW1ib2xzIjp7IjEiOiJHZXRVc2VyTmFtZVcifX0=",
  "upload_url": "/api/factory/tasks/7c9e6679-7425-40de-944b-e07fc1f90ae7/files?expires=1795185085&sig=…",
  "result": {
    "ok": true,
    "out": "AQAAAAVhbGljZQAAAARXSFNH",
    "truncated": false,
    "incomplete": false
  }
}
```

| Field | Meaning |
|---|---|
| `task_id`, `operation_id`, `session_id`, `build_id`, `deadline`, `command`, `args`, `actor`, `target`, `platform`, `os`, `arch`, `sidecars`, `upload_url`, `api_token`, `api_scopes` | As in `factory.preprocess` ([Factory API Access](../factory-api/)). |
| `wire_args` | Present when `preprocess` changed the args or the command declares `wire_params`: the resolved args sent to the minion, by `wire_params` (or `params`) key. |
| `ctx` | The bytes `factory.preprocess` left on the task, base64; absent when there are none. |
| `result` | What the minion returned, below. |

`result`:

| Field | Meaning |
|---|---|
| `ok`, `err`, `exit` | As the minion's `done` part gave them ([Results](../minion-messages/tasks-and-results/#results)). |
| `out`, `out_url` | The minion's raw output bytes (`out` joined in `seq` order): inline (base64) when 16 KiB or less; `out_url`, a signed link to the raw bytes, when larger. |
| `data`, `data_url` | What the minion's parts carried in `data`, as JSON: joined by the command's `result` when the parts fit its shape, else the minion's own JSON map (or an array of the parts' maps, in `seq` order, when several parts carried `data`), inline up to 16 KiB or `data_url` when larger. |
| `files[]` | The files the minion sent core for the task (a download's, a screenshot's), each `{id, name, size, sha256, url}` with a signed link to fetch it whole. |
| `truncated`, `incomplete` | As the minion's parts left them: output and data past the 4 MiB task budget, or a missing `seq` before `done`. |

Reply `payload`:

```json
{
  "ok": true,
  "clear_out": true,
  "data": {
    "columns": ["User Name", "Domain"],
    "rows": [["alice", "WHSG"]]
  }
}
```

| Field | Meaning |
|---|---|
| `ok` | Whether the task succeeded (`true` or `false`). |
| `err` | Required when `ok` is `false` (absent when `ok` is `true`): what went wrong, 1,000 bytes at most. |
| `exit` | Optional. Process exit code on the finished task; when omitted and `clear_exit` is not set, keeps the minion's `exit` if any. |
| `clear_exit` | Optional. `true`: clears any `exit` the minion sent. |
| `out`, `out_file`, `clear_out` | Optional (at most one). `out` (base64, up to 16 KiB) or `out_file` (id of a file the factory put at `upload_url`, which core reads as the task's output and drops) replaces the task's output; `clear_out: true` drops the minion's raw output leaving none; when none of the three is set, the minion's `out` stays. |
| `data`, `data_file`, `clear_data` | Optional (at most one). `data` (a JSON object, up to 16 KiB) or `data_file` (id of a JSON file the factory put at `upload_url`, read and dropped) replaces the task's structured data; `clear_data: true` drops the minion's `data` leaving none; when none of the three is set, the minion's `data` stays. |
| `files` | Optional. List of file ids (32 at most, each once), naming files from `result.files` and/or files the factory put at `upload_url`. When present (`[]` clears, `[…]` sets), sets the task's result files in that order, and core drops any unkept files; when omitted, the minion's `result.files` stay. |

- **Pass-through is effortless**: returning `{"ok": result.ok, "err": result.err}`
  leaves the minion's `out`, `data`, `exit` and `files` untouched.
- **Result shape check**: core checks the final `data` (whether replaced by
  `postprocess` or kept from the minion) against the command's `result`: data
  that does not fit is kept and flagged (`dataProblem`), as on any minion task.
- **Task budget**: the final `out` and `data` share a task's 4 MiB budget, as
  a minion's parts do; past it, core truncates `out` or drops `data` and marks
  `truncated`.
- **An `error` reply** (such as `postprocess_failed`, or an invalid reply)
  ends the task `FAILED` with its message; transient instance codes (`busy`,
  `validation_failed`, `unsupported_version`) pass the call to another
  instance.

## What travels, and how

As in [Task Outsourcing](../task-outsourcing/#what-travels-and-how) and
[Factory Commands](../factory-commands/), the broker carries only small
control payloads ([Architecture Rules](../../contributing/architecture-rules/),
10):

- **16 KiB inline** (`MaxProcessInline`): `result.out` and `result.data` in
  `factory.postprocess`, and `out` and `data` in its reply, travel inline up
  to 16 KiB each.
- **Signed HTTP links** on core's address for anything larger and for all
  files: `files[*].url`, `result.out_url`, `result.data_url`,
  `result.files[*].url` and `upload_url`, signed for that task and valid until
  a minute past the call's `deadline`.

## Files and credentials

- **Uploading a file for the task**: a `PUT` to `upload_url` with
  `Content-Length` and its plain file name (`Logos-File-Name`, 1 to 255 bytes,
  no `/` or `\`), as in `factory.compose` and `factory.command`. Core verifies
  the upload and answers `201 Created` with the `BuildFile` (`{id, name, size,
  sha256, media_type}`).
  - In `factory.preprocess`, a file id put at `upload_url` may be named by a
    `file` param in the reply's `args` (sent to the minion as a `file-offer`).
    If the reply replaces the operator's input file with a packed one, core
    keeps the packed file for the minion's transfer and cleans up unreferenced
    staging files once the task ends.
  - In `factory.postprocess`, a file id put at `upload_url` may be named as
    `out_file` or `data_file` (core reads its bytes into the task's output or
    data and drops the file) or listed in `files` (core keeps it as one of the
    task's downloadable result files, shown in the task's Files view and
    GraphQL `files`, as a minion's download or a factory command's file is).
- **Credentials in `preprocess`**: core resolves only the credentials named in
  the task's `params` (64 at most, `MaxGivenCredentials`) and hands them in
  `credentials` so `preprocess` can format or pack them when `wire_params`
  carries a packed payload instead of a `credential` field. When `wire_params`
  (or `params` without `wire_params`) itself has a `credential` param, core
  resolves and sends that credential on the wire as usual. `factory.postprocess`
  never receives `credentials`.

## Which instance answers

Core routes each call to an active, registered instance of the build's factory
kind whose current build schema declares `preprocess` (for
`factory.preprocess`) or `postprocess` (for `factory.postprocess`) on that
command, whatever schema version the build was made with, picking the eligible
instance with the fewest calls waiting:

- **Pinned development builds**: a session whose build was pinned to a
  [development instance](../module-lifecycle/#moduleregister) routes its calls
  to that instance alone, and no other session's calls go to a development
  instance.
- **Deleted build records**: because neither `factory.preprocess` nor
  `factory.postprocess` requires the original `factory.build` request, both
  hooks continue to work on open sessions even after their build record has
  been deleted ([Session lifetime](../minion-messages/sessions/#session-lifetime)).
- **`busy`, `validation_failed` or `unsupported_version`**: core tries the
  next eligible instance (or retries shortly when all are busy or being
  upgraded).
- **Draining** an instance stops new builds on it, not its `preprocess` and
  `postprocess` calls.

## When the factory does not answer

A call to a missing queue returns at once (mandatory), and core tries another
instance; a call that times out (10 s) is retried across eligible instances.
Because both calls are idempotent for a given task phase, core accepts the
first valid answer and ignores late duplicates. While no instance answers, the
task shows that it is waiting on its factory and since when; after 10 minutes
without an answer, core ends the task `FAILED`.

## Mechanics by connection kind

- **`reverse-call`**:
  - **`preprocess`**: core starts `factory.preprocess` as soon as the task is
    queued, without waiting for a check-in, so for most check-in intervals the
    task is already `QUEUED` before the minion next polls. If the minion checks
    in while `factory.preprocess` is in flight, core replies with a short
    [`poll`](../minion-messages/tasks-and-results/#coming-back-sooner) (within
    1 s) so the minion picks the task up right after the decision lands.
  - **`postprocess`**: when a check-in delivers the task's `done` part, the
    minion's work on that task is finished and `postprocess` never queues work
    back to the minion, so **core does not hold the check-in reply** — it
    answers the minion at once and runs `factory.postprocess` asynchronously.
- **Persistent kinds (`reverse-persistent`, `bind-persistent`)**: core pushes
  the task as soon as `factory.preprocess` moves it to `QUEUED`.
- **`bind-call`**: core dials the target only once `factory.preprocess` has
  moved the task to `QUEUED`, never opening an idle connection while the
  factory is still preparing the payload.

## A factory's code

`factory-core` takes each command's hooks in `factory.Config` as
`Preprocessors` and `Postprocessors`, keyed by command `id`:

```go
err := factory.Run(ctx, factory.Config{
    Config:         module.Config{AMQPURL: broker, Identity: id},
    Build:          &schema,
    Builder:        builder,
    Preprocessors:  map[string]factory.Preprocessor{"run-object": runObject{}},
    Postprocessors: map[string]factory.Postprocessor{"run-object": runObject{}},
    CoreURL:        coreURL,
})
```

- **Quick and stateless**, like `Compose`: `Preprocess` and `Postprocess` get a
  context that ends a second before the call's `deadline`, share the instance's
  decision concurrency pool (`MaxConcurrentDecisions`, 4 by default, answering
  `busy` past it so builds and management keep their room), and keep nothing in
  memory between calls — what `Postprocess` needs from `Preprocess` travels in
  `ctx`.
- **Automatic large-output staging**: when `Postprocess` returns `Out` or
  `Data` larger than 16 KiB, `factory-core` uploads it to `upload_url` as
  `out_file` or `data_file` automatically.
- **Checked before replying**: `factory-core` validates the reply and answers
  `invalid_hook_reply` on a contract mistake, `preprocess_failed` /
  `postprocess_failed` when the hook returns an error, and `panic` on a panic.

A single type implementing both `Preprocessor` and `Postprocessor` for
`run-object`:

```go
type objectCtx struct {
    Symbols map[uint32]string `json:"symbols,omitempty"`
}

func (runObject) Preprocess(ctx context.Context, c factory.PreprocessCall) (factory.PreprocessResult, error) {
    f, ok := c.File("object")
    if !ok {
        return factory.PreprocessResult{}, errors.New("missing object file")
    }
    raw, err := c.ReadFile(ctx, f)
    if err != nil {
        return factory.PreprocessResult{}, err
    }
    entry, _ := c.Args["entry"].(string)
    argv, _ := c.StringList("args")

    blob, symbols, err := packObject(c.Arch, raw, entry, argv)
    if err != nil {
        return factory.PreprocessResult{}, err // fails the task before dispatch
    }
    packed, err := c.PutFile(ctx, "payload.bin", "application/octet-stream", bytes.NewReader(blob))
    if err != nil {
        return factory.PreprocessResult{}, err
    }
    return factory.PreprocessResult{
        Args: map[string]any{"pack": packed.ID},
    }.WithCtx(objectCtx{Symbols: symbols}), nil
}

func (runObject) Postprocess(ctx context.Context, c factory.PostprocessCall) (factory.PostprocessResult, error) {
    if !c.Result.OK {
        var meta objectCtx
        _ = c.ReadCtx(&meta)
        return factory.PostprocessFail(formatError(c.Result.Err, meta.Symbols)), nil
    }
    raw, err := c.Out(ctx)
    if err != nil {
        return factory.PostprocessResult{}, err
    }
    table, err := decodeTable(raw)
    if err != nil {
        return factory.PostprocessResult{}, fmt.Errorf("decode output: %w", err)
    }
    return factory.PostprocessOK().ClearOut().WithData(table), nil
}
```

In tests, `factorytest.Preprocess` and `factorytest.Postprocess` run one call
in process with the same validation `factory.Run` performs.

## Limits

| What | Limit |
|---|---|
| `ctx` passed from `preprocess` to `postprocess` | 64 KiB |
| `result.out` and `result.data` inline in `factory.postprocess` | 16 KiB each; larger, by link (`out_url`, `data_url`) |
| `out` and `data` inline in `factory.postprocess` reply | 16 KiB each; larger, as a file put at `upload_url` (`out_file`, `data_file`) |
| `err` in `factory.postprocess` reply | 1,000 bytes |
| `files` in `factory.postprocess` reply | 32 files |
| A file the factory puts at `upload_url` | `MINION_FILE_MAX_SIZE` (2 GiB by default), as an operator's task file |
| Final `out` and `data` on the task | 4 MiB shared, as any minion task |
| A call's timeout | 10 s, the control plane's default |
| No answer from the factory, then the task fails | 10 minutes |
| Concurrent calls in a `factory-core` instance | `MaxConcurrentDecisions` (4 by default, shared with `factory.compose`) |

## Trust

- **Small inline, bulk and files over HTTP(S).** Only small metadata and up to
  16 KiB of inline output or data cross the broker; input files, packed
  payloads, large output and result files move directly between the factory and
  core over signed HTTP(S) links ([Architecture
  Rules](../../contributing/architecture-rules/), 10).
- **Secrets stay off logs and results.** Credentials passed to
  `factory.preprocess` follow [Architecture Rule
  9](../../contributing/architecture-rules/): never logged, never stored in
  `ctx` unless needed for `postprocess` and never echoed into `out`, `data` or
  `files`.
- **Checked like an operator's input.** Wire args returned by `preprocess`,
  files uploaded at `upload_url`, and `data` returned by `postprocess` pass
  core's schema, size, SHA-256 and result-shape checks before reaching the
  minion or the task views.

## In the protocol package

`logos-golang-protocol`'s `protocol` package:

| Go | What |
|---|---|
| `BuildCommand.Preprocess`, `.Postprocess`, `.WireParams`, `.EffectiveWireParams` | Schema declaration and wire-param lookup (`WireParams` when set, else `Params`). `ValidateBuildSchema` checks mutual exclusion with `Composite`, disallowed tunnel/delegate/live-stream combinations, unnumbered `Params` when `WireParams` is set, and unique `num` in `WireParams`. |
| `TypeFactoryPreprocess`, `PreprocessRequest`, `PreprocessReply` | The `factory.preprocess` call and its reply, with `Validate` and `ValidateFor`. |
| `TypeFactoryPostprocess`, `PostprocessRequest`, `PostprocessInput`, `PostprocessReply` | The `factory.postprocess` call and its reply, with `Validate`. |
| `MaxProcessInline`, `MaxProcessCtx`, `MaxProcessErr`, `MaxProcessFiles`, `ProcessNoAnswer` | The limits above. |

## Design notes

- **Dedicated hooks, not composite commands in disguise.** A composite command
  ([Task Outsourcing](../task-outsourcing/)) is a multi-turn state machine that
  orchestrates other commands of the session as subtasks, with `seq`
  numbering, timers and stop-cleanup rounds, and deliberately keeps its own
  `op`'s wire schema and result untouched. Wrapping a single minion `op` to
  pack its inputs or decode its output needs none of that loop, and *does* need
  what a composite's `own_op` forbids: distinct operator `params` versus
  minion `wire_params`, access to the operator's input `file` and
  `credentials` before dispatch, and replacing raw minion bytes with shaped
  `data`, clean `out` and extracted `files`. Two 1-shot RPCs
  (`factory.preprocess` and `factory.postprocess`) express that directly, make
  zero call on the half a command does not declare, and let composite subtasks
  use processed commands without nesting state machines.
- **`wire_params` beside `params`, only when they differ.** Many preprocessed
  commands keep the same fields and only normalize or enrich values, so
  repeating `params` would be noise: without `wire_params`, `params` serve
  both sides. Where the factory compiles rich operator inputs into a compact
  minion payload, `wire_params` separates what operators type (no `num`, free
  to evolve in the factory) from the numbered fields compiled into the minion
  binary.
- **`ctx` stays in core, off the minion wire.** Packing or obfuscating a task
  in `preprocess` often produces metadata needed to interpret the reply (a
  symbol table, section offsets, a one-time key). Sending that metadata to the
  minion just to echo it back would bloat the frame and expose it on the host;
  keeping up to 64 KiB of `ctx` on the task in core hands it straight to
  `postprocess`.
- **Raw parts held until `postprocess` finishes.** A command with
  `postprocess` treats what the minion sends as an internal format between the
  minion and its factory: streaming raw binary bytes into the console only to
  wipe them a moment later, or rejecting a minion's CBOR part because it is
  not yet in the declared `result` shape, would break the abstraction. Core
  collects the parts within the 4 MiB budget, runs `postprocess` once `done`
  arrives, and only then validates `result`, publishes the output and updates
  the file browser.
- **No check-in hold on `postprocess`.** On `reverse-call`, `factory.compose`
  holds a check-in reply up to 2 s because its decision may queue the next
  subtask into that very reply. `factory.postprocess` never queues work for
  the minion, so core answers the minion's check-in immediately and processes
  the result in the background.
- **Independent of the stored build record.** Like `factory.compose` and
  unlike `factory.command`, neither call carries the stored `factory.build`
  request, so every field core needs lives on the session's build snapshot:
  deleting an old build record never breaks preprocessing or postprocessing on
  sessions already open.
