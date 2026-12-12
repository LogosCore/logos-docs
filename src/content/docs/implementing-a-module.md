---
title: "Implementing a Module"
---

This page is the practical companion to the [contracts](../contracts/overview/):
what every module has to do to live on the control plane, and how the Go SDKs
do it: [`logos-golang-module-core`](https://github.com/logoscore/logos-golang-module-core)
for every module type, with
[`logos-golang-channel-core`](https://github.com/logoscore/logos-golang-channel-core)
on top of it for channels and
[`logos-golang-factory-core`](https://github.com/logoscore/logos-golang-factory-core)
for factories. What each type does beyond that has a guide of its own:
[Writing a Channel](../guides/writing-a-channel/), and
[Writing a Factory](../guides/writing-a-factory/) with
[Writing a Minion](../guides/writing-a-minion/).

## What every module does

In any language, a module's control-plane session goes like this:

```mermaid
sequenceDiagram
    autonumber
    participant M as Module
    participant MQ as RabbitMQ
    participant CORE as Core
    M->>MQ: connect
    M->>MQ: declare + consume its inbox queue (exclusive, auto-delete)
    M->>CORE: module.register (identity, rpc_queue, manifest, applied_revision)
    CORE-->>M: ack + config.management
    M->>M: apply the configuration
    M->>CORE: module.heartbeat (applied_revision) — immediately
    loop every heartbeat_interval
        M->>CORE: module.heartbeat (status, metrics, applied_revision)
    end
    CORE->>M: mgmt.* requests on the inbox, whenever needed
    Note over M: shutdown: stop serving clients first, then
    M->>CORE: module.deregister
```

1. **Connect and consume your inbox first.** Declare
   `logos.<module-type>.rpc.<instance>` (exclusive, auto-delete), bind it to
   the RPC exchange with your `instance`, and start consuming **before**
   registering: core may call you as soon as it acknowledges.
2. **Register** with your identity, the inbox name as `rpc_queue`, and your
   [manifest](../contracts/module-management/#the-manifest) if you are
   manageable. `instance` must be unique per running process; `module_name` is
   your fixed kind (`dns`, `smtp`, …). A channel also declares its
   [connection schema](../contracts/minion-connection/) under `connection`
   (and, when it distributes files, its
   [distribution](../contracts/file-distribution/) under `distribution`), a
   factory its [build schema](../contracts/minion-build/#the-build-schema)
   under `build`.
3. **Apply `config.management` from the reply** before serving. It is also
   when `restart` properties take effect.
4. **Heartbeat right away**, then every `heartbeat_interval_seconds`, with
   `healthy` or `degraded`, your status values in `metrics`, and your
   `applied_revision`. Miss three beats and core declares you dead.
5. **Serve `mgmt.*` requests** from the inbox: apply configuration, run
   actions, report state — and the log tail if you declare `logs`. Reply to
   `reply_to` with the request's `correlation_id`.
6. **On `unknown_instance`** (core lost your registration), register again.
7. **On `instance_blocked`**, an operator blocked this instance: core refuses
   its registrations until the block is lifted. Keep asking, slowly, and log
   the reason core gives.
8. **On losing the broker connection**, reconnect with back-off and start over
   from step 1. Registering again is a takeover, not an error.
9. **On shutdown**, stop accepting work, let in-flight work finish while still
   registered, and only then **deregister**. Long-lived client connections
   (WebSockets, streams) need closing explicitly: a server's own shutdown
   usually does not wait for them. Close them gently — answer what is in
   flight, then "going away" — before deregistering.

The last point matters on the data plane: core answers a sync request from an
instance that is not registered with `403`. A module that deregisters before
its in-flight requests finish fails them. It matters for builds too: core fails
a build still running on an instance that is no longer registered.

Then each type does its own job: a channel relays minion traffic to core over
the sync call, the control link and connection sockets
([Writing a Channel](../guides/writing-a-channel/)), and a factory serves
`factory.build`, `factory.build.cancel`, `factory.compose`, `factory.command`
and `factory.command.cancel` on its inbox (plus `codeclink` when it translates
a codec) and reports build progress, logs and results and factory command
output and results to core ([Writing a Factory](../guides/writing-a-factory/)).

## With the Go SDKs

The SDKs implement all of the above. A module writes only what is specific to
it. They are layered by module type:

| SDK | For | Holds |
|---|---|---|
| `logos-golang-module-core` | every module type | The control plane: session, lifecycle, management, log tail, logging. |
| `logos-golang-channel-core` (v3) | channels | `channel.Run` (the session as a channel, with the [connection schema](../contracts/minion-connection/), and a `distribution.Distributor` when it [distributes files](../contracts/file-distribution/)) and the data-plane clients: `syncclient` (the sync call), `connclient` (connection sockets) and `linkclient` (the control link, which the module starts itself). See [Writing a Channel](../guides/writing-a-channel/). |
| `logos-golang-factory-core` | factories | `factory.Run` (the session as a factory, declaring the [build schema](../contracts/minion-build/) and optional `dev` flag, serving builds, [composite commands](../contracts/task-outsourcing/) via `Composer` and [factory commands](../contracts/factory-commands/) via `FactoryCommand`), `Builder` and `Job`, `pkg/codeclink` (`Codec` over the factory link), and `factorytest` (`Run`, `Build`, `Compose`, `Command`, `NewCore`). It adds a [builds section](../contracts/minion-build/#managing-a-factory) to the factory's management. See [Writing a Factory](../guides/writing-a-factory/). |

The module-core packages:

| Package | Gives you |
|---|---|
| `pkg/module` | `module.Run`: the whole session — connect (`module.BrokerURL`), inbox, register, heartbeat, deregister, reconnect with back-off (1 s doubling to 30 s, 5 s when core's queue is not declared yet; an instance an operator [blocked](../contracts/module-lifecycle/#operators) asks again every 30 s and logs why), session events logged through `slog`. `Config.Handlers` adds a module type's own operations to the inbox, and `Config.Core` lets the module call core itself. |
| `pkg/mgmt` | `mgmt.Server`: validates your manifest, serves `mgmt.config.apply` / `action.invoke` / `state.get` (validation, stale revisions, `restart` handling, action timeouts and dedupe, secret redaction), and refuses an action whose [conditions](../contracts/module-management/#action-conditions) do not hold (`action_unavailable`). `mgmt.Router` serves the inbox: management next to a module type's operations. `Server.Extend` lets a type SDK add a section of its own to a module's manifest. |
| `pkg/logstream` | `logstream.Hub`: the [live log tail](../contracts/module-logs/) — recent-record buffer, leased streams, rate limit, publishing. |
| `pkg/logging` | `logging.New`: an `slog` logger writing JSON (or text) at a managed level, teed into the hub; `logging.Headers` for HTTP request headers. |
| `pkg/lifecycle` | The register / heartbeat / deregister client that `module.Run` drives. `Identity` carries what the module says about itself, including an optional [icon](../contracts/module-lifecycle/#moduleregister) and its light-theme drawing; `LinkSecret` holds the secret core issued at registration for HTTP/WebSocket module links. `WithRegisterField` adds what a module type declares at registration. `CoreClient` calls core over the current session; an error reply comes back as a `coreerrors.Error` with core's code. |
| `pkg/coretls` | `coretls.Client` and `coretls.FromEnv`: TLS trust for a module's HTTP and WebSocket connections to core (`LOGOS_CORE_CA_FILE`, `LOGOS_CORE_CERT_SHA256`, `LOGOS_CORE_TLS_INSECURE`). |
| `pkg/errors` | `coreerrors.Error`: a code and a message. A `Config.Handlers` operation that returns `coreerrors.New(protocol.CodeBusy, …)` replies with that code; any other error replies `internal_error`. |

A channel calls `channel.Run` from channel-core instead of `module.Run`. It sets
module_type `channel` and declares `Config.Connection` at registration. A
factory calls `factory.Run` from factory-core: module_type `factory`, its build
schema declared under `build`, builds, composites, factory commands and
`codeclink` served, and the builds section added to its management.

`Logs` is served only together with `Management`: a module that core does not
manage cannot be tailed either. A factory passes its own `Management` and
`Logs` as a channel does; without management of its own it still has the
builds section, so `Logs` works either way.

### Wiring

A channel's `main.go`, condensed:

```go
// Logging: stderr at the managed level, teed into the live tail.
var level slog.LevelVar
logs := logstream.New(cfg.ChannelID)
logger, err := logging.New(cfg.LogFormat, os.Stderr, &level, logs)
if err != nil {
    log.Fatal(err)
}
slog.SetDefault(logger)

// Management: your manifest, how to apply it, your actions and status.
srv, err := mgmt.New(manifest)
if err != nil {
    log.Fatal(err) // the manifest is invalid
}
srv.OnApply(func(ctx context.Context, live map[string]any) error {
    // map the effective values onto your runtime config
    return nil
})
srv.Action("drain", func(ctx context.Context, params map[string]any, actor *protocol.Actor) (any, error) {
    handler.SetDraining(true)
    return map[string]any{"draining": true}, nil
})
srv.Status(func() map[string]any {
    return map[string]any{"requests_total": handler.Stats().RequestsTotal}
})

// The control-plane session. Give it a context of its own, so it outlives
// the shutdown signal until your servers have drained.
regCtx, stopReg := context.WithCancel(context.Background())
regDone := make(chan struct{})
go func() {
    defer close(regDone)
    schema := connection.Schema()
    err := channel.Run(regCtx, channel.Config{
        Config: module.Config{
            AMQPURL: cfg.RabbitMQURL,
            Identity: lifecycle.Identity{
                ModuleType: channel.ModuleType,
                ModuleName: "example",
                Instance:   cfg.ChannelID,
                Version:    version,
            },
            Management: srv,
            Logs:       logs, // declares the "logs" capability
        },
        Connection: &schema, // the minion connection schema
    })
    if err != nil {
        log.Fatal(err) // an invalid config: nothing was served
    }
}()

<-ctx.Done()            // SIGTERM
httpServer.Shutdown(…)  // drain clients while still registered
stopReg()               // then deregister,
<-regDone               // and wait until it is done
```

`channel.Run` returns an error only for an invalid config, at once; otherwise
it runs until its context ends, deregisters, and returns nil.

`OnApply` receives the full set of **live** values each time — apply them as a
whole. It may be called concurrently with your request handling, so keep the
runtime config behind an atomic swap or a lock.

### What stays in the module

The SDKs are plumbing only, with one exception: factory-core runs a factory's
builds, so it also serves their management (the builds section). Anything that
depends on what a module *is* belongs in the module:

- the manifest — which properties, actions and status values exist;
- what applying a value means, and what an action does (a `drain` might
  answer every client of a channel over HTTP with a 404; another channel
  might stop polling instead);
- the structure of its log records.

## Next

- **A channel**: [Writing a Channel](../guides/writing-a-channel/): choosing
  connection kinds, the program, the connection schema in Go, each kind's
  path to core, testing it, and running it against a dev core.
- **A factory**: [Writing a Factory](../guides/writing-a-factory/): the
  builder, what core sends with a build, the artifact, testing a builder, and
  running it against a dev core. [Writing a Minion](../guides/writing-a-minion/)
  says what its minions implement.

## Design notes

- **Shared plumbing, layered by type.** Every module needs the same session
  handling, management server and log tail. Putting them in module-core means
  a new module only writes its own job and its manifest, and fixes to the
  plumbing reach every module. What only one type needs (a channel's
  connection schema, a factory's builds) goes in that type's SDK, never in
  module-core.
- **Plumbing only in the SDK.** Channel-specific behaviour, even when common
  (most channels can be paused somehow), stays in the module: only the module
  knows what pausing means for its transport. module-core and channel-core
  never add actions or properties of their own. factory-core's builds section
  is the one exception, since only the SDK runs the builds.
- **Deregister last.** A channel gives its control-plane session a context of
  its own and stops it after the data plane has drained, because core gates
  sync traffic on registration (`factory.Run` handles pre-deregister draining
  internally within `ShutdownGrace`, so a factory hands it its signal context
  directly).
- **Logs are structured at the source.** Modules log with `slog`; JSON on
  stderr for aggregators, and the same records — structure intact — for core's
  live tail.
