---
title: "Sessions"
---

Every **new process** of a build ends up in a **session** of its own before
it does anything else. A session is what operators see in the Sessions page,
and what tasks are given to. This page covers how a process gets one (staging
and `hello`), what identifies its machine, how long a session lives,
persisted and late sessions, and what a minion does when an exchange fails.

## Staging

A process normally stages first, and the id its messages are sent under
changes twice on the way:

| Step | Request sent under | Sealed with | Item | Core answers |
|---|---|---|---|---|
| 1. Stage | build id | the build's own keys | `stage` | `stage_response`: a temporary id and new keys |
| 2. Hello | temporary id | the new keys | `hello` | `hello_response`: a session id |
| 3. Everything after | session id | the new keys | anything | as each item says |

A build may also **skip staging** and say `hello` straight under the build
id. The session then keeps the build's own keys:

| Step | Request sent under | Sealed with | Item | Core answers |
|---|---|---|---|---|
| 1. Hello | build id | the build's own keys | `hello` | `hello_response`: a session id |
| 2. Everything after | session id | the build's own keys | anything | as each item says |

- **All three ids are UUIDv4s** and travel the same way: the transport
  carries the id where it carries a build id (16 bytes, in the channel's
  own framing), and the channel passes it to core in `Logos-Build-Id`. Channels never know
  staging exists. Core finds the keys by the id: a session's, a temporary
  id's or a build's.
- **Under a build id** core takes one item, alone: a `stage` or a `hello`;
  **under a temporary id**, a `hello` alone. A message with anything else,
  or with more, gets `bad_message`, and nothing in it is taken. The
  exception is a `bind-call` minion's answer to core's `rehello` under the
  build id: its `hello` opens the session, and the rest of the answer is
  taken under that session, as any later answer is.
- **A build's own keys stay valid** after staging: the same build may run as
  several processes, on one host or several, and each stages on its own —
  unless an operator turns off **Allow new sessions** on the build, in which
  case core answers `stage` and `hello` attempts that would open a new session
  as unopened (while already-open sessions, including re-claiming an
  already-open persisted session, keep working).

### Stage

```cddl
stage = {
  0: 1,                 ; t: stage
  1: bstr,              ; key: the minion's RSA-2048 public key, DER
                        ;   SubjectPublicKeyInfo
  2: bstr .size 16,     ; corr: correlation id, random
}

stage_response = {
  0: 2,                 ; t: stage_response
  1: bstr .size 16,     ; tid: the temporary id, a UUIDv4, raw bytes
  2: bstr,              ; keys: new key material for the build's suite,
                        ;   encrypted with RSA-OAEP (SHA-256) under the key
                        ;   from stage
  3: bstr .size 16,     ; corr: the correlation id from stage
}

stage-keys = {          ; aes-256-cbc-hmac-sha256's key material, as keys
  1: bstr .size 32,     ;   holds it (encrypted): enc_key
  2: bstr .size 32,     ; mac_key
}
```

1. At start, the minion generates its own **RSA-2048 key pair**; the private
   key never leaves the process. It picks a random **correlation id**.
2. It sends a request whose only item is `stage`, under its build id, sealed
   with the build's own keys: only a minion of that build can stage.
3. Core generates **new key material** for the build's suite (for
   `aes-256-cbc-hmac-sha256`, a new `enc_key` and `mac_key`, 32 random bytes
   each), picks a **temporary id**, and keeps both for **one day**.
4. Core answers with the temporary id, the key material **encrypted with the
   minion's public key**, and the correlation id.
5. The minion checks the correlation id and decrypts the key material: for
   this suite, the CBOR map `stage-keys`, 71 bytes, well within
   one RSA-2048 OAEP operation (190 bytes at most).

### Hello

```cddl
hello = {
  0: 3,                 ; t: hello
  2: tstr,              ; os: GOOS-style, "windows", "linux", "darwin"
  3: tstr,              ; arch: GOARCH-style, "amd64", "arm64", "386"
  ? 1: uint,            ; pid: the minion's process; 0 or absent: none of
                        ;   its own (a channel acting as the minion)
  ? 11: uint,           ; machine_id's source, with 15: where its value
                        ;   came from, see Machine identity
  ? 15: tstr,           ; machine_id's value, with 11
  ? 4: tstr,            ; host: the host name
  ? 5: tstr,            ; user: as the OS reports it, e.g. "CORP\\svc_backup"
  ? 6: tstr,            ; domain: the host's Windows domain or workgroup
  ? 7: tstr,            ; proc: the process's image file name
                        ;   ("svchost.exe"), no path
  ? 8: uint,            ; integrity: low 1, medium 2, high 3, system 4,
                        ;   root 5, user 6
  ? 9: [* bstr],        ; addrs: local IP addresses, raw, 4 bytes or 16
  ? 10: tstr,           ; version: the minion implementation's own version
  ? 12: { * tstr => any },  ; x: the factory's own fields, text keys
  ? 13: bstr .size 16,  ; sid: the persisted session the build claims
  ? 14: { sleep },      ; sleep: the check-in schedule it starts with
  ? 16: uint,           ; conn: the connection it says hello through,
                        ;   its place in its connections, from 1: the
                        ;   hello's own (18) when it says them, else the
                        ;   build's
  ? 17: uint,           ; max_tasks: how many tasks it runs at once as it
                        ;   starts, 0 to 64; absent: it does not say. Any
                        ;   minion may (1: one at a time); one whose factory
                        ;   declares max_tasks must (Tasks and Results, Max
                        ;   tasks)
  ? 18: [+ connection], ; connections: the connections it has, in the
                        ;   order it tries them; absent: the build's
  ? 19: uint,           ; roundtrip_time: milliseconds from sending a
                        ;   message to core to the reply that answers it,
                        ;   as the minion measured its latest; absent: it
                        ;   has none to say
  ? 20: [* uint],       ; ops: the commands it has, by op in its build
                        ;   schema (draft, Commands); absent: the build's
}

connection = {
  1: tstr,              ; channel: the channel module it goes through
  2: tstr,              ; kind: the connection kind ("reverse-call", ...)
  ? 4: uint,            ; version: the connection schema version its
                        ;   params follow
  ? 5: { * uint => any },   ; params: the endpoint's, by field num
  ? 6: { * uint => any },   ; values: its connection parameters, by num
  ? 7: { ? 1: bool,     ; failover: auto
         ? 2: uint },   ;   fail_after
  ? 8: uint,            ; max_message: the largest message it carries;
                        ;   absent: the protocol's limit
}

sleep = (
  1: uint,              ; interval: milliseconds between check-ins;
                        ;   0: no wait, the next as soon as the last ends
  2: uint,              ; jitter: spread either way, percent of interval,
                        ;   0 to 100
)

hello_response = {
  0: 4,                 ; t: hello_response
  1: bstr .size 16,     ; sid: the session id, a UUIDv4, raw bytes
  ? 2: bstr,            ; data: optional factory-defined bytes (Hello Hook),
                        ;   up to 64 KiB
}
```

1. The minion sends its `hello` under the temporary id, sealed with the new
   keys (or, skipping staging, under the build id with the build's own keys),
   **alone**: core takes nothing else there. It asks for tasks
   ([`get_tasks`](../tasks-and-results/#asking-for-tasks)) in its first
   message under the session id.
2. Core creates a **session**, gives it those keys, and records the host and
   process. When the build's target declares a [`hello_hook`](../../hello-hook/),
   core calls `factory.hello` to run any operation side effects and
   collect optional `data` bytes for `hello_response`. A temporary id serves
   one `hello`. A `hello` again under it
   within 10 minutes (its reply lost on the way) gets the same
   `hello_response` (`data` included), and no other session opens; after that
   it no longer
   opens. One that opened no session (core failed while it was handled, or a
   `required: true` `hello_hook` failed closed)
   leaves the temporary id free for the `hello` again. Under the build id
   each `hello` opens a session: a minion that
   skips staging sends its `hello` again as the same message, which gets
   the reply it got.
3. Core answers with `hello_response`: the **session id** (and any `data`
   from `factory.hello`). Every message after
   that is sent under the session id and sealed with the session's keys, for
   as long as the process runs.

**The fields.** `os` and `arch` are required: core answers a `hello`
without them with `bad_message` (`HelloItem.Validate`). What it says is kept
on the session and read with each of its messages, so core bounds it, far
past any host's: each text 4 KiB, `x` 64 KiB, 1 024 addresses, 256
connections (a `connection_update` too); a `hello` past them gets
`bad_message`. A minion says its
machine id too, a source and a value together: it always knows one (it
falls back as far as a random id), though core takes a `hello` without it.
`pid` is the minion's process, 0 or left out for a minion with none of its
own (a channel acting as the minion, [agentless](../../agentless-channels/)).
The rest are optional: a minion cannot always learn its host or user (in a
sandbox, say). Core keeps and shows the numbered values by name: the
integrity level, the machine id as `"<source>:<value>"`, the addresses as
text.

- `os` and `arch` use the vocabulary of build platforms, so core shows them
  beside the build's platform and flags a mismatch (a 32-bit build on a
  64-bit OS).
- `integrity` is the Windows integrity level (`low`, `medium`, `high`,
  `system`), or elsewhere `root` or `user`. A level core does not know shows
  as its number.
- `user`, `domain` and `integrity` are the **process's own**, and only that.
  Who its work runs as instead (a stolen token, a become) is an
  [`identity`](../identity/)'s; a rehello says the process itself changed (an
  in-process `setuid`).
- `conn` names the connection the minion uses by its place in the build's
  connections (1 for the first): a minion carries no connection names, and
  core knows each one's kind and channel from the build. When it
  moves to another, it says so with a [`conn_update`](#connections).
- `connections` says the minion's connections itself, each as a build's
  [connection](../../minion-build/#connections) is (its endpoint's channel,
  kind, schema version and params, its connection parameter values,
  failover settings and `max_message`), numbered as the minion config
  numbers them. When a hello carries the list, core uses it
  for the session in place of the build's: `conn` and every `conn_update`
  are places in it, and the session's view lists it. Without it core takes
  the build's connections, as before. A rehello with a list replaces the
  one the session kept; one without keeps it. A `connection_update`
  ([Connections](#connections)) replaces it too, without a rehello.
  A session's connections have **no names**: each is its place, with its
  channel, kind and address ([Design notes](#design-notes)).
- `roundtrip_time` is the round trip the minion measured on its latest
  exchange before the hello, in milliseconds: from sending a message to
  core to receiving the reply that answers it (its `re`), by the minion's
  own clock. A staged minion's first hello says its `stage`'s, and a
  rehello its latest check-in's. A minion that has had no exchange yet (a
  first hello under the build id) leaves it out, and so does a `bind-call`
  page: it answers core's calls, and never waits on a reply of its own.
  Core only shows it: in the session's details, and in the tooltip of the
  Sessions table's **Last seen**. A rehello that says it replaces it; one
  without keeps the last. A session whose hellos never said one (a minion
  built before the field, a `bind-call` page) shows none: no row in its
  details, no line in the tooltip.
- `ops` (draft, [Dynamic Commands](../../dynamic-commands/)) lists the
  commands the minion currently holds, by `op` (`1` to `65535`, up to 256,
  unique). When a hello carries the list — an empty list `[]` included, for a
  bare loader built with no initial commands — core uses it for the session in
  place of the build's `commands`. Without it, core takes the build's
  commands. A rehello with `ops` replaces what the session kept; one without
  keeps it. A [`command_update`](#commands) replaces it too, without a
  rehello.
- A factory's own fields go under `x`, so a key core adds later never
  collides with one of them. Nothing declares them: core keeps them with
  the session as they came, and the session's details list them by their
  own keys.

**A `hello` under the session id** (a *rehello*) replaces what core recorded
of the host and process, and gets `hello_response` with the same session id
(and any `data` from [`factory.hello`](../../hello-hook/) when the target's
`hello_hook` declares `rehello: true`).
A minion may send one whenever they change.

```cddl
rehello = { 0: 6 }      ; t: rehello (core → minion)
```

The **`rehello` item** asks a minion for a `hello`. Core sends it as a
`bind-call` minion's first call, under the build id, and the page's
`hello`, sealed with the build's keys, opens its session ([bind-call
targets](../../channel-core-connections/#bind-call-minions-targets-and-sessions));
that answer is the one message under a build id that may carry more than
its `hello`. Under a session the item asks for the host and process again:
a minion that starts its exchanges says its `hello` in its next message.
Core sends `rehello` today only as a `bind-call` minion's first call.

## Machine identity

Host and user do not tell machines apart: two machines named `work`, each
with a `user`, are common (cloned VMs, a naming standard). So every `hello`
says a **machine id**: a source, by number, and a value. Core keeps it as
`"<source>:<value>"`, the source by name and the value lowercased, at most
256 characters, no spaces or control characters. The source says where the
value came from, so two sources never collide by chance and an operator sees
what kind of identity it is. The [file browser](../../file-browser/) keys a
machine's files by it.

Which sources a minion reads, and in which order, is **its factory's
choice**: core checks only the shape. What follows is a recommendation. A
factory that reads a source not listed asks for a number in the registry,
and core shows one it does not know as `source-<n>`.

The recommendation rests on two rules:

- **The same machine, the same id, whoever runs the minion.** Every source
  is one **any user** can read: none needs root or an administrator. Two
  minions on one host, one as root and one as a user, must not look like two
  machines: the file browser keys a machine's files by its id.
- **Quietly**: read a file, a registry value or a system call, nothing run,
  nothing that a monitor watches or that reaches the network.

A minion takes the **first** of these it can read, skipping placeholders:

| | Source | No. | Where | Notes |
|---|---|---|---|---|
| 1 | `smbios-uuid` | 1 | Windows `GetSystemFirmwareTable("RSMB")`: the SMBIOS system UUID | The hardware's or the VM's: survives reinstalls. Not through WMI: watched. Not on Linux, where the firmware's UUID (`/sys/class/dmi/id/product_uuid`) is root's only. |
| 1 | `mac-platform-uuid` | 2 | macOS `IOPlatformUUID`, through IOKit | Not by running `ioreg`. |
| 1 | `bsd-host-uuid` | 3 | FreeBSD `kern.hostuuid` | |
| 2 | `container` | 6 | the container's id, from `/proc/self/mountinfo` or the cgroup | Inside a container only, and before 3: an image's install id is every container's. |
| 3 | `linux-machine-id` | 4 | `/etc/machine-id`, else `/var/lib/dbus/machine-id` | New with each install; shared by clones that did not regenerate it. |
| 3 | `win-machine-guid` | 5 | `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`, from the 64-bit view | New with each install or sysprep; shared by clones made without sysprep. A 32-bit process reads it with `KEY_WOW64_64KEY`. |
| 4 | `hostname` | 8 | the host name | Does not tell apart the machines this is for, but stays the same. |
| 5 | `kept` | 9 | a random id the minion generates once and keeps, in a place every user shares and can read (`/var/tmp`, `C:\ProgramData`) | Names the minion's install, not the machine, and leaves a file or key on the host: only where the factory accepts that. Never under a user's home: each user's minion would make its own. |
| 6 | `ephemeral` | 10 | a random id for this process | Tells nothing apart across restarts; core can tell it from the source. |

- **Placeholders** are firmware values boards ship with instead of their own,
  shared by many machines: all zeros, all `F`s,
  `03000200-0400-0500-0006-000700080009`, or text such as "To be filled by
  O.E.M.", "Default string", "Not Settable". A minion skips them as if there
  were none. The protocol package has the list (`PlaceholderMachineUUID`),
  the sources' numbers (`MachineSMBIOSUUID`, …) and core's joined form
  (`MachineID`).
- **Not recommended**: sources only a privileged process reads (Linux's
  firmware UUID and serials, `/sys/firmware/dmi`), and a domain machine's
  computer account SID (`domain-sid`, number 7): reading it means asking LSA
  or a domain controller, and on Windows `win-machine-guid` always comes
  first. Their numbers stay in the registry.
- **A server an agentless channel reaches** over SSH, when the server's
  own machine id cannot be read: `ssh-host-key` (number 11), the SHA-256 of
  its host key in hex. It names the server before any login, and reading it
  runs nothing.
- **Not identities**, whatever they look like: `/proc/sys/kernel/random/boot_id`
  (new each boot), a network card's MAC address (randomized, or changed with
  the card), a volume's serial (copied with the disk image).

## Session lifetime

- A session waits **one day** for its **first check-in**: its first request
  under the session id, the proof that the minion got its session id. One
  nobody checks in to within the day is **closed** (its `hello_response` was
  lost, say, and the minion staged again). A `bind-call` page's session is
  checked in by the `hello` that opens it: the page answered core's own
  call, so core holds the session's id and nothing can lose it, and a page
  given nothing to do for a day stays open.
- After its first check-in, a session lives **as long as core keeps it**: it
  does not expire.
- Core **closes** a session that expired waiting, and every session of an
  operation that is deleted. A closed session is gone from the operation, but
  core keeps its id and keys for **30 days** (a **tombstone**): a message
  under it still opens, and core answers with a sealed `err`
  `session_closed`. After 30 days core forgets it, and its messages no longer
  open.
- A new process of the build starts over, with a new session, unless its
  build has a persisted session.

## Persisted sessions

A minion whose host reboots starts again, and would open a new session each
time. An operator who wants it back in the same session builds it **with a
persisted session**. Factories that support it say so in their [build
schema](../../minion-build/#the-build-schema) (`persisted_sessions`); core
gives the factory the session id in the build request (`session_id`), and the
factory builds it into the minion. One persisted session per build, chosen
when the build is made:

- **A new persisted session.** Core **reserves** a session id with the build.
  A reserved session has no keys, host or number yet and is not in the
  operation's sessions; the minion's first `hello` claims it, and it opens
  there like any session. A reservation does not expire (a build may be
  deployed weeks later); it goes with its build, or its operation, while
  unclaimed.
- **An existing session**: "Build with persisted session" on a session, or
  "Build again" from a build that persists one. The new build's minion takes
  the session over when it starts, replacing the process there.

How a claim works:

1. The minion stages as always, then **claims** the session: its `hello`
   carries `sid`, the persisted session's id.
2. Core honours the claim when the message is from the build that names the
   session (under that build's temporary id, or straight under its build id)
   and the session is open. The session **takes the claim's keys** (the new
   ones from the stage, or the build's own) and the `hello`'s host and
   process; core answers `hello_response` with the claimed `sid` and records
   the restart. Its connections are the new process's: the ones its `hello`
   says, else its build's; the earlier process's list goes, and a place past
   the new one is no longer said. No session keys are built into a minion:
   only the build's own, as always. The earlier holder's persistent
   connections no longer serve the session: what core pushes goes to the
   new process. In its next message core asks the new process which of the
   session's running tasks it has (a [`reack`](../tasks-and-results/#tasks-the-minion-lost),
   asked until a message carrying it got across): those the process before
   ran end, unless it acks them.
3. A claim core does not honour (the session closed, of another build, or
   unknown) **opens a new session** instead, as a `hello` without `sid` does:
   the minion works, and `hello_response` says which session it got (unless new
   sessions are turned off on the build, in which case core refuses to open a
   new session).
4. **One holder at a time; the newest claim wins.** The process that held the
   session before still opens its next message with the keys it has: core
   keeps a session's last 4 replaced keys for 30 days. It answers, sealed,
   `err` `session_replaced`. That process starts over **without claiming**,
   in a session of its own, so two copies of a build never take the session
   from each other in turn.

## Late and lost sessions

Core marks a session **late** when it missed a check-in, and **lost** when it
missed three, by the schedule the minion says it keeps. What a check-in is
depends on the minion's connection:

| Connection | A check-in | Late and lost |
|---|---|---|
| `reverse-call` | each message the minion sends | by its schedule |
| `reverse-persistent` | each message, and its open connection | while connected, never; after, from when it closed, by its schedule: how soon it will be back |
| `bind-call` | each call that reaches the page | by its schedule, when the page says one (core then calls on it); never without one |
| `bind-persistent` | each message, and the open connection itself | never: the connection says whether the minion is there (connected, not connected on purpose, unreachable since) |

A minion that moves to a `bind-persistent` connection stops being late;
one that moves off it is late again by its schedule from its next
check-in.

```cddl
sleep_update = { 0: 5, sleep }   ; t: sleep_update
```

- The minion says its schedule in its `hello` (`sleep`), and again with a
  `sleep_update`, in any message, whenever it changes (a task that changes
  how long it sleeps, say). A rehello may carry it too.
- On every check-in, and on every schedule, core sets the session's
  **`late_at`**: the last check-in (the `hello`'s time before the first) plus
  the interval stretched by its jitter, plus 30 seconds of grace for slow
  networks. A session is late once the time is past `late_at`.
- With it core sets **`lost_at`**: the last check-in plus three intervals
  stretched by their jitter, plus the same grace. A minion that sleeps an
  hour is lost after about three hours; one that checks in every second,
  after about half a minute. One whose interval is 0 (no wait) is late
  and lost at once after the grace: 30 seconds without a check-in.
- A minion that never said its schedule is taken to keep a day's, on a
  reverse kind: its session goes late after a day without a check-in, and
  lost after three. A `bind-call` page that says none is neither: core
  calls it when there is something for it, so its silence says nothing.

Late and lost only describe a session: it stays open, nothing is sent to its
minion, and a lost minion that checks in again is on time at once. In the
Sessions page, "Last seen" is green while a session is on time or connected
(a persistent connection serving it open), yellow once it is late and gray
once it is lost, and its filter picks any of the three: "on time or
connected", "late", "lost". Its tooltip shows the round trip the minion
last said ([`roundtrip_time`](#hello)), when it said one. Core records a session connected when its minion
first speaks over a persistent connection of its own, and clears it when its
last closes, when another process claims the session, and as core starts,
since the connections went with the process before.

Every message is a check-in, updating the session's `last_seen` timestamp,
active address, and message counters.

## Connections

A minion's connections are the ones its `hello` says (`connections`), else
its build's. A minion with several uses one at a time, and says which:
in its `hello` (`conn`), and with a `conn_update` whenever it moves to
another, whatever moved it: an operator's [`switch_connection`](../../task-results-and-actions/#switch_connection),
a fallback after failures, its own logic. A `hello` that names none is
taken to come through the connection that carried it, when only one of its
connections fits (the hello's, else the build's): the only connection, else its only one of the kind
and the channel the message came through (a target's, for a `bind`
minion). When more fit, the minion has to say: core would not know its
connection, nor that connection's `max_message`.

```cddl
conn_update = {
  0: 14,                ; t: conn_update
  1: uint,              ; conn: the connection it uses now, its place in
                        ;   its connections (the hello's, else the
                        ;   build's), from 1
  ? 2: tstr,            ; reason: why, at most 256 bytes
                        ;   ("operator", "fell back after 5 failures")
}
```

- A `conn_update` whose `conn` is past the minion's connections (its
  hello's, else the build's) gets `bad_message`, and nothing is recorded.
- The message carrying it goes **over the new connection**: core learns of
  the move from a message that came through it.
- Core keeps the connection in use on the session, and the moves it
  reported, the latest 32, with when, from which, to which and why. The
  session's view lists its connections by place, channel, kind and
  address, with the one in use, and a
  **Switch to** button on each other one when the minion has a command for
  `switch_connection`.
- A hello's `connections` may differ from the build's (a minion that added
  one, or dropped one it could not use): core keeps the list on the session
  and checks each entry as it checks a build's connection (a channel it
  knows, a kind that channel carries). A hello whose list does not pass is
  answered with `bad_message`; a `conn` past the list's end is too.
- The session, its keys and its schedule stay the same whichever connection
  carries it. A rehello through another connection moves `conn` too, without
  a change recorded.

### Refreshing the connections

```cddl
connection_update = {
  0: 31,                ; t: connection_update
  1: [+ connection],    ; connections: the minion's connections now, in
                        ;   the order it tries them, as a hello's (18)
  ? 2: uint,            ; removed: the place, in the list before, of the
                        ;   connection it took out (remove_connection);
                        ;   absent: none taken out
}
```

A minion says its connections again with a `connection_update` whenever
they change (one added, one dropped, a setting changed), as it says its
schedule with a `sleep_update`:

- It goes in **any message**, beside other items; core answers nothing to
  it. A rehello with `connections` does the same.
- Core checks the list as a hello's (a channel it knows, a kind that
  channel carries) and **replaces the session's** with it:
  `conn`, every later `conn_update` and the session's view use it from
  then on. A minion whose hello said none starts having its own here, in
  place of the build's.
- The connection in use stays the same place. A list too short for it is
  refused: say the move first, with a `conn_update` before the
  `connection_update` (in the same message, or an earlier one). Items are
  taken in their order: a `conn_update` after it names a place in the new
  list. A list that does not pass gets `bad_message`, and the session
  keeps the one it had.
- **A connection taken out** ([`remove_connection`](../../task-results-and-actions/#remove_connection))
  is said by its place in the list before (`removed`): the ones after it
  moved up a place, and core moves what it keeps with them. The place in
  use, when it was after it, is one less: the same connection, no move. An
  update that says it removed the connection in use, or a place past the
  list before, gets `bad_message`.
- No move is recorded: the list changed, not the connection the minion
  uses. The moves recorded before keep the places they had then.

## Commands

:::caution[Draft]
An agreed design, not built yet ([Dynamic Commands](../../dynamic-commands/)).
:::

A minion's active commands are the ones its `hello` says (`ops`, key `20`),
else its build's `commands`. Whenever its loaded commands change — after an
operator's [`load` or `unload`](../tasks-and-results/#adding-and-removing-commands)
(`command_ctl`), or on the minion's own initiative (for example unloading an
idle module on a timer) — the minion reports its full list of active `op`
numbers again with a `command_update`:

```cddl
command_update = {
  0: 33,                ; t: command_update (minion → core)
  1: [* uint],          ; ops: the commands the minion has now, by op
                        ;   (1 to 65535), up to 256, unique
}
```

- **The minion is the source of truth.** Core never adds or removes a
  session's commands on its own when a `load` or `unload` task ends: the
  session's available commands, actions and op-less composites change when
  `hello` or `command_update` says so.
- It goes in **any message**, beside other items (typically in the same
  message as the `result` of the `command_ctl` that changed them); core
  answers nothing to it. A rehello with `ops` does the same.
- **Validation.** Up to 256 entries, each `1` to `65535` and unique in the
  list; a list outside those bounds or with a duplicate `op` gets
  `bad_message`, and the session keeps the commands it had.
- **Persisted sessions.** When a new process claims a [persisted
  session](#persisted-sessions), its opening `hello` sets the session's
  commands to what the new process actually holds (`hello.ops` when present,
  else the claiming build's `commands`), clearing any commands that lived only
  in the previous process's memory.

## Feedback

A minion tells its operators what goes wrong on its side, and what is worth
their knowing, what it would otherwise only log on the host, with
`feedback` items:

```cddl
feedback = {
  0: 18,                ; t: feedback
  1: bstr .size 8,      ; id: the minion's own, random: core keeps one entry
                        ;   per id in a session, so a message sent again
                        ;   adds nothing
  2: uint,              ; level: 1 warning, 2 error, 3 info; a later one
                        ;   reads as a warning
  3: tstr,              ; msg: what happened, for people, 1 KiB at most
  ? 4: tstr,            ; code: the factory's short tag for the kind of
                        ;   problem ("checkin_failed"): lowercase letters,
                        ;   digits, _ - and ., 64 bytes at most
  ? 5: task-id,         ; task: the task it is about
  ? 6: uint,            ; at: when it happened, unix seconds
  ? 7: uint,            ; count: how many times (the minion folds repeats)
}
```

- **Any minion may send it, in any message**, under its session, on every
  connection kind: with a check-in, over a persistent connection, in a
  page's answer to core's call. Core answers nothing: the message that
  carried it went, and one sent again adds nothing.
- **Core keeps it with the session**: the newest 1,000 entries, gone with
  the operation. The session counts the errors, warnings and info that
  came since someone last marked them read; read is the same for everyone
  of the operation (**Mark all read**).
- **Core adds its own**, of the session itself, beside the minion's: kept,
  counted and ignored as the minion's are, marked as core's, with codes
  that start `core.`. A restart, a new process claiming the persisted
  session, is info, `core.restart`, saying which process took over from
  which; a non-ephemeral machine ID change on a claim or hello is warning,
  `core.machine_id_changed`.
- **Operators ignore a kind of it, one session at a time**: an entry's
  code, or for an entry with no code its exact message. Ignored entries
  are kept and shown, dimmed, and flag nothing, whatever their level:
  neither the session nor the task they are about. The rule is the same
  for everyone of the operation, and holds for the session alone; another
  session's entries of that kind flag it until ignored there too. Adding
  or removing a rule marks the session's entries of its kind at once, and
  counts the session's and its tasks' feedback again; entries to come are
  marked as they come. A session holds 100 rules at most. So a warning
  that comes back for a problem no one can mend is ignored, rather than
  flagging the session again after every read.
- **Factories can seed default ignore rules**: a factory's [build
  schema](../../minion-build/#the-build-schema) may declare
  `default_feedback_ignores` (at schema level and/or per `minion` target) as a
  list of feedback codes (for example `core.restart` for short-lived or
  stateless minions, or noisy factory diagnostics). When a new session opens,
  those codes are copied into the session's ignore rules attributed to the
  factory default. Operators can remove any seeded rule on a specific session
  just like one they added themselves; changing the factory schema affects
  new builds and sessions only, never existing sessions.
- **An error or a warning marks the task it is about** in its list, unless
  ignored; info marks nothing.
- **Operators see it** in the Sessions table, beside the session's number
  (the icon of the gravest level unread: an error's, a warning's, info's), in the
  session's **Feedback** tab (newest first, paged, by level and by a word
  of its message or code, with the session's ignore rules), as a count of
  unread errors, warnings and info on the session's console tab, and on
  the task it is about.
- **A polling minion sends it with its next check-in**, at once rather
  than on its schedule.

What a minion sends is its own: what it would only log, such as check-ins
that failed several times in a row, a connection it refused, or a command
that crashed (an error: the task fails, the minion goes on); info is what
is no trouble but worth knowing, such as a fallback it took. A minion that
keeps a bounded number unsent, and folds the same one into a count
(`count`), sends no flood when a long outage ends.

## Identity

Who a minion's work runs as when not its process's own (a stolen token, a
become) is not the hello's: the minion says it with an `identity` item.
[Identity](../identity/) has the item, the order it goes in with the acks,
and what core keeps and shows.

## When an exchange fails

A session's keys live only in the process that staged it, so starting over
never mends a failure on the way: it only leaves a dead session behind. A
minion that starts its exchanges (every kind but `bind-call`) keeps its
session through everything but a word from core. A `bind-call` page starts
nothing: a call that fails is core's to retry ([bind-call
minions](../../channel-core-connections/#bind-call-minions-when-core-calls)).
Over a persistent connection, a failure is the connection dropping: the
minion connects again (`reverse-persistent`) or waits for core's next dial
(`bind-persistent`), in the same session.

| The minion gets | It means | The minion |
|---|---|---|
| no reply, a timeout, a refused connection | the channel cannot be reached | keeps the session, and checks in on its schedule |
| any failure from the channel (over HTTP, a plain 404, say) | something failed on the way: core down, the channel not registered, a message core did not accept | keeps the session |
| a sealed reply with `err` `session_closed` | core closed the session | starts over |
| a sealed reply with `err` `session_replaced` | another process claimed the persisted session | starts over, without claiming |
| a sealed reply with another `err` | core refuses something in the message | keeps the session, and logs it |
| a sealed reply | all is well | carries on |

- **The channel never says why.** A message core does not open (an unknown
  id, a frame that fails its checks), a replayed one, and every trouble
  between the channel and core look the same to the client: one failure (a
  plain 404 over HTTP, say), as for any request that is not a minion
  message at all.
  Whoever probes a channel learns nothing from the answers. What core has to
  tell a minion, it tells inside a sealed reply, which only the minion can
  open and nobody can forge.
- **The backstop.** Core cannot speak about a session it no longer knows (one
  forgotten after its 30 days, or lost with core's data). So a minion whose
  exchanges have **all failed for 24 hours** starts over on its own.
- **Starting over** is staging again from the beginning: a new key pair, a
  new correlation id, a new `stage` (or a new `hello` under the build id). A
  stage or `hello` whose reply did not come is better sent again first: the
  same message gets the reply it got, and a new `hello` under the same
  temporary id gets the session the first opened (both within 10 minutes).
  One refused, or still unanswered, is tried again on the minion's
  schedule, with a new key pair each time; a minion that starts over at
  once leaves the session its lost `hello` opened behind, which
  closes after a day without a check-in.

## Timings

| | |
|---|---|
| A temporary id and its keys | 1 day, or 10 minutes after its `hello` |
| A reply core keeps for its message sent again | 10 minutes, at most 64 KiB |
| A session's first check-in | within 1 day, or it is closed |
| A closed session's tombstone | 30 days |
| A persisted session's replaced keys | 30 days, the last 4 |
| Late and lost grace | 30 seconds |
| A minion's backstop | 24 hours of failed exchanges, then it starts over |

## Design notes

- **Why staging hands out new keys.** A staged process talks under keys that
  never left core except encrypted to that process's own RSA key: whoever
  reads the keys out of an artifact can stage on their own, but cannot open
  a staged session's messages. A session that skipped staging uses the
  build's own keys, so anyone with the artifact can read it: skipping trades
  that protection for one round trip less and no RSA in the minion.
- **Why the temporary id is a UUIDv4.** It takes the build id's place in the
  transport and in `Logos-Build-Id`, so channels and channel-core carry it
  without knowing staging exists.
- **Why a session's connections have no names.** A build's connections
  have names, and a minion carries none: it says its connections by place.
  Core used to name a session's own list by place, from the names the
  session had, and a list that changed under them (a persisted session
  claimed by a rebuilt minion with other connections, an edit that swapped
  one) kept names that no longer said what the connections were. A place
  with its channel, kind and address is always true, and the address says
  what a name tried to.
- **Why a machine id, not the host.** Sessions come and go (restarts,
  persisted sessions replaced, a second minion on the same host); the
  machine stays. The file browser keeps one snapshot per machine because of
  it.
