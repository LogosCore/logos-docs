---
title: "File Distribution"
---

A channel can **distribute files**: hand out the files operators keep in an
operation (its Distributions page) to whoever the channel serves, by the
**distribution strategies** of their group. A strategy holds one or more of
the group's files, says how core picks the file of each download (its
**rolling**), how many downloads it has left, whether it is on, and until
when; it names the channel instance that distributes by it and carries
that channel's own params for it (where the files are served, under which
name). The channel declares the params it takes; core keeps the
strategies, tells the channel which of them it serves now, each by its id
and params alone, and decides each download the channel asks for, picking
its file and recording each one: who it was for, and whether it was
granted. The channel never knows how many files are behind a strategy.

```mermaid
sequenceDiagram
    participant O as Operator
    participant C as Core
    participant CH as Channel instance
    participant X as Who the channel serves
    CH->>C: module.register, declaring distribution and its params
    C->>CH: distribution.sync: the instance's active strategies, ids and params
    O->>C: a strategy of two files in turn: the instance, its params, 5 downloads
    C->>CH: distribution.update: the new strategy's id and params
    X->>CH: asks for a file, the channel's own way
    CH->>C: distribution.fetch: the strategy's id, who it is for
    Note over C: active: the first file picked, one download taken off, 4 left, the grant recorded
    C-->>CH: the file picked, and a link to it
    CH->>C: GET the link
    C-->>CH: the file's bytes
    CH-->>X: the file
    O->>C: turns the strategy off
    C->>CH: distribution.update: the strategy's id, removed
```

How a file reaches whoever asks for it (a path, a message, a share) is the
channel's own: its params say what the channel needs to know for each
strategy, and its README says how it serves them.

## Declaring it

A channel declares the params of its strategies at
[`module.register`](../module-lifecycle/#moduleregister), under
`distribution`:

```json
{
  "fields": [
    { "key": "path", "num": 1, "type": "string", "format": "path", "label": "Path", "description": "Where the file is served, e.g. /updates/setup.exe.", "required": true, "pattern": "^/" },
    { "key": "save_as", "num": 2, "type": "string", "label": "Saved as", "description": "The name the download is saved under. Empty: the file's own." }
  ],
  "summary": ["path"]
}
```

| Field | Meaning |
|---|---|
| `fields[]` | The params a strategy takes, at most 32: [field specs](../field-types/), of every type but `file` and the credential types. Each has a `num` (1 to 65535, once in the list), as every channel field has, and may apply only while another of them, an enum, holds some values (`when`, as a connection kind's fields: [Fields that depend on another](../minion-connection/#fields-that-depend-on-another)); none is `advanced`. An empty list: the channel distributes with no params. |
| `summary` | Optional. Up to 4 keys of `fields`, none a secret: the params that tell its strategies apart, for people (a path). The app shows a strategy by them; without them, by the first params set. |

- **Only a channel declares it.** A declaration from another module type, or
  an invalid one, fails the registration with `validation_failed`, as an
  invalid connection schema does.
- **A channel may do only this.** One that declares `distribution` and no
  [`connection`](../minion-connection/) carries no minions: no endpoint,
  build or target can name it, and core refuses its sync calls, connection
  sockets and control link with **403** ([HTTP
  Sync](../channel-core-sync/#core-side-checks)). Give it a module name of
  its own: endpoints name a channel kind, by the latest schema any of its
  instances declared ([The schema](../minion-connection/#the-schema)).
- **The latest registration's.** An instance that registers without it no
  longer distributes: its strategies stay as they are, core tells it nothing
  and refuses its fetches, until it declares it again.
- **In the Go SDK**: channel-core's `distribution.Distributor`, given as
  `channel.Config.Distribution` ([In channel-core](#in-channel-core)).

## Strategies

An operator gives a group its distribution strategies in the app, 100 at
most; an agent key that allows writes gives, changes and deletes them
through the MCP tools, as its owner's, and reads every record
([Agents and MCP](../../guides/agents-and-mcp/)). Each strategy:

- **holds some of the group's files**, one to 1000, in an order: core picks
  the file of each download among them. A file deleted, or moved to
  another group, leaves the strategies that held it; a strategy left with
  none stays, serves nothing and shows why, until it is given files again.
  Strategies go with their group and their operation.
- **has a rolling**: how core picks the file of each download, among its
  files that are there:

  | Rolling | The file a download gets |
  |---|---|
  | `in_turn` | The next in the strategy's order, the first again after the last. |
  | `random` | Any of them, each as likely. |
  | `least_downloaded` | The one the strategy granted least, the first of those in its order. |
  | `sequential` | The first in its order not yet granted `per_file` times: each file a share of downloads before the next. |

- **names one channel instance** (`http-1`), a channel that declares
  distribution, running or not: only that instance is told about it and may
  fetch its files. An instance deployed again under another id is another
  channel: its strategies are edited to name it.
- **holds the instance's params**, checked against its declaration when the
  strategy is saved, and again whenever it is read: a strategy whose params
  no longer fit (the channel declared others since) shows why, and is still
  sent as it is.
- **has its downloads, on or off, and its end**: `available_downloads` (0 or
  more, of all its files), `active`, and `active_until` (none: no end).
- **may have rules**: what the recipient of a fetch must be for core to
  grant it ([Rules](#rules)). None: anyone the channel asks for.

A strategy's state, at a time, is the first of these that holds:

| State | When |
|---|---|
| `inactive` | `active` is false: an operator turned it off. |
| `expired` | `active_until` is set and the time is not before it. |
| `used_up` | `available_downloads` is 0, or it is `sequential` and each of its files had its share. |
| `active` | Otherwise: it serves. |

### Rules

A strategy's rules, 32 at most, look at the recipient a fetch carries
([Asking for a file](#asking-for-a-file)): each names a field, an operator
and a value, and the strategy says whether every rule must hold (`all`) or
one is enough (`any`).

- **The field** is `address`, the recipient's IP address, or a path into
  its `details`, nested keys joined by `.` as the records write them
  (`headers.user-agent`), case aside. A field of several values (a list)
  holds when one of them does.
- **The operators**:

  | Operator | Holds when the field |
  |---|---|
  | `equals`, `contains`, `starts_with`, `ends_with` | is, holds, starts or ends with the value, case aside |
  | `matches` | matches the value, an RE2 regular expression |
  | `present` | is there (no value) |
  | `in_network` | is an IP address in one of the value's networks: CIDRs or addresses, by commas or spaces (`10.0.0.0/8, 2001:db8::/32`); an IPv4 address mapped into IPv6 is the IPv4 one |

  Each has a `not_` form (`missing` for `present`) that holds when it does
  not. A field that is missing meets no operator but the `not_` ones.
- **Checked when saved**: a path, a value where the operator takes one, a
  regular expression that compiles, networks that parse.

Core checks them on each fetch, after the strategy's state and before
picking its file: a recipient that does not meet them is refused like any
other refusal (`not_found`), no download taken, and the record says which
rule did not hold. The channel never sees a strategy's rules: it says who
asked, as it does for any fetch, and core decides.

Only an `active` strategy with a file there reaches the channel: core
tells the instance about it ([What core tells the
channel](#what-core-tells-the-channel)) and grants its fetches, each taking
one download off ([Asking for a file](#asking-for-a-file)). The channel
never learns of the others, nor of any strategy's state, files, rolling,
downloads or end: those are for operators, in the app.

## What core tells the channel

Core calls the instance on its `rpc_queue`
(`logos.channel.rpc.<instance>`) in the [AMQP envelope](../amqp-envelope/),
as it calls modules for [management](../module-management/):

| `type` | Direction | Summary |
|---|---|---|
| `distribution.sync` | core → channel | The instance's active strategies, all of them: what the channel serves from now on. |
| `distribution.update` | core → channel | The strategies that came to serve or whose params changed, and those that stopped. |
| `distribution.fetch` | channel → core | Asks for a strategy's file ([Asking for a file](#asking-for-a-file)). |

### A strategy as the channel gets it

```json
{
  "strategy_id": "3b241101-e2bb-4255-8caf-4136c566a962",
  "params": { "path": "/updates/setup.exe" }
}
```

- `strategy_id` is what the channel asks core for a file by.
- `params` are the strategy's values over the defaults the instance
  declared, for the params that apply (`when`): the channel reads no
  defaults of its own.
- That is all of it: a strategy the channel holds is one that serves now,
  and the file core picked comes with each grant.

### `distribution.sync`

The instance's active strategies, all of them, which replace whatever the
channel held. Request `payload`:

```json
{
  "strategies": [
    { "strategy_id": "3b241101-e2bb-4255-8caf-4136c566a962", "params": { "path": "/updates/setup.exe" } },
    { "strategy_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "params": { "path": "/tools/agent.zip", "save_as": "agent.zip" } }
  ]
}
```

Core sends one after the instance registers (a restart, a new session), when
core starts, every 10 minutes, and after a call to the instance failed.

### `distribution.update`

What changed in the set: the strategies that came to serve, or whose params
changed, each whole (`strategies`), and the ids of those that stopped
(`removed`). Request `payload`:

```json
{
  "strategies": [
    { "strategy_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479", "params": { "path": "/updates/setup-beta.exe" } }
  ],
  "removed": ["7c9e6679-7425-40de-944b-e07fc1f90ae7"]
}
```

Core sends one when the set changes:

- **A strategy comes to serve**: it becomes `active` (made so, turned on,
  given downloads, its end moved later or dropped), or comes to name the
  instance while active. It is in `strategies`.
- **Its params change** while it serves. It is in `strategies`, whole.
- **It stops**: turned off, its last download taken (or a sequence's last
  share), its end come (core watches the ends), deleted, left with no file
  there (its last deleted or moved out), or come to name another instance.
  Its id is in `removed`.

Core says no more than that: never why a strategy came or went. What leaves
the set as it was sends nothing: a download that leaves some, an end moved
but still ahead, a file renamed, a file added to a strategy or taken out of
one while it still has one.

### Order, and a call that fails

- **One call at a time to an instance**, the next once it answered: what
  changes while a call is out goes in the next update, as it is by then. So
  the calls come in the order core makes them, and the channel applies each
  as it comes.
- **Answer at once.** Store what came, and answer: core waits 10 seconds at
  most. The broker drops a call the channel had not taken by then (its
  expiration is the call's time), and one answered later has failed.
- **A failed call** (an error reply, or none within 10 seconds) is followed
  by a sync, 1 second later, then twice as long after each failure in a row,
  up to 5 minutes. A sync every 10 minutes puts right whatever was missed
  anyway, a call the channel finished too late included.
- **Only a registered instance is called.** Core keeps nothing for an
  instance that is down; it registers again, and a sync follows.

Reply `payload`: `{}`. Errors: `validation_failed` for a payload the channel
cannot read; any error reply counts as a failed call.

## Asking for a file

When the channel has someone to give a strategy's file to, it asks core for
one:
`distribution.fetch`, on `logos.core.rpc`, from the instance the strategy
names (the envelope's `source.instance`). Request `payload`:

```json
{
  "strategy_id": "3b241101-e2bb-4255-8caf-4136c566a962",
  "recipient": {
    "address": "203.0.113.7",
    "details": {
      "method": "GET",
      "path": "/updates/setup.exe",
      "headers": { "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)", "Accept-Language": "en-US" }
    }
  }
}
```

- `strategy_id` is the strategy the channel asks a file of.
- `recipient` is who the file is for, as far as the channel knows: none
  when it knows nothing. Core keeps it with the fetch's record and never
  acts on it.
  - `address` is their IP address (IPv4 or IPv6), when the channel has one.
  - `details` is anything else the channel knows of them, in its own
    structure, as a [log record's `attrs`](../module-logs/#batches) is: a
    JSON object whose nested objects stay nested (a request's method, path
    and headers; an account's name). The same limits: 128 values at most,
    each (a string, or the JSON of another value) up to 4 KiB, keys not
    empty. A channel that records the same fields in its log lines makes a
    record read like the request's log line. Its README says what they are.
    channel-core's `Fetch` cuts a recipient down to these limits.

Core grants it when the strategy names the asking instance, a registered
channel that declares distribution, the strategy is `active`, the recipient
meets its [rules](#rules), and its rolling has a file there to give. It picks the file and takes one download
off then, in one write that holds only while the strategy is still active
with a download left and has not changed since the file was picked (a
fetch that loses that race picks again): two fetches never take the last
download twice, nor one share twice. Reply `payload`:

```json
{
  "file": { "name": "setup.exe", "size": 1048576, "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08", "content_type": "application/vnd.microsoft.portable-executable" },
  "url": "/api/channel/distribution/3b241101-e2bb-4255-8caf-4136c566a962/16fd2706-8baf-433b-82eb-8c7fada847da?expires=1795695000&sig=2c6e…",
  "expires_at": "2026-11-26T12:10:00Z"
}
```

- `file` is the file core picked, what the link serves: its name, its size
  in bytes, its SHA-256 (in lowercase hex) and its content type. Fetches of
  one strategy may each get another file.
- `url` is a link to the file: a path on core's address (the channels'
  `LOGOS_CORE_BASE_URL`), signed for the file, good for 10 minutes
  (`expires_at`). `GET` it as often as needed within that time: core serves
  ranges, with the file's SHA-256 as its `ETag`; it answers 403 for a link
  that is not core's or has expired, and 404 for a file deleted since.
- **A grant is a download**, whether the channel follows the link once,
  resumes it, or serves the file from a copy it keeps (`sha256` tells it
  the copy is the file): core counts grants, not bytes.

Errors:

| Code | Meaning |
|---|---|
| `not_found` | The instance has no active strategy of that id for this recipient: it never had one, the strategy stopped (turned off, used up, ended, deleted, left with no file there, now naming another instance), or the recipient does not meet its rules. Core does not say which. |
| `unknown_instance` | The asking instance is not registered. |
| `validation_failed` | A malformed payload, or an instance that declares no distribution. |

A refusal changes nothing in the channel's set: a strategy that stopped
leaves it by core's update.

### What core records

Core keeps a record of every fetch of a strategy it has, granted or refused,
with the strategy's group: the group's page lists them, newest first. Each
says when, the file a grant gave (its name then; a refusal names none), the
strategy, the asking instance (and its kind), the recipient, and the
outcome. The page shows the details as the
Logs tab shows a log line's attrs: any field can be highlighted in every
row of the channel's kind, and the search matches each word against the
record's text and its fields as `path=value` (`headers.user-agent=curl`).

| Outcome | When |
|---|---|
| Granted | A download taken off; the record says how many were left after it. |
| Refused, turned off | The strategy is off. |
| Refused, ended | The strategy is past its end. |
| Refused, used up | It has no downloads left, or its sequence gave each file its share. |
| Refused, rules not met | The recipient does not meet the strategy's rules; the record names the rule that did not hold (or, for `any`, that none did). |
| Refused, another channel | The strategy names another instance. |
| Refused, no files | None of its files is there: deleted, being deleted, or moved out of its group. |
| Refused, channel not registered | The asking instance is not registered. |
| Refused, no distribution | The asking instance declares no distribution. |

The channel is still told only `not_found`, `unknown_instance` or
`validation_failed`: the reason is the operators'. A fetch of a strategy
core does not have (never made, or deleted) has no group to belong to and
is not recorded. A grant's record follows its file to another group, and
goes with the group or the operation; a file deleted from the group leaves
its records there.

## In channel-core

channel-core's `pkg/distribution` is the channel's side:
`distribution.New(schema, distribution.Options{CoreURL: …})` makes a
`Distributor`, which `channel.Run` takes as `Config.Distribution`: it
declares the schema, serves `distribution.sync` and `distribution.update`
into the set it holds, and calls core through the session's `CoreClient`.

- `Strategies()` and `Strategy(id)` are the strategies the instance serves
  now, each its id and params, and `Synced()` whether core sent the whole
  set since the channel started; `Options.OnChange` is told after every
  sync and update.
- `Fetch(ctx, id, recipient)` asks core for a file of strategy `id` for
  `recipient` (cut down to the limits) and, granted, opens the link: a
  `Download` whose `Body` streams the file and fails at its end when its
  size or SHA-256 is not the file's. Core's refusal is a
  `*distribution.Refusal` with its code.

## Design notes

**Core decides every download.** The downloads a strategy has left are kept
in one place and taken off in one write that checks the strategy is still
active: two instances, two requests at once or a resent call never hand out
more than the operator allowed. The channel's set is for knowing what it
serves; it never decides a download.

**A channel knows a strategy by its id and params alone.** That is all it
needs to serve one: the params say how, the id is what it asks core by, and
the file comes with each grant. What decides a download (on or off, the
end, the downloads left) stays with core, which decides it: the channel
cannot act on it or hand it on, and its set changes when what it serves
changes, not with each download. Core watches the ends, so the channel's
clock plays no part. A strategy that does not serve is not in the set at
all: to the channel, one turned off and one never made are the same.

**Every fetch is recorded, the refused ones too.** Who got a file, and who
asked for it after it stopped, are what operators distribute files to
learn: core decides each fetch, so it records each one with the reason the
channel is not told. It records decisions, not deliveries: a grant is a
download taken off, whether its bytes reach the recipient or not.

**Core picks the file, not the channel.** A strategy of several files is
one strategy to the channel: one id, one set of params, one place it
serves them (a path). Which file each download gets is decided with the
download, in the same write, from counts only core keeps: a channel could
not roll files fairly across its instances or its restarts, and needs to
know nothing of them to serve one. Each grant carries the file it gives.

**Rules are core's, on what the channel says.** A channel already tells
core who each fetch is for, in its own structure; rules read that
structure, so they need nothing of the channel and work alike for any.
Kept with the strategy and checked with the download, they never reach the
channel, which serves a strategy without knowing whom it is for. A
recipient refused by one strategy is refused as by any other: a channel
that tries another strategy at the same place on `not_found` serves
everyone else something else.

**A strategy names an instance, not a channel kind.** An instance is one
deployment, with its own address and settings; a strategy served by one
instance alone is served where the operator meant. An instance deployed
again under another id is another instance, and its strategies are edited
to name it.

**Files by link, not over the broker.** A file can be gigabytes: like a
build's files, it goes over HTTP from core, on a link only core signs, and
the broker carries the decision alone.

**Whole strategies, in order.** An update carries each strategy that
changed whole, not what changed in it, so a channel never applies a change
to a strategy it missed. Core makes one call at a time to an instance, so
its calls need no revision to be applied in order; a call core gave up on
is followed by a sync, and a sync every 10 minutes bounds what one the
channel finished late costs.

**No param reaches a minion, yet each is numbered.** Every field a channel
declares has a number, for uses to come; a minion config carries none of
these.
