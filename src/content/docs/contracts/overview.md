---
title: "Contracts Overview"
---

This section is the canonical home for the **contracts** between modules and
core. A contract defines the wire format, transport, and semantics that two
components rely on to interoperate without sharing implementation. To build a
module against them, start with the guides:
[Implementing a Module](../../implementing-a-module/), then
[Writing a Channel](../../guides/writing-a-channel/) or
[Writing a Factory](../../guides/writing-a-factory/).

## How modules reach core

| Path | Transport | Carries | Contract |
|---|---|---|---|
| **The sync call** | HTTP, `POST /api/channel/sync` | a minion's message per request, and core's reply in the response (`reverse-call`) | [HTTP Sync](../channel-core-sync/) |
| **Connection sockets** | a WebSocket per minion connection (`/api/channel/connection`) | sealed frames both ways (`reverse-persistent`, `bind-persistent`) | [Connections](../channel-core-connections/) |
| **The control link** | a WebSocket per channel instance (`/api/channel/link`) | core's calls and opens (`bind-call`, opening `bind-persistent`) | [Connections](../channel-core-connections/) |
| **The factory link** | a WebSocket per factory instance that translates a codec (`/api/factory/link`) | messages to translate, and keys | [Codecs](../minion-messages/codecs/) |
| **The control plane** | RabbitMQ (AMQP) | lifecycle, management, the live log tail, builds, composite commands, factory commands, file distribution, events | [AMQP Envelope](../amqp-envelope/), [Routing](../amqp-conventions/) |
| **Build files** | HTTP, links core hands each build | a build's files and input build artifacts to its factory, its artifact to core | [Minion Build](../minion-build/#build-files) |
| **Task transfers** | HTTP, links core hands a task's calls (`/api/factory/tasks/…`) | a task's output, data, files, build files and artifact between core and its factory | [Task Outsourcing](../task-outsourcing/#what-travels-and-how), [Factory Commands](../factory-commands/#factorycommand) |
| **Factory API access** | HTTP, `/api/v1/graphql` and REST with a task's `lgf_…` bearer token | reading the session, its build or the operation, and writing findings, wiki pages or task-board items for a task | [Factory API Access](../factory-api/) |
| **Distributed files** | HTTP, the link core hands a channel's granted fetch | an operation file to the channel instance that distributes it | [File Distribution](../file-distribution/#asking-for-a-file) |

- The first three are the **data plane**. They carry a minion's sealed frames
  and the id each was sent under; a channel never opens them. The one
  exception is an [agentless channel](../agentless-channels/), which acts as
  the minion and gets the keys of the ids it serves.
- The **control plane** carries everything else and never carries minion
  ciphertext. A build request does carry a minion's key material to its
  factory (`crypto`), which builds it into the artifact.
- The modules open every path: core never connects to a module. An
  operator's VPN client is the one other party that reaches core with minion
  traffic ([VPN Front](../vpn-front/)).

### The control plane is bidirectional

RPC ownership is **per-operation**, not global. Both core and modules act as RPC
servers depending on the operation:

| Flow | Direction | RPC server | Operations |
|---|---|---|---|
| Lifecycle | module → core | **core** (`logos.core.rpc`) | `module.register`, `module.heartbeat`, `module.deregister` |
| Management | core → module | **module** (`logos.<type>.rpc.<instance>`) | `mgmt.config.apply`, `mgmt.action.invoke`, `mgmt.state.get` |
| Log tail control | core → module | **module** (same queue) | `mgmt.logs.start`, `mgmt.logs.stop` |
| Log batches | module → core | — (pub/sub on `logos.module.logs`) | live log records, while a stream is open |
| Builds | core → factory | **factory** (its `rpc_queue`) | `factory.build`, `factory.build.cancel` |
| Dynamic commands ([Dynamic Commands](../dynamic-commands/)) | core → factory | **factory** (its `rpc_queue`) | `factory.commands.prepare` |
| Hello hook ([Hello Hook](../hello-hook/)) | core → factory | **factory** (its `rpc_queue`) | `factory.hello` |
| Task processing ([Task Processing](../task-processing/)) | core → factory | **factory** (its `rpc_queue`) | `factory.preprocess`, `factory.postprocess` |
| Composite commands ([Task Outsourcing](../task-outsourcing/)) | core → factory | **factory** (its `rpc_queue`) | `factory.compose` |
| Factory commands ([Factory Commands](../factory-commands/)) | core → factory | **factory** (its `rpc_queue`) | `factory.command`, `factory.command.cancel` |
| Build reports | factory → core | **core** (`logos.core.rpc`) | `factory.build.progress`, `factory.build.log`, `factory.build.result` |
| Factory command reports | factory → core | **core** (`logos.core.rpc`) | `factory.command.output`, `factory.command.result` |
| File distribution ([File Distribution](../file-distribution/)) | core → channel | **channel** (its `rpc_queue`) | `distribution.sync`, `distribution.update` |
| File fetches | channel → core | **core** (`logos.core.rpc`) | `distribution.fetch` |
| Lifecycle events | core → any subscriber | — (pub/sub on `logos.events`) | `module.registered`, `.deregistered`, `.declared_dead`, `.blocked`, `.unblocked`, `.deleted` |

Registration bootstraps everything else: core cannot issue a management RPC to a
module, nor take its traffic, until that module has registered itself. See
[Module Lifecycle](../module-lifecycle/).

```mermaid
graph LR
    CH[Channel module]
    CS[Core]
    FA[Factory module]

    CH -- "sync call, control link, connection sockets" --> CS
    CH -- "AMQP: register, heartbeat, log batches, file fetches" --> CS
    CS -- "AMQP RPC: management, log tail, file distribution" --> CH
    FA -- "AMQP: register, heartbeat, build progress/log/result, factory.command reports" --> CS
    CS -- "AMQP RPC: factory.build, factory.commands.prepare, factory.hello, factory.preprocess/postprocess, factory.compose, factory.command, cancel, management, log tail" --> FA
    FA -- "HTTP: build and task files, artifact, API (lgf_ token). Factory link: codecs" --> CS
```

## Shared rules

Every contract in this section follows the same baseline:

- **Versioning** — control-plane messages carry an explicit `version`: RPC
  servers reject unknown major versions and tolerate additive minor changes.
  Minion messages carry their format's version (`v`,
  [Wire Format](../minion-messages/wire-format/)); connection and build
  schemas carry theirs (`schema_version`) and the module's own (`version`).
- **Correlation** — every enveloped message carries a `message_id`; RPC
  exchanges also carry a `correlation_id` to tie a reply to its request. The
  sync call answers in its own response. Log batches travel bare, without
  the envelope, keyed by their stream.
- **Idempotency** — an operation is keyed by what it acts on (a build's
  `build_id`, an action's `invocation_id`, a configuration `revision`, a log
  `stream_id`). A minion's message sent again gets the reply it got, and a
  replay is refused
  ([Freshness and replay](../minion-messages/wire-format/#freshness-and-replay)).
- **Crypto boundary** — core holds minions' keys and seals and opens their
  frames, or the build's own factory, when it translates its suite
  ([Codecs](../minion-messages/codecs/)). Channels stay blind, but for an
  agentless one acting as the minion.
- **Modules describe themselves; core does not interpret them** — what a
  module can be managed on, its status values, action results and log records
  are declared or produced by the module and shown by core as they are. Core
  holds no knowledge of any particular module.

## Contracts in this section

| Contract | What it covers | Parties | Status |
|---|---|---|---|
| [AMQP Envelope](../amqp-envelope/) and [Routing](../amqp-conventions/) | The control plane's envelope, exchanges, queues and routing keys | Core ↔ Module | Built |
| [Module Lifecycle](../module-lifecycle/) | Register, heartbeat, deregister; blocking and deleting instances | Module → Core | Built |
| [Module Management](../module-management/) | Configuration, actions, status values | Core → Module | Prototype |
| [Field Types](../field-types/) | The field description and types every schema uses: where each type may be used, its JSON and CBOR forms | Core ↔ Module, Core → Minion | Built |
| [Module Logs](../module-logs/) | The live log tail | Core ↔ Module | Prototype |
| [HTTP Sync](../channel-core-sync/) | The sync call | Channel ↔ Core | Built |
| [Minion Connection Schema](../minion-connection/) | What a minion is given to reach a channel, per connection kind | Channel → Core | Built |
| [Connections](../channel-core-connections/) | The connection kinds, the control link, connection sockets, targets, failover | Channel ↔ Core | Built |
| [Agentless Channels](../agentless-channels/) | `bind` kinds whose channel acts as the minion | Channel ↔ Core | Built |
| [File Distribution](../file-distribution/) | Channels that hand out the files operators keep in an operation, by the files' distribution strategies: the params a channel declares, what core tells it, the files it asks for | Channel ↔ Core | Built |
| [Minion Build](../minion-build/) | Build schemas, minion and bundle builds, artifact inputs and `accepts` matching, the minion config, minion error codes, self-describing artifact descriptors (`format`, `platform`, `traits`) and structured artifact `metadata` | Core ↔ Factory | Built |
| [Build Recipes](../build-recipes/) | Multi-step build and bundle DAGs orchestrated by core over `factory.build`: global recipe templates, portable JSON export/import, static/dynamic compatibility checking, and single-sink bundle output | Core (over `factory.build`) | Built |
| [Dynamic Commands](../dynamic-commands/) | Adding and removing minion commands in live sessions: cascading `dynamic_commands` (`add`, `remove`, `remove_prepare`), per-build `command_loader` toggle, `factory.commands.prepare`, `command_ctl` and `command_update` | Core ↔ Factory, Minion ↔ Core | Draft |
| [Hello Hook](../hello-hook/) | Running factory code (`factory.hello`) when a minion says `hello` to attach custom `data` bytes to `hello_response` and/or read and write operation records via `api_scopes` | Core ↔ Factory, Core → Minion | Built |
| [Task Processing](../task-processing/) | Command `preprocess` and `postprocess` hooks: a factory prepares a task's wire args and files before dispatch, and turns the minion's raw output into the task's result after | Core ↔ Factory | Built |
| [Task Outsourcing](../task-outsourcing/) | Composite commands: their factory's code runs the session's other commands as subtasks, before and after the command's own op | Core ↔ Factory | Built |
| [Factory Commands](../factory-commands/) | Commands a factory runs itself, never a minion, in every session of its builds | Core ↔ Factory | Built |
| [Factory API Access](../factory-api/) | Unified slim task call header, per-command `api_scopes`, and short-lived `lgf_…` task tokens for reading and writing operation records through core's API | Core ↔ Factory | Draft |
| [Credentials](../credentials/) | Credential fields, what a module gets, the logins a channel reports | Core → Channel, Factory, Minion | Built |
| [Minion Messages](../minion-messages/) | The minion's protocol: the wire format, sessions, tasks, files, identity | Minion ↔ Core | Built (`v` 3) |
| [Tunnels](../minion-messages/tunnels/) | Streams a minion opens from its host, behind core's fronts | Minion ↔ Core | Built |
| [Tunnel Fronts](../tunnel-fronts/) | Core's side of a tunnel: operational ports, desktops, recordings | Operator ↔ Core | Built |
| [VPN Front](../vpn-front/) | An operator's machine routed into a minion's networks | VPN client ↔ Core ↔ Minion | Built; not yet run on a real network |
| [Delegation](../minion-messages/delegation/) | A minion serving a channel's transport for other minions | Minion ↔ Core | Built |
| [Codecs](../minion-messages/codecs/) | Core's envelopes and suite, or a factory's own, translated over its factory link | Core ↔ Factory | Built |
| [Task Results and Actions](../task-results-and-actions/) | A task's data, and the commands core runs for its own views | Minion → Core | Built |
| [File Browser](../file-browser/) | A machine's file system as tasks saw it, plus `.zip` export and read-only WebDAV sync of kept downloads | Core, from tasks' results | Built |
| [Registry Browser](../registry-browser/) | A Windows machine's registry as tasks saw and changed it | Core, from tasks' results | Draft |

A page about a design that is agreed but not built yet opens with a
**Draft** note, and one built in part with a **Status** note
([Writing the Docs](../../contributing/writing-the-docs/)).
