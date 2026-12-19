---
title: "Hello Hook"
---

A factory may declare a **`hello_hook`** on its schema or on individual
`minion` targets so its own code runs (`factory.hello`) when a minion opens a
session, claims a persisted session, or optionally sends a `rehello`. The hook
receives what the minion reported in [`hello`](../minion-messages/sessions/#hello)
together with the build's context and can:

- attach custom **`data`** bytes to core's [`hello_response`](../minion-messages/sessions/#hello)
  (for example, host-tailored offsets, bootstrap configuration, or runtime keys
  computed from `hello.os`, `hello.arch` and `hello.x`), and
- when `api_scopes` are declared, call core's [API](../factory-api/) with a
  short-lived `lgf_…` token to read or record operation state (such as
  registering the host in Findings or logging an entry to the timeline or wiki).

`hello_hook` is strictly for enrichment and operation side effects: it never
refuses or gates session creation itself (operators control whether a build
opens new sessions with **Allow new sessions** on the build).

| Step | Direction | Contract | What happens |
|---|---|---|---|
| 1. Minion says `hello` | Minion → Core | [`hello`](../minion-messages/sessions/#hello) (`t` 3) | Core validates `hello`, assigns or resolves `session_id`, and checks whether the target declares an active `hello_hook` for this event (`open`, `claim`, or `rehello`). |
| 2. Run hook | Core → Factory | `factory.hello` (AMQP RPC) | Core sends `hello`, the build snapshot, connection byte budget `max_data_bytes`, and (when `api_scopes` are declared) an `lgf_…` bearer token to an online factory instance. |
| 3. Enrich and reply | Factory → Core | `factory.hello` reply (+ optional `/api/v1/…` calls) | The factory performs any API reads/writes and returns optional `data` bytes (up to `max_data_bytes`). |
| 4. Answer minion | Core → Minion | [`hello_response`](../minion-messages/sessions/#hello) (`t` 4) | Core opens or updates the session and answers with `hello_response` carrying `sid` and, when non-empty, `data` (key `2`). |

```mermaid
sequenceDiagram
    participant M as Minion
    participant C as Core
    participant F as Factory
    M->>C: hello (os, arch, host, x)
    C->>F: factory.hello (event: open, session_id, hello, build, max_data_bytes, api_token)
    F->>C: POST /api/v1/graphql (Bearer lgf_…, Idempotency-Key) - createHost
    C-->>F: host record
    F-->>C: factory.hello reply (data: base64 bytes)
    C->>M: hello_response (sid, data)
```

## Declaring `hello_hook`

A factory declares `hello_hook` on its [build schema](../minion-build/#the-build-schema),
on individual `minion` targets, or both (`bundle` targets and pure-bundle
schemas may not declare `hello_hook`):

```json
{
  "hello_hook": {
    "required": false,
    "rehello": false,
    "timeout": "5s",
    "api_scopes": ["hosts:write", "timeline:write"]
  },
  "targets": [
    {
      "id": "windows-exe",
      "format": "exe",
      "platforms": ["windows/amd64"],
      "hello_hook": {
        "required": true,
        "timeout": "10s",
        "api_scopes": ["hosts:write", "build:read"]
      }
    },
    {
      "id": "ps1-light",
      "format": "ps1",
      "platforms": ["windows/any"],
      "hello_hook": { "enabled": false }
    }
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `enabled` | `true` (when `hello_hook` is declared) | Whether the hook runs for builds of this schema or target. Set `{ "enabled": false }` on a target to opt out of a schema-level `hello_hook` (setting `required`, `rehello`, `timeout` or `api_scopes` alongside `enabled: false` is refused). |
| `required` | `false` | What happens when no eligible factory instance is online or `factory.hello` times out or returns an error ([Failure policy](#failure-policy)): `false` fails open (plain `hello_response` without `data`); `true` fails closed (the exchange fails so the minion backs off and retries `hello`). |
| `rehello` | `false` | `false`: `factory.hello` runs only on initial session `"open"` and persisted-session `"claim"`. `true`: it also runs on `"rehello"` (a `hello` sent under an existing `session_id`). |
| `timeout` | `"5s"` | Maximum duration core waits for `factory.hello`, from `"100ms"` to `"30s"`. |
| `api_scopes[]` | `[]` | Optional [permission scopes](../factory-api/#permission-scopes) granting `factory.hello` a short-lived `api_token` (`lgf_…`) in the session's operation. Known tags only, no duplicates; `:write` implies `:read` of the same area. |

- **Target overrides replace the schema's `hello_hook`.** When a `minion`
  target declares `hello_hook`, its object sets the effective configuration for
  that target (`enabled`, `required`, `rehello`, `timeout` and `api_scopes`
  each take their own defaults where omitted on the target's object). When a
  target omits `hello_hook`, it inherits `BuildSchema.hello_hook`.
- **Shown to operators.** The factory's page and the build form show whether a
  target runs a `hello_hook`, whether it is `required`, and any `api_scopes` it
  declares, so operators see before building that incoming sessions invoke
  factory code or touch operation records.
- **Live updates need no new build** and no new schema `version`: core uses the
  answering factory instance's current `hello_hook` declaration for the
  session's target (or the factory's last registered declaration when no
  instance is online).

## `factory.hello`

Over the control plane, on the factory instance's `rpc_queue`
(`logos.factory.rpc.<instance>`), in the [AMQP envelope](../amqp-envelope/).

Core routes `factory.hello` to the build's pinned development instance when the
build was pinned to one, or otherwise to an online, unblocked instance of the
session's factory module. An instance at capacity replies with error code
`busy`, and core tries another within `deadline`.

### Request `payload`

```json
{
  "call_id": "3f8a9c12-61b4-4d90-9c71-2a4e8b01f5d3",
  "operation_id": "6a1f3c0e-2d4b-4e8f-9a7c-5b3d1e0f2a9c",
  "session_id": "1b4e28ba-2fa1-41d2-883f-0016d3cca427",
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "deadline": "2026-10-26T14:15:05Z",
  "event": "open",
  "staged": true,
  "target": "windows-exe",
  "platform": "windows/amd64",
  "peer": "198.51.100.42:51422",
  "conn": {
    "place": 1,
    "channel": "http",
    "kind": "reverse-call",
    "max_message": 786432
  },
  "max_data_bytes": 65536,
  "hello": {
    "pid": 4120,
    "os": "windows",
    "arch": "amd64",
    "host": "WS-FIN-04",
    "user": "CORP\\jdoe",
    "domain": "CORP",
    "proc": "svchost.exe",
    "integrity": "medium",
    "addrs": ["10.10.4.25"],
    "version": "1.4.0",
    "machine_id": "os:9f4b2c1a-7e30-4b88-9a11-00224899a1bc",
    "sleep": { "interval_ms": 5000, "jitter": 20 },
    "max_tasks": 4,
    "roundtrip_time_ms": 38,
    "ops": [1, 2],
    "x": { "os_build": "10.0.22631", "loader_abi": 2 }
  },
  "build": {
    "schema_version": 3,
    "factory_version": "0.12.0",
    "values": { "debug": false },
    "commands": ["sleep", "exit"],
    "command_loader": true,
    "artifact_metadata": { "loader_abi": 2, "symbol_seed": "9a1f04c2" },
    "sidecars": {
      "link.map": {
        "filename": "WinTelemetry.map",
        "size": 418920,
        "sha256": "9f2c41d0e5a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2",
        "media_type": "text/plain",
        "url": "/api/factory/builds/5b0c4f6e-…/sidecars/link.map?expires=1793025065&sig=…"
      }
    }
  },
  "actor": { "type": "user", "id": "f140266c-…", "name": "alice" },
  "api_token": "lgf_eyJhbGciOi…",
  "api_scopes": ["hosts:read", "hosts:write", "timeline:read", "timeline:write"]
}
```

| Field | Meaning |
|---|---|
| `call_id` | Unique UUIDv4 for this `hello` hook logical invocation (preserved across `busy` retries to another instance), for deterministic `Idempotency-Key` headers (`<call_id>:1`, `<call_id>:2`, …). |
| `operation_id`, `session_id`, `build_id` | The operation, the session id assigned to or held by this session, and its build id. |
| `deadline` | When core stops waiting for the RPC reply (`timeout` from dispatch). |
| `event` | `"open"` (a new session opening, including the first claim of a reserved persisted session), `"claim"` (a process claiming an already-open persisted session), or `"rehello"` (a `hello` sent under an existing `session_id`, only when `rehello: true`). |
| `staged` | `true` when the minion staged fresh session keys; `false` when it skipped staging under the build id. |
| `target`, `platform` | The build's target and platform (`windows/amd64`, `any/any`). |
| `peer` | External peer address observed by the channel, when reported. |
| `conn` | The connection carrying this `hello`: its 1-based `place`, `channel`, connection `kind`, and effective `max_message` byte limit. |
| `max_data_bytes` | Maximum raw byte length `data` may carry in the reply: at most `65536` (64 KiB), and reduced on small-message connections or custom [codecs](../minion-messages/codecs/) (`growth`, `overhead`) so the complete `hello_response` message fits within `conn.max_message`. |
| `hello` | Normalised fields from the minion's [`hello`](../minion-messages/sessions/#hello) (`os` and `arch` always present; optional fields omitted when the minion did not report them). |
| `build` | Snapshotted build context (`schema_version`, `factory_version`, non-file `values`, initial `commands`, `command_loader`, `artifact_metadata`, and optional [`sidecars`](../minion-build/#build-sidecars) — each with a signed download `url` valid until `deadline + 1m`, requiring no `api_scopes`), available on `"claim"` and `"rehello"` even if the build record or its main artifact was later deleted. |
| `actor` | Who created the build (`type`, `id`, `name`, and optional `agent: { id, name }` when built through an [agent key](../../guides/agents-and-mcp/)). |
| `api_token`, `api_scopes` | Present when effective `api_scopes` is non-empty: a short-lived `lgf_…` bearer token valid until `deadline + 1m` and its granted scopes ([API access in `factory.hello`](#api-access-in-factoryhello)). |

### Reply `payload`

With extra bytes for `hello_response`:

```json
{
  "data": "<base64, up to max_data_bytes>"
}
```

With nothing to attach (for example, on a `"rehello"`, or when the hook only
recorded findings via `api_token`):

```json
{}
```

- When `data` is non-empty, core sets key `2` (`data`) of `hello_response` to
  the decoded bytes. When `data` is omitted or empty, core omits key `2` from
  `hello_response`.
- Returning `data` longer than `max_data_bytes` is treated as a hook error.
- Core does not interpret or persist `data` on the session view: its encoding
  (raw binary struct, nested CBOR, JSON or script text) is strictly between the
  factory and its minions.

### Failure policy

A hook failure occurs when no eligible factory instance is online (including
when a build's pinned dev instance is offline), when `factory.hello` exceeds
`timeout`, when the factory replies with an RPC error, or when `data` exceeds
`max_data_bytes`:

| `required` | Behaviour on hook failure |
|---|---|
| `false` *(default)* | **Fail-open.** Core opens (or updates) the session normally, answers the minion with a plain `hello_response` (`sid` alone, key `2` omitted), and records a warning [feedback](../minion-messages/sessions/#feedback) entry on the session explaining why `hello_hook` did not run. Incoming callbacks are never lost while a factory container restarts. |
| `true` | **Fail-closed.** Core fails the wire exchange without opening or updating the session. On `"open"`, no session record is created and a staged temporary id stays free so the minion backs off and sends `hello` again on its retry schedule. |

## API access in `factory.hello`

When `hello_hook.api_scopes` is non-empty, core mints a short-lived
[`lgf_…` bearer token](../factory-api/) for `factory.hello` using the same
scope set, rate limits, `Idempotency-Key` support, and hard restrictions as
task hooks, with three differences specific to `hello`:

1. **Delegated from the build creator.** Because no operator queues a task when
   a minion checks in on its own, authority is delegated from the user (and
   agent key, if any) that created the build (`actor`):
   `effective_scopes = expand(hello_hook.api_scopes) ∩ build_creator_authority`,
   capped at `OPERATOR`. If the build creator was lowered to `VIEWER` (or their
   agent key has `Allow writes` off), all `*:write` scopes are stripped; if the
   build creator was removed from the operation or deactivated, no token is
   minted.
2. **Attribution.** Writes made with the token appear in audit logs, the
   timeline and the activity rail as **`<module_name> (hello, via <username>)`**
   (or **`<module_name> (hello, via <agent_name> via <username>)`**), linked to
   `session_id`.
3. **Reading the session and its build.**
   - `build:read` grants `build(id)` (only `build_id`) on `POST /api/v1/graphql`
     and the unredacted build endpoints `GET /api/factory/sessions/:session/build`
     (plus `/artifact` and `/build-files/:file`), including on `"open"` before
     the session record is committed, and returning the deleted-build snapshot
     on `"rehello"` if the build record was later deleted.
   - `session:read` grants `minionSession(id)` (only `session_id`) and
     `GET /api/factory/sessions/:session` on existing sessions (`"claim"` and
     `"rehello"`). On `"open"`, the new session's initial fields (`session_id`,
     `staged`, `peer`, `conn`, `hello`) are already carried directly in the
     `factory.hello` request before the session record is committed.

## Retries and connection kinds

- **Lost-reply retries.** If core's reply to a staged `hello` is lost on the
  network and the minion resends `hello` under the same temporary id within its
  10-minute window (or resends the identical un-staged `hello` message), core
  replays the exact `hello_response` already produced — `data` included —
  **without** calling `factory.hello` a second time.
- **`reverse-call`, `reverse-persistent` and `bind-persistent`.** `hello_response`
  (with `sid` and optional `data`) travels back in the direct reply to the
  minion's `hello`. When compression is enabled for the build and `data`
  compresses well, core may wrap `hello_response` in a [`packed`](../minion-messages/wire-format/#compression)
  item as it does any other item.
- **`bind-call` targets.** Core opens a `bind-call` session by calling the
  target under the build id with `rehello` and reading the target's `hello`
  answer ([Connections](../channel-core-connections/#bind-call-minions-targets-and-sessions)).
  `factory.hello` runs on that opening `hello` as on any other kind (and on any
  later `hello` when `rehello: true`):
  - When `factory.hello` returns **no `data`** (`{}`), core sends no separate
    `hello_response` call to the target, keeping web-server logs quiet for
    stateless pages that need nothing beyond the `session_id` on subsequent
    calls.
  - When `factory.hello` returns **non-empty `data`**, core delivers
    `hello_response` (`sid` and `data`) at the head of an immediate follow-up
    call under `session_id`.

## Design notes

- **Raw `data` bytes on `hello_response`, not `x`.** Core stores and displays a
  minion's `hello.x` map for operators, so text keys pay for themselves there.
  Nothing in core inspects or displays what a factory sends back in
  `hello_response`: raw `bstr` works equally well for compiled C or Rust
  minions reading fixed binary structures, CBOR minions decoding a nested map,
  and JSON-envelope minions reading a plain base64 string.
- **Single-message budget instead of chunked transfers.** `hello_response`
  completes session establishment before the minion begins its `get_tasks` and
  `ack` loop. Capping `data` at 64 KiB and `max_data_bytes` keeps the handshake
  atomic and stateless; large post-handshake payloads belong in
  [`command_ctl`](../dynamic-commands/) or tasks once the session is open.
- **Strictly enrichment, never an undocumented session gate.** Letting
  `factory.hello` silently refuse sessions would create a second, hidden layer
  of session admission outside core's **Allow new sessions** toggle and target
  management. A factory that wants a minion to stand down under host conditions
  can encode a self-exit directive in `data` or let the minion check before
  staging.
- **Fail-open by default, fail-closed opt-in.** Most hooks enrich a minion or
  record host findings in the operation, where losing a hard-won callback
  because a factory container was restarting would be worse than skipping the
  enrichment. Minions that genuinely cannot operate without bootstrap bytes in
  `hello_response` opt into `required: true` so they retry `hello` cleanly
  until an instance answers.
