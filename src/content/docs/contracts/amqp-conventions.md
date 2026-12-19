---
title: "AMQP Routing Conventions"
---

This page freezes the RabbitMQ exchange, queue, and routing-key naming strategy
for the control plane.

All names are lowercase, dot-separated, and prefixed with `logos.` to namespace
the platform on a shared broker.

## Exchanges

| Exchange | Type | Purpose |
|---|---|---|
| `logos.core.rpc` | `direct` | Module → core RPC requests: lifecycle (register, heartbeat, deregister) and a factory's build reports (`factory.build.progress`, `factory.build.log`, `factory.build.result`). |
| `logos.<module-type>.rpc` | `direct` | One per module type: `logos.channel.rpc`, `logos.factory.rpc`. Each module instance binds its request queue to it with routing key `<instance>`; core itself publishes to modules through the default exchange (below). |
| `logos.module.logs` | `direct` | Module → core [live log batches](../module-logs/), routing key = stream id. |
| `logos.events` | `topic` | Core's lifecycle events, for any subscriber. |

RPC uses **direct** routing so a request reaches exactly one target. Events
use a **topic** exchange so a subscriber can pick event classes with
wildcards.

## RPC: request/reply

RPC ownership is **per-operation** — the control plane runs in both directions.
The party that *receives* an operation is the RPC **server** and owns the
request queue; the *caller* is the RPC **client**.

| Operation class | Client | Server (owns queue) |
|---|---|---|
| Lifecycle (`module.*`) | module | **core** — `logos.core.rpc` |
| Build reports (`factory.build.progress`, `.log`, `.result`) | factory | **core** — `logos.core.rpc` |
| Management and log tail (`mgmt.*`) | core | **module** — `logos.<module-type>.rpc.<instance>` |
| Builds (`factory.build`, `.cancel`) | core | **factory** — `logos.factory.rpc.<instance>` |
| Dynamic commands (`factory.commands.prepare`): [Dynamic Commands](../dynamic-commands/) | core | **factory** — `logos.factory.rpc.<instance>` |
| Hello hook (`factory.hello`): [Hello Hook](../hello-hook/) | core | **factory** — `logos.factory.rpc.<instance>` |
| Task processing (`factory.preprocess`, `.postprocess`): [Task Processing](../task-processing/) | core | **factory** — `logos.factory.rpc.<instance>` |
| Composite commands (`factory.compose`): [Task Outsourcing](../task-outsourcing/) | core | **factory** — `logos.factory.rpc.<instance>` |
| Factory commands (`factory.command`, `.cancel`): [Factory Commands](../factory-commands/) | core | **factory** — `logos.factory.rpc.<instance>` |

A module learns *its own* server queue name by convention (below); core learns a
module's server queue from the `rpc_queue` field the module sends at
[registration](../module-lifecycle/#moduleregister). Both directions reply via
the same direct reply-to mechanism, with the caller setting `reply_to`.

### Core request queue

Core consumes module requests from a single shared queue:

```
logos.core.rpc
```

durable, bound to exchange `logos.core.rpc` with routing key `core`. Modules
publish their requests to that exchange with that key, as *mandatory*, with an
expiration equal to the call timeout: while no queue takes them (core has not
declared it on this broker yet, as after the broker came back without its
state) a request comes back at once instead of being dropped unseen, and core
never handles one after its caller gave up.

### Module request queue

Each module instance owns a request queue and consumes from it:

```
logos.<module-type>.rpc.<instance>
```

The queue is **non-durable, exclusive and auto-delete**: it exists exactly as
long as the module's connection. A second process started with the same
`instance` cannot take it over, and requests never pile up for a module that is
gone. The module declares and consumes it **before** `module.register`, since
core may call it as soon as it acknowledges. It handles at most 8 requests at a
time (prefetch 8), so a long action does not hold up state reads.

Core publishes each request to the **default exchange** with routing key = the
`rpc_queue` the instance registered, as *mandatory*, with an expiration equal to
the call timeout: a request to a queue that does not exist comes back at once
instead of timing out, and a request is never handled after its caller gave up.
The module also binds its queue to its type's exchange with routing key
`<instance>`; core does not route through that binding.

Examples:

- `logos.channel.rpc.http-1`, bound to `logos.channel.rpc` with key `http-1`
- `logos.factory.rpc.example-1`, bound to `logos.factory.rpc` with key `example-1`

### Replies

Replies use RabbitMQ **direct reply-to** — the client sets the request's
`reply_to` property to the pseudo-queue `amq.rabbitmq.reply-to` and the server
publishes the reply to that address. The reply's `correlation_id` equals the
request's `correlation_id`. No per-call reply queue is declared.

```mermaid
sequenceDiagram
    autonumber
    participant CS as Core (RPC client)
    participant X as default exchange
    participant Q as logos.channel.rpc.http-1
    participant CH as Channel http-1 (RPC server)

    CS->>X: publish request (routing key: logos.channel.rpc.http-1,<br/>reply_to: amq.rabbitmq.reply-to, mandatory)
    X->>Q: route by queue name
    Q->>CH: deliver request
    CH-->>CS: publish reply to reply_to<br/>(correlation_id echoed)
```

### Timeouts

- Core → module: 10 seconds by default; an operation may ask for more, up to 2
  minutes. The timeout is also the request's `expiration`.
- Module → core: 10 seconds by default, for every call: the lifecycle's
  (a heartbeat waits at most its interval) and the core client's. The timeout
  is also the request's `expiration`.

### Message properties

In addition to the [envelope](../amqp-envelope/) body, RPC requests set standard
AMQP properties:

| Property | Value |
|---|---|
| `reply_to` | `amq.rabbitmq.reply-to` |
| `correlation_id` | same id as the envelope `correlation_id` |
| `message_id` | same id as the envelope `message_id` |
| `content_type` | `application/json` |
| `type` | the envelope `type` (e.g. `mgmt.config.apply`) |
| `timestamp` | core → module requests: when core sent it |
| `expiration` | the call timeout in milliseconds, both directions |

Requests are transient (not persistent): a request lost with the broker is
retried by its caller, or given up.

## Log streams

A module publishes [live log batches](../module-logs/) to `logos.module.logs`
with routing key = the stream id core chose. Batches are transient: when no
viewer is watching that stream id, the broker drops them.

## Events: publish/subscribe

Core publishes its lifecycle events to the `logos.events` topic exchange. Each
is an [envelope](../amqp-envelope/) of type `module.<event>` with payload
`{"module_type", "instance", "event"}`, under the routing key:

```
<module-type>.<instance>.<event>
```

| Event | When |
|---|---|
| `registered` | an instance registered (or registered again) |
| `deregistered` | it deregistered |
| `declared_dead` | its heartbeats stopped |
| `blocked`, `unblocked` | an operator blocked or unblocked it |
| `deleted` | an operator deleted what core kept of it |

Examples: `channel.http-1.registered`, `factory.example-1.declared_dead`. A
subscriber binds with wildcards: `channel.*.*` for every channel's events,
`*.*.blocked` for every block, `#` for everything. Nothing subscribes yet, and
modules publish no events of their own.

## Reliability

- **Durability**: core's exchanges and its request queue `logos.core.rpc` are
  durable. Module request queues are not (exclusive and short-lived), and
  requests and replies are transient, so a broker restart loses what was in
  flight; callers retry or give up. A broker that starts as a new node (a
  container recreated without a fixed host name: RabbitMQ keeps its state by
  node name) has none of the queues either: core's is back when core declares
  it, and modules' requests come back unrouted until then.
- **Dead-letter**: `logos.core.rpc` names the dead-letter exchange `logos.dlx`
  for requests core rejects (unparseable, or missing `reply_to`) and requests
  that expire in the queue unread (a module's request carries its call's
  deadline as its expiration, so they expire while core is away). Module request
  queues have none: a request that cannot be delivered is returned to core
  (mandatory) or expires.
- **Per-queue ACLs** (planned, not yet enforced): today core and every module
  share one broker account. The plan restricts a module instance to consuming
  its own RPC queue and publishing only to its reply, event and log exchanges.

## Naming summary

| Kind | Pattern | Example |
|---|---|---|
| RPC exchange | `logos.<surface>.rpc` (`core` or a module type) | `logos.core.rpc`, `logos.channel.rpc`, `logos.factory.rpc` |
| Core RPC queue | `logos.core.rpc` (routing key `core`) | `logos.core.rpc` |
| Module RPC request queue | `logos.<module-type>.rpc.<instance>` | `logos.channel.rpc.http-1` |
| Core → module routing | default exchange, routing key = the queue name | `logos.channel.rpc.http-1` |
| Module queue binding key | `<instance>` on `logos.<module-type>.rpc` | `http-1` |
| Log exchange | `logos.module.logs` (routing key = stream id) | `logos.module.logs` |
| Event exchange | `logos.events` | `logos.events` |
| Event routing key | `<module-type>.<instance>.<event>` | `channel.http-1.registered` |
| Dead-letter exchange | `logos.dlx` (fanout) | `logos.dlx` |
