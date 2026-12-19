---
title: "Factory API Access"
---

A factory's task code — [`preprocess` and `postprocess`](../task-processing/),
a [`composite`](../task-outsourcing/) command, or a
[`factory_command`](../factory-commands/) — and its [`hello_hook`](../hello-hook/)
may read more of the
session, its build or its operation, and record what it found back into the
operation: hosts, credentials, hashes, wiki pages, task-board items, timeline
events and kept files. Rather than packing the whole session and build into
every control-plane message or inventing a second API for factories, every
call carries a slim header of IDs and, when the command or `hello_hook` declares
**`api_scopes`**, a short-lived **bearer token** (`lgf_…`) good for core's
existing [API](../../guides/using-the-api/) (`/api/v1/graphql` and REST)
within that one operation.

```mermaid
sequenceDiagram
    participant O as Operator
    participant C as Core
    participant F as Factory
    participant M as Minion
    O->>C: queue secretsdump (postprocess, api_scopes: credentials:write, hashes:write, wiki:write)
    C->>M: task: op 45
    M->>C: result: raw dump bytes, done
    C->>F: factory.postprocess: IDs, raw result, api_token (lgf_…), api_scopes
    F->>C: POST /api/v1/graphql (Bearer lgf_…, Idempotency-Key): importHashes, createCredentials
    C-->>F: created counts and IDs
    F->>C: POST /api/v1/graphql (Bearer lgf_…): setWikiDocumentContent (APPEND summary)
    C-->>F: ok
    F-->>C: postprocess reply: ok, summary table data, clear raw out
    C->>O: task done, findings and wiki updated as example (via alice)
```

## Unified task call header

Every call core makes to a factory for a task — `factory.preprocess`,
`factory.postprocess`, `factory.compose` and `factory.command` — shares one
header:

```json
{
  "task_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "operation_id": "6a1f3c0e-2d4b-4e8f-9a7c-5b3d1e0f2a9c",
  "session_id": "1b4e28ba-2fa1-41d2-883f-0016d3cca427",
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "command": "secretsdump",
  "args": { "sam": true },
  "actor": { "type": "user", "id": "f140266c-…", "name": "alice" },
  "target": "windows-exe",
  "platform": "windows/amd64",
  "os": "windows",
  "arch": "amd64",
  "upload_url": "/api/factory/tasks/7c9e6679-7425-40de-944b-e07fc1f90ae7/files?expires=1795185085&sig=…",
  "api_token": "lgf_eyJhbGciOi…",
  "api_scopes": ["hashes:read", "hashes:write", "credentials:read", "credentials:write", "wiki:read", "wiki:write"]
}
```

| Field | Present on | Meaning |
|---|---|---|
| `task_id` | all | The task. |
| `operation_id` | all | The operation the session belongs to: what GraphQL queries and mutations take as `operationId`. |
| `session_id` | all | The task's session. |
| `build_id` | all | The session's build id (even after the build record has been deleted). |
| `deadline` | `preprocess`, `postprocess`, `compose` | When core stops waiting for the RPC reply (`factory.command` runs asynchronously and refreshes its token through output reports). |
| `command`, `args` | all | The command's `id`, and the operator's `args` by `params` key, defaults filled in. |
| `actor` | all (when queued by a person or agent) | Who queued the task (`type`, `id`, `name`, and `agent: { id, name }` when queued through an [agent key](../../guides/agents-and-mcp/)). Absent when core queued an action task itself. |
| `target`, `platform` | all | The build's target and platform (`windows/amd64`, `any/any`), from the build or the session's build snapshot. |
| `os`, `arch` | all | What the session's minion reported in its [`hello`](../minion-messages/sessions/#hello) (`arch` absent when none was reported). |
| `files`, `credentials` | `preprocess`, `command` | The input [task files](../task-results-and-actions/#task-files) (each with a signed `url`) and resolved [credentials](../credentials/#what-a-module-gets) named directly by `args`. |
| `sidecars` | when the build produced any | The session's build [sidecars](../minion-build/#build-sidecars), keyed by sidecar slug, each `{ filename, size, sha256, media_type, url }` with a signed download `url` (requires no `api_scopes`; available even after the main artifact or build record was deleted). |
| `upload_url` | all | Signed link (`PUT /api/factory/tasks/:task/files`) to stage files for this task's wire args or result. |
| `api_token` | when effective `api_scopes` is non-empty | Short-lived bearer token (`lgf_…`) for `POST /api/v1/graphql`, the permitted `/api/v1/…` REST routes, and `GET /api/factory/tasks/:task/{session,build}`. Absent when the command declares no `api_scopes` or no scope is granted. |
| `api_scopes` | with `api_token` | The effective [permission scopes](#permission-scopes) granted on `api_token` for this call (with `:write` expanded to include its matching `:read`). |

Each contract adds only what is specific to its step:
- [`factory.preprocess`](../task-processing/#factorypreprocess): nothing else.
- [`factory.postprocess`](../task-processing/#factorypostprocess): `wire_args`, `ctx` and `result` (with inline `out`/`data` or signed `out_url`/`data_url` and `files[]`).
- [`factory.compose`](../task-outsourcing/#the-calls): `seq`, `event`, `commands[]`, `own_op`, `subtasks_under_way`, `subtasks_ended`, `ctx`, `end` / `ends`.
- [`factory.command`](../factory-commands/#factorycommand): nothing else — full `session` and `build` records are fetched on demand with `session:read` and `build:read` instead of travelling inline on the broker.
- [`factory.hello`](../hello-hook/#factoryhello): a session-opening call (`call_id` in place of `task_id`, plus `event`, `hello`, `build`, `conn` and `max_data_bytes`) that mints `api_token` and `api_scopes` under the same mechanism when `hello_hook.api_scopes` is declared.

## Declaring `api_scopes`

A factory declares the scopes a command needs in its [build
schema](../minion-build/#commands), on a command in `commands[]` (one that
declares `preprocess`, `postprocess` or `composite`), on a command in
[`factory_commands[]`](../factory-commands/#a-factory-command), or on
[`hello_hook`](../hello-hook/#declaring-hello_hook) (at the schema or
`minion` target level):

```json
{
  "id": "secretsdump",
  "op": 45,
  "label": "Dump host secrets",
  "postprocess": true,
  "api_scopes": ["credentials:write", "hashes:write", "wiki:write"],
  "params": [
    { "key": "sam", "num": 1, "type": "bool", "label": "Include SAM", "default": true }
  ]
}
```

- **Only where factory code runs.** Core refuses `api_scopes` on a plain
  minion command (one without `preprocess`, `postprocess` or `composite`):
  core never calls the factory for its tasks.
- **Known tags, no duplicates.** Every entry must be one of the tags in
  [Permission scopes](#permission-scopes), at most once; an unknown tag
  refuses the schema (`validation_failed`).
- **`:write` implies `:read` of the same area.** Declaring `hosts:write`
  grants `hosts:read` and `hosts:write` so a hook can check existing hosts
  before writing; declaring both is valid and redundant. `session:read` and
  `build:read` have no `:write` counterpart.
- **Zero privilege by default.** A command that omits `api_scopes` gets no
  `api_token`. It still receives the call header above, any files and
  credentials named in its own `args`, any [build sidecars](../minion-build/#build-sidecars)
  of the session's build, raw `out_url` / `data_url`, and
  `upload_url` for its own task's files.
- **Shown to operators.** The factory's page, the build form, `help` and
  command forms list a command's `api_scopes` so operators see before running
  it that its factory code reads or writes operation records.
- **Changing `api_scopes` needs no new minion** and no new schema `version`:
  core reads `api_scopes` from the instance answering the call (for a
  `factory_command` or op-less `composite`, the latest schema's; for an
  op-bearing command, the answering instance's declaration of that command).

## Permission scopes

Every scope is `<area>:<verb>` (`read` or `write`), confined to the single
operation `operation_id` (and for `session:read` and `build:read`, further
confined to `session_id` and `build_id`):

| Scope | Area | What it grants | GraphQL and REST surface |
|---|---|---|---|
| `session:read` | Session | Read the call's own session (`session_id`): its `hello`, `acting` identity, internal and external `peers`, check-in `sleep`, active and declared connections, unread feedback counts, persisted-session restarts, and session `crypto` metadata ([Reading the session and its build](#reading-the-session-and-its-build)). Never lists other sessions of the operation. | `minionSession(id)` (only `session_id`); `GET /api/factory/tasks/:task/session`; `GET /api/factory/sessions/:session` (`factory.hello` on `claim` / `rehello`) |
| `build:read` | Session's build | Read the session's build (`build_id`): target, platform, `schema_version`, resolved `values` (secret fields included), `commands`, connections, drawn `error_codes`, warnings, the raw `factory.build` `request` (with credentials and build keys), and fresh download links for build `files` and `artifact` (or the session's build snapshot when the build record was deleted). Never lists other builds. | `build(id)` (only `build_id`); `GET /api/factory/tasks/:task/build`, `/artifact`, `/build-files/:file`; `GET /api/factory/sessions/:session/build`, `/artifact`, `/build-files/:file` (`factory.hello`) |
| `hosts:read` | Findings — hosts | List, filter (`search`, `updatedSince`) and read hosts in `operation_id`. | `hosts`, `host` |
| `hosts:write` | Findings — hosts | Create and update hosts in `operation_id`, including bulk creation and parsing tool output into host records. Implies `hosts:read`. No host deletion. | `createHost`, `createHosts`, `updateHost`, `parseHostImport` |
| `credentials:read` | Findings — credentials | List, filter (`search`, `tag`, `type`, `updatedSince`) and read credentials in `operation_id`, **secret material included**, plus tags in use. | `credentials`, `credential`, `credentialTags`, `GET /api/v1/exports/credentials.csv` |
| `credentials:write` | Findings — credentials | Record credentials (single or bulk), update fields/validity/tags, and add comments in `operation_id`. Implies `credentials:read`. No credential deletion. | `createCredential`, `createCredentials`, `updateCredential`, `addCredentialComment` |
| `hashes:read` | Findings — hashes | List, filter and read captured hashes in `operation_id`. | `hashes`, `hash`, `GET /api/v1/exports/hashes.csv` |
| `hashes:write` | Findings — hashes | Create, bulk-import, update and mark hashes cracked in `operation_id`. Implies `hashes:read`. No hash deletion. | `createHash`, `importHashes`, `updateHash`, `markHashCracked` |
| `wiki:read` | Wiki | List the operation's wiki tree, search pages, read Markdown bodies, templates, tags, page types, checklists, blocks, drawings and attachments in `operation_id` (not the global Public wiki unless explicitly linked). | `wikiTree`, `wikiDocuments`, `wikiDocument`, `wikiDocumentMarkdown`, `wikiTemplates`, `wikiTags`, `wikiPageTypes`, `GET /api/v1/wiki/…` |
| `wiki:write` | Wiki | Create pages, write or patch Markdown bodies (`REPLACE`, `APPEND`, `PREPEND`, snippet edit) through the live room, move pages, set tags/templates/checklists/blocks, and upload images or file attachments in `operation_id`. Implies `wiki:read`. No page deletion or trash purge. | `createWikiDocument`, `setWikiDocumentContent`, `editWikiDocumentContent`, `updateWikiDocument`, `moveWikiDocument`, `setWikiTags`, `setWikiTemplate`, `setChecklistAnswer`, `setBlockContent`, `POST /api/v1/wiki/{images,files}` |
| `tasks:read` | Task board | List, filter (`updatedSince`) and read items on the operation's task board. | `tasks`, `task` |
| `tasks:write` | Task board | Create (single or bulk), update, move stage, assign and link items on the operation's task board. Implies `tasks:read`. No task-board deletion. | `createTask`, `createTasks`, `updateTask`, `changeTaskStage`, `setTaskAssignment`, `linkTask` |
| `timeline:read` | Timeline | Read timeline buckets and events of `operation_id`. | `timeline` |
| `timeline:write` | Timeline | Record custom timeline events in `operation_id`. Implies `timeline:read`. | `createTimelineEvent` |
| `files:read` | Operation & minion files | List and download kept operation files (`operation_files`, file groups) and completed `minion_files` (including printable strings) in `operation_id`. | `fileGroups`, `operationFiles`, `operationFile`, `minionFiles`, `minionFileStrings`, `GET /api/v1/operation-files/:id`, `GET /api/v1/minion-files/:id` |
| `files:write` | Operation files | Upload kept files into `operation_id`'s file groups (creating a group on upload; groups created with an `lgf_` token default to `ephemeral=true` unless `ephemeral=false` is passed), rename groups/files, move files between groups, and delete the task's own ephemeral group. Implies `files:read`. No deletion of non-ephemeral or other tasks' groups/files. | `renameOperationFileGroup`, `deleteOperationFileGroup` (own ephemeral group only), `renameOperationFile`, `moveOperationFile`, `POST /api/v1/operation-files` |
| `distribution:read` | File distribution | List distributing channel instances (`distributionChannels`), a file group's distribution strategies (`distributionStrategies`), and delivery records/facets in `operation_id`. | `distributionChannels`, `distributionStrategies`, `distributionRecords`, `distributionRecordFacets` |
| `distribution:write` | File distribution | Create, update, attach/remove files on, and delete file distribution strategies in `operation_id` (e.g. hosting a compiled payload over HTTP with `availableDownloads` / `expiresAt`, and tearing it down in `postprocess`). Implies `distribution:read`. | `createDistributionStrategy`, `updateDistributionStrategy`, `addDistributionStrategyFiles`, `removeDistributionStrategyFiles`, `deleteDistributionStrategy` |

### Never granted to a task token

Whatever `api_scopes` a command declares and whatever role the queuing user
holds, a task token (`lgf_…`) is **always refused (`FORBIDDEN`)** on:

- **Any other operation** — queries that omit `operationId` or name another
  operation, and mutations targeting records outside `operation_id`.
- **Minion commands and task control** — `queueMinionTask`,
  `queueMinionTasks`, `cancelMinionTask`, `runMinionTaskNow`,
  `approveMinionTask`, `rejectMinionTask`. Factory code runs minion commands
  only as subtasks of a [`composite`](../task-outsourcing/) command (`uses[]`),
  on that composite's own session.
- **Tunnels, terminals, desktops, media and targets** — opening operational
  ports, WebSocket streams, or adding/calling agentless targets.
- **Destructive deletes** — `deleteHost`, `deleteHosts`, `deleteCredential`,
  `deleteCredentials`, `deleteHash`, `deleteTask`, `deleteTasks`,
  `deleteWikiDocument`, `deleteOperationFile`, `deleteBuild`, `deleteMinionSession`.
- **Builds and channel endpoints** — creating or modifying builds or channel endpoints.
- **Users, keys, modules, storage and GraphQL subscriptions** — user
  administration, personal API keys, agent keys, module management/logs, storage
  administration, and `/api/v1/graphql/ws`.

## Authority, attribution and agent-queued tasks

A task token never acts with authority of its own; it delegates the caller who
queued the task, narrowed to the command's `api_scopes`:

```text
effective_scopes = expand(command.api_scopes) ∩ caller_authority
```

1. **Human operator (`actor.type == "user"`, no agent key)**:
   - Core checks the user's current membership and role in `operation_id` on
     every API request, capped at `OPERATOR` (never `ADMIN`).
   - If the user's role was lowered to `VIEWER`, every `*:write` scope is
     dropped; if the user was removed from the operation, the token answers
     `FORBIDDEN` at once.
2. **AI agent (`actor` queued through an [agent key](../../guides/agents-and-mcp/))**:
   - Inherited authority is bounded by **both** the key owner's current role
     in `operation_id` and the agent key's own settings (`Operations`,
     `Max role`, `Allow writes`, enabled state).
   - If the agent key has **`Allow writes` off** (or `Max role: VIEWER`), core
     strips every `*:write` scope when minting `api_token` (leaving any
     declared `*:read` scopes in `api_scopes`). Disabling or deleting the
     agent key revokes in-flight writes at once.
3. **Core-initiated action tasks (`actor` absent)**:
   - Tasks core queues on its own (such as automatic file-browser helpers)
     receive only `session:read` and `build:read` when declared — never
     operation-wide `*:write` scopes.
4. **Incoming `hello` (`factory.hello`)**:
   - Authority is delegated from the user (and agent key, if any) that created
     the build (`actor`), capped at `OPERATOR` and checked against their current
     membership, role and agent-key settings ([API access in `factory.hello`](../hello-hook/#api-access-in-factoryhello)). Writes are attributed as
     **`<module_name> (hello, via <username>)`** (or via `<agent_name> via <username>`),
     linked to `session_id`.

### Attribution

Every write made with `lgf_…` is recorded under the queuing user (`actor.id`)
with factory provenance:
- In audit logs, the timeline and the activity rail: **`<module_name> (<command>, via <username>)`** — or, for an agent-queued task, **`<module_name> (<command>, via <agent_name> via <username>)`** — linked to `task_id` and `session_id`.
- Hosts, credentials and hashes created or updated through a task token record
  `task_id` as their source task automatically when the mutation does not name
  another.

## Calling the API

The factory sends `api_token` as a standard bearer token to `CoreURL` (the same
`LOGOS_CORE_BASE_URL` used for file transfers):

```http
POST /api/v1/graphql
Authorization: Bearer lgf_eyJhbGciOi…
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7:postprocess:1
Content-Type: application/json

{
  "query": "mutation($op: ID!, $items: [CreateCredentialInput!]!) { createCredentials(operationId: $op, items: $items) { created { id } errors { index code message } } }",
  "variables": {
    "op": "6a1f3c0e-2d4b-4e8f-9a7c-5b3d1e0f2a9c",
    "items": [
      { "name": "CORP\\Administrator", "type": "HASH", "username": "Administrator", "realm": "CORP", "hash": "aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0", "algorithm": "NTLM" }
    ]
  }
}
```

- **Errors, limits and paging** follow [Using the API](../../guides/using-the-api/#errors):
  600 requests a minute per token (`RATE_LIMITED` with `Retry-After` past it),
  up to 500 items per bulk write, and `expectedRev` for race-free updates.
- **Retries and `Idempotency-Key`.** Core retries `factory.preprocess`,
  `factory.postprocess` and `factory.compose` when an instance times out,
  restarts or returns `busy`. Any mutation that is not naturally idempotent
  (appending to a wiki page, adding a credential comment, creating a timeline
  event or task-board card) **must** send an `Idempotency-Key` header derived
  deterministically from the task and step (for example
  `<task_id>:postprocess:<index>` or `<task_id>:compose:<seq>:<index>`), so a
  retried hook replays the first write's answer (`Idempotent-Replayed: true`)
  instead of writing twice.

### Token lifetime and refresh

| Call | Token lifetime | Revocation |
|---|---|---|
| `factory.preprocess`, `factory.postprocess`, `factory.compose` | Until `deadline + 1m` (matching the call's `upload_url` and file links); each `factory.compose` step receives a fresh token. | Expires at `deadline + 1m`, or immediately once the task leaves its hook/composing state or is cancelled. |
| `factory.hello` | Until `deadline + 1m`. | Expires at `deadline + 1m`, or immediately once `factory.hello` finishes. |
| `factory.command` | 5-minute rolling lease; each `factory.command.output` reply (`{ "task_id": "…", "seq": 1, "ack": true, "api_token": "lgf_…" }`) returns a refreshed token while the command runs. | Immediately when core records `factory.command.result` or cancels the task (`factory.command.cancel`). |

## Reading the session and its build

While `hosts`, `credentials`, `hashes`, `wiki`, `tasks`, `timeline` and
`files` use the regular `/api/v1/graphql` and `/api/v1/…` endpoints,
`session:read` and `build:read` also serve the factory-complete records —
including fields the operator GraphQL schema omits or redacts (session crypto
metadata, the raw `factory.build` request with build keys and credentials,
signed links to build files and the artifact, and deleted-build snapshots) —
at two task-scoped endpoints authenticated by the same `Authorization: Bearer lgf_…` header:

- `GET /api/factory/tasks/:task/session` (requires `session:read`) — returns
  the session JSON object (every field documented in
  [`factory.command`'s session view](../factory-commands/#the-session):
  `session_id`, `number`, `operation_id`, `build_id`, `target`, `platform`,
  `description`, `build_description`, `created_at`, `last_seen_at`, `staged`,
  `hello`, `acting`, `address`, `peer_address`, `peers`, `via`, `sleep`,
  `late_at`, `lost_at`, `connected`, `conn`, `conn_kind`, `conn_count`,
  `conn_changes`, `connections`, `max_tasks`, `feedback_errors`, `persisted`,
  `restarts`, `crypto`).
- `GET /api/factory/tasks/:task/build` (requires `build:read`) — returns the
  build JSON object ([`factory.command`'s build view](../factory-commands/#the-build):
  `build_id`, `description`, `target`, `platform`, `schema_version`,
  `created_by`, `created_at`, `started_at`, `finished_at`, `instance`,
  `factory_version`, `request`, `connection_descriptions`, `error_codes`,
  `credential_revs`, `codec`, `warnings`, `artifact` — including its
  [descriptor and `metadata`](../minion-build/#artifact-descriptor-and-metadata)
  — `sidecars`, and `files`).
  - **When the build record was deleted**, `GET /api/factory/tasks/:task/build`
    still succeeds (`200`), returning `"build_deleted": true` alongside the
    fields snapshotted on the session (`build_id`, `target`, `platform`,
    `schema_version`, `commands`, `compression`, `envelope`, `codec`, and any
    `sidecars` with fresh download links);
    `request`, `artifact` and `files` are omitted. A command that only needs
    build metadata or sidecars keeps working after build deletion; one that needs the
    original `request` or `artifact` bytes checks `build_deleted` and fails
    cleanly.

## Task byte links stay separate

`upload_url` (`PUT /api/factory/tasks/:task/files`), `files[].url`, and a
result's `out_url` / `data_url` remain signed per-task links on every task call,
even when `api_scopes` is empty:
- During `preprocess` and `postprocess`, the task's raw minion bytes and
  temporary staged files are not committed to the task's operator-visible
  record yet.
- Keeping task-local byte staging on signed task links means a command that
  only packs an input file or parses raw output needs **zero `api_scopes`**.

## Design notes

- **Per-task tokens, never a static factory key.** A factory module is
  deployed once for the whole installation and serves every operation. A
  static API key would cross operation boundaries and act without a user; a
  per-task `lgf_…` token locks every request to one `operation_id`, one
  `task_id`, the queuing user's live membership and role, and the command's
  declared `api_scopes`.
- **Explicit `api_scopes` per command, like `uses[]` on composites.** Most
  commands need only their own args and raw output. Declaring `api_scopes` on
  the commands that touch operation records keeps the rest unprivileged, lets
  operators see what a command touches before running it, and lets core skip
  token minting when none are declared.
- **Slim, unified AMQP payloads.** `factory.command` previously pushed the
  entire `session` and `build` (including `factory.build`'s `request`) over
  RabbitMQ on every call, while `factory.compose`, `factory.preprocess` and
  `factory.postprocess` could not read them at all. Sharing one compact header
  and pulling `session` / `build` over HTTP when `session:read` or `build:read`
  is declared removes large messages and secrets from the broker ([Architecture
  Rules](../../contributing/architecture-rules/), 10) and gives all four task
  contracts the exact same reach.
- **Minion tasking stays out of `api_scopes`.** Allowing a hook's token to
  call `queueMinionTask` would let a single command silently execute commands
  on other sessions in the operation, bypassing build-time command selection
  and `uses[]`. Subtasks stay in [Task Outsourcing](../task-outsourcing/) alone.
- **Reusing `/api/v1/graphql` instead of a parallel findings protocol.** Core's
  GraphQL and REST API is already the external scripting contract ([Using the
  API](../../guides/using-the-api/)), with bulk imports, live wiki-room edits,
  optimistic concurrency (`expectedRev`) and `Idempotency-Key` replay. Reusing
  it avoids duplicating every finding and wiki mutation over AMQP as new ideas
  come.
