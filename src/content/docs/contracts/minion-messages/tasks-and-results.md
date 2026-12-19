---
title: "Tasks and Results"
---

Operators give a session's minion **tasks** from its console in the Sessions
page; the minion runs them and sends back **results**. This page covers how
an exchange goes, how a minion asks for tasks, a task and its arguments,
acknowledging and cancelling, results, and listings of the host's file
system. What a result's `data` means, command by command, is in [Task Results
and Actions](../../task-results-and-actions/).

## How an exchange goes

Who starts an exchange is the connection's kind's ([Mechanics by
connection kind](../#mechanics-by-connection-kind)):

- **Through the sync call (`reverse-call`) the minion checks in.** It sends
  a message every check-in interval (`checkin_interval` with
  `checkin_jitter`, from its connection), or sooner when it has something to
  send, or when core asked with a [`poll`](#coming-back-sooner). Core answers.
- **Over a persistent connection** the minion sends what it has when it has
  it, and core sends too: tasks within the minion's allowance, cancels, a
  held stream's go. The minion acknowledges what core sent, with `re` or in
  its next message.
- **A `bind-call` page answers calls**: core starts every exchange, and the
  page's answer carries `re`.
- **Core answers every message it takes.** When it has something to say,
  with a sealed reply whose `re` is the request's `id`. When it has
  nothing, through the sync call, with **204** (no reply: the channel tells
  the minion as its transport says nothing), after it took the message's
  items; over a socket every request gets a sealed reply, empty or not, so
  the minion knows it arrived.
- **Items count as delivered on a sealed reply with the matching `re`, or a
  204.** On a failure from the channel, a timeout, or no answer, the
  minion sends them again: in
  a later message under a new `id`, or as the same message, which gets the
  reply core kept for it ([Freshness and
  replay](../wire-format/#freshness-and-replay)). Core does the same with
  what it sends: what the minion did not acknowledge goes again.
- **Every item can be sent again safely.** Results are taken once by
  `(task, seq)`, chunks by `(xfer, off)`; acks and hellos are the same each
  time. So nothing needs exactly-once delivery: both sides resend until the
  other confirms.

## Coming back sooner

```cddl
poll = {
  0: 16,                ; t: poll (core → minion)
  1: uint,              ; within: milliseconds, a day at most
}
```

A minion that starts its exchanges checks in on its schedule, which may
be an hour; core cannot reach it before then. When core expects something
of the minion's to go on any moment, it says so in its reply: **`poll`**,
come back within `within`, sooner than the schedule. It holds for that one
wait; the next reply says it again while it still applies. Core sends it
through the sync call only (over a persistent connection it pushes
instead), when something of the minion's may go on any moment:

- a [stream](../file-transfers/#streaming-a-file) it holds has its
  downloader or uploader there: within a second;
- a [tunnel](../tunnels/)'s items go: at once while they go; with a stream
  open, 250 ms while bytes went in the last 5 seconds, slower as it stays
  quiet (a second after 10 seconds); a second with no stream open;
- a [composite](../../task-outsourcing/) task's decision is pending: within
  a second;
- what core has for a [delegate](../delegation/) did not fit the reply (at
  once), or a step of its waits for its answer (within a second);
- the reply could not carry all core had for it (at once).

A minion that does not know `poll` answers `unknown_item` and keeps its
schedule.

## Asking for tasks

How many tasks a minion runs at once is its build's business, so the minion
asks:

```cddl
get_tasks = {
  0: 7,                 ; t: get_tasks
  ? 1: uint,            ; max: at most this many; absent, no limit of the
                        ;   minion's. 0 is invalid.
}
```

- **Core puts tasks in a reply only when the request has a `get_tasks`**, and
  never more than `max`. A minion that is busy leaves it out and gets no new
  task, whatever else its request carries.
- **`get_tasks` can share a request** with results, acks, chunks or a
  rehello (a `hello` under the session id): a minion that finishes a task
  may send its result and take the next task in one round trip. Or it
  leaves `get_tasks` to its scheduled check-ins, so its tasks come at its
  schedule's pace: with a 5-minute check-in interval and a limit of one, a
  queue runs one task every 5 minutes, each result sent as soon as it is
  ready. Which one is the minion's choice. A first
  `hello`, under a temporary id or the build id, goes alone
  ([Sessions](../sessions/#hello)): the minion asks for tasks in its first
  message under the session id. The exception is a `bind-call` page's
  answer to `rehello`, whose `get_tasks` core takes under the session the
  `hello` opened.
- **`max` absent** means no limit of the minion's: core sends what it has,
  32 tasks a message at most, within one message's
  [limits](../wire-format/#limits), and the rest in later replies. A minion
  that wants nothing leaves `get_tasks` out.
- **Tasks sent before and not acked come first**, and count toward `max`: a
  minion whose reply with tasks was lost gets them again on its next
  `get_tasks`.
- **Only tasks wait for `get_tasks`.** `cancel`, `command_ctl`, `max_tasks`,
  acks, chunks, `stage_response` and `hello_response` come whenever core has
  them, so a minion busy with a long task can still be told to stop it or
  load/unload a command.
- **One `get_tasks` per request.** A second is a `bad_message`.
- **On a persistent connection** `get_tasks` is a standing allowance of
  unfinished tasks ([Connections](../../channel-core-connections/#get_tasks-on-a-persistent-connection)),
  and `max 0` takes none for now: a minion pauses with it.

## Max tasks

Every minion has a limit of tasks at once. A task of a tunnel action
([Tunnels](../tunnels/): a proxy, a forward, a terminal, either way) holds no
place in it, on either side, as long as it runs. Its factory sets it in one
of two ways:

- **The factory's own** (one at a time, say): the minion may say it in its
  `hello`, and the session shows it ("max 1 · set by its factory"); nothing
  changes it. A minion that does not say shows "max not reported".
- **The operators'**, for a factory that declares `max_tasks` ([Minion
  Build](../../minion-build/)): the build's as the minion starts, which an
  operator changes live from the session (**Tasks** in its record: the
  pencil). Its minion must say it in its `hello`, and takes the
  `max_tasks` item, which carries it both ways:

```cddl
max_tasks = {
  0: 17,                ; t: max_tasks
  1: uint,              ; max: tasks at once, 0 to 64
}
```

- **Core → minion: the limit to have.** It goes in every message core
  sends the minion, after the cancels and before any task, whatever the
  minion runs and whether it asked for tasks, until the minion says it has
  it. Not a task: a task would wait for a free slot (the very limit it
  changes), and after a limit of 0 none could reach the minion again. Core
  sends it only to a minion whose build's factory declares `max_tasks`.
- **5 tries at most.** A minion that takes it says so in its very next
  message; one that never does (one that does not know the item answers
  `unknown_item`, which names the item only by its place in a message core
  no longer has) is sent it in 5 round trips, then no more: the session
  says the minion did not take it. A try counts once its message got
  across, and once a round trip: messages core pushes before the minion
  speaks again count one. Setting it again, or the minion saying a limit
  (a `rehello`), tries again.
- **Minion → core: the limit it has**, in its next message (at once, not
  on its schedule) after core's, and whenever it changes on its own. Core
  records it as the session's; its `get_tasks` follow it: through a call,
  the room the limit leaves (none asked when it is full); on a persistent
  connection, the limit itself, a standing allowance core counts the
  unfinished tasks against.
- **The `hello` says the limit the minion starts with** (key 17). A minion
  whose `hello` says none gets no `max_tasks`, whatever its factory
  declares.
- **0 pauses**: no new tasks; what runs goes on, and `cancel` still
  reaches it.
- **The operator's limit stays with the session**: a process that claims
  it later (a [persisted session](../sessions/#persisted-sessions), or a
  `rehello` saying another) gets it again.
- **A build sets the starting limit** for a factory that declares
  `max_tasks` ([Minion Build](../../minion-build/)), 5 unless the operator
  says otherwise.
- **From the console**: `max_tasks <max>`, core's own command in such a
  session's console. Core keeps it as a task, running ("max tasks 5 → 8: on
  its way to the minion") until the minion says it has the limit (done:
  "the minion runs 8 at once now"; at once when it has it already), or does
  not take it, or a newer limit (another `max_tasks`, the session's Tasks)
  replaces it (failed, saying which). Nothing goes to the minion as a task:
  a task would wait for a free slot, the very limit it changes.

A minion may run its tasks side by side, their parts sharing each
message's room; an `exit` that stops the tasks running beside it ends each
cancelled, their ends sent before exit's.

## Adding and removing commands

:::caution[Draft]
An agreed design, not built yet ([Dynamic Commands](../../dynamic-commands/)).
:::

On a session whose build includes the command loader (`command_loader`), an
operator adds or removes minion commands live with core's `load` and `unload`
commands (or the session's **Commands** view). Once any factory payload has
been prepared ([`factory.commands.prepare`](../../dynamic-commands/#factorycommandsprepare)),
core sends the instruction to the minion as a `command_ctl` item:

```cddl
command_ctl = {
  0: 34,                ; t: command_ctl (core → minion)
  1: task-id,           ; task: the load or unload task's id
  2: 1 / 2,             ; action: 1 add (load), 2 remove (unload)
  3: [+ uint],          ; ops: target commands by op (1 to 65535), unique
  ? 4: bstr,            ; payload: factory bytes inline, when small and within
                        ;   the connection's max_message
  ? 5: file-offer,      ; file: pull transfer {xfer, name, size, sha256} when
                        ;   the factory payload is sent in chunks
}
```

- **Does not wait for `get_tasks`.** Core sends `command_ctl` after `cancel`
  items and before `task` items, taking no slot in `max_tasks`, so commands
  can be loaded or unloaded even when task slots are full or paused at `0`.
- **Payload delivery.** `payload` (`4`) and `file` (`5`) are mutually
  exclusive, and both are absent when no factory bytes are needed (for example
  an `unload` without `remove_prepare`). When the factory returned bytes that
  fit inline within the message's budget (16 KiB at most), core puts them in
  `payload`; when larger (or over a connection with a small `max_message`),
  core offers them in `file`, and the minion pulls them with `ack {xfer,
  next}` and `chunk` exactly as [core sending a
  file](../file-transfers/#core-sending-a-file).
- **Acknowledging, resending and cancelling.** Keyed by `task` (`1`) like a
  `task`: the minion acks receipt with `ack {tasks: [task]}` so core stops
  resending `command_ctl`, remembers `task` for 24 hours so a duplicate never
  applies twice, and honors `cancel {task}` while pulling chunks or applying
  the operation.
- **Applying and reporting.** Once the minion has the payload (verified
  against `file`'s `size` and `sha256` when chunked), it loads or unloads the
  requested `ops` and sends back:
  1. [`command_update`](../sessions/#commands) (`t` 33) carrying its full active
     `op` list as it stands now (the minion's word is what updates the
     session's commands, even on a partial failure of a batch), and
  2. `result` (`t` 10) for `task` with `done: true`, `ok` (`true` when every
     requested op succeeded, `false` with `err` otherwise) and optional `out`.

## Tasks

```cddl
task = {
  0: 8,                 ; t: task
  1: task-id,           ; task
  2: uint,              ; cmd: the command's op in the build schema
  ? 3: { * uint => arg },  ; args: by their params' num in the build schema
}

; a credential param's arg is the credential, a credential_list's an
; array of them, in order (Credentials, "What a module gets"): a minion
; has no way to look one up by its id.

file-offer = {          ; a file or stream param's arg
  1: xfer-id,           ; xfer: the transfer, core's pick, one a task
  2: tstr,              ; name: the file's name as uploaded, no path
  ? 3: uint,            ; size: the whole's (not a stream's)
  ? 4: bstr .size 32,   ; sha256: the whole's (not a stream's)
  ? 5: true,            ; stream: the file is streamed to the minion
}
```

A task names its command by its **`op`** and each arg by its param's
**`num`**, the numbers the build schema gives them
([Commands](../../minion-build/#commands)): a minion dispatches on numbers
its factory compiled in, and carries no command or param names. Operators,
core and the API name commands and params by `id` and `key` as before; core
puts the numbers in when it sends the task. Core fills in defaults and checks
the args before the task is queued, so a minion gets every arg that has a
value or a default. Each type's CBOR form (a duration in milliseconds, a
datetime in unix seconds, a file as its `file-offer`, a credential itself)
is in [Field Types](../../field-types/#types).

- **Core sends a task again**, when asked, until the minion acks it or a
  result for it arrives. Over a connection kept open it is on its way until
  its ack comes back: the same connection carries it again only after 30
  seconds without one, the wait doubling each time to 5 minutes. Another
  connection carries it at once, and so does each reply to a request and
  each call.
- **The minion runs each task once**: it keeps the ids of the tasks it
  received in the last 24 hours.
- **A task the minion cannot run** (a command its build lacks, an `op` it
  does not know, an arg of the wrong type) gets a `result` `{done: true, ok:
  false, err: …}`.
- **A task too large for the connection** (its item more than the
  connection's `max_message` takes, [Limits](../wire-format/#limits)) never
  goes: core ends it failed, saying the sizes. Tasks that fit go in the
  messages after, as many as each holds.
- **A command that works over some kinds only** (its build schema's
  [`kinds`](../../minion-build/#commands)) is refused when queued on a
  session whose minion uses another kind: an operator switches it first.
- `help`, `connect`, `disconnect`, `max_tasks`, `load` and `unload` are core's
  own commands: core runs them and they never go out as `task` items
  ([Commands](../../minion-build/#commands), [Adding and removing
  commands](#adding-and-removing-commands)). A core command still running (a
  `connect` waiting for its dial, a `max_tasks` for the minion's word, a
  `load` or `unload` for its `command_ctl` result) takes none of the minion's
  room: core counts only the minion's `task` items against its `get_tasks`.
- A command with [`preprocess` or `postprocess`](../../task-processing/) (a
  draft) waits in core before dispatch (`PREPROCESSING`), taking none of the
  minion's room while its factory prepares its wire args and files, and after
  its `done` part (`POSTPROCESSING`) while its factory shapes the result.
- A [composite](../../task-outsourcing/) command's task waits in core,
  taking none of the minion's room, while its factory's code runs the
  session's other commands as subtasks, before and after the command's own
  op, each an ordinary task; one with no `op` never goes out.
- A [factory command](../../factory-commands/)'s task never goes out: the session's factory runs it, taking none of the minion's room.
- A task queued with a time waits in core until then
  ([Scheduled tasks](#scheduled-tasks)), and one an agent gives through a
  key that needs approval until an operator approves it
  ([Tasks awaiting approval](#tasks-awaiting-approval)).

### Scheduled tasks

An operator may give a task a time (`queueMinionTask`'s `at`; the
console's command form has **Schedule**, a command line `--at=`, unless
the command has a param called `at`, which keeps the option). Core
keeps the task **scheduled** (`SCHEDULED`), and nothing of it goes anywhere
before that time: the minion is not offered it, a preprocessed or composite
command's factory is not called, a factory command's factory is not offered it. At
its time it goes on as one queued then would: queued for the minion (it
goes with the minion's next exchange, or at once over a connection kept
open), its factory's code called, or offered to its factory.

- **A date and time**, after now: one past is refused. So is a time for
  core's own commands, which run at once. Tunnel tasks (`tunnel`,
  `reverse_tunnel`) validate their arguments when queued and defer opening
  their Core port, reverse listener, or VPN until the scheduled start time (if
  opening fails then, the task ends `FAILED`).
- **Checked as it is queued**, as any task: its args, its files and its
  credentials are the task's from then on.
- **Stop** cancels it at once, as nothing of it went out. **Run now**
  drops its time (`runMinionTaskNow`): it goes on at once.
- **The minion learns nothing of it**: it gets the task at its time, as
  any task, so a minion of any build takes one.

### Scheduled stop

An operator (or an agent key that allows commands) may also schedule a
task to stop automatically, either at a wall-clock time (`stopAt`, an RFC
3339 date and time after now and after `at`) or after a run duration
(`runFor`, a Go duration such as `30m` or `2h` counted once execution
starts: its ack or first result on the minion, when an instance accepts
a factory command, or when a composite command begins composing).

- **At queue time or while open**: given on `queueMinionTask` (in the
  console's command form under **More options**, or `--stop-at=` on a
  command line taking either a date/time or a duration), or set, changed
  or cleared on any open task with `setMinionTaskStop`. Passing `runFor`
  on a task already running sets its stop time from now.
- **Tunnels and delegates take one**: `tunnel`, `reverse_tunnel`, and
  delegate tasks accept a scheduled stop; only core's own commands take none.
  commands and composite subtasks do not.
- **What happens at its time**: core stops the task as **Stop** does
  (`cancel_reason: "scheduled stop"`), asking a composing task's factory
  to clean up once. The minion learns nothing of the schedule ahead of
  time.

### Tasks awaiting approval

An AI agent gives a task through MCP with an agent key that allows
commands ([Agents and MCP](../../../guides/agents-and-mcp/#agent-keys)).
When the key asks first, core keeps the task **awaiting approval**
(`AWAITING_APPROVAL`), nothing of it gone anywhere, as a scheduled one.

- **Any operator of the operation decides**, in the session's console:
  **Approve** (`approveMinionTask`) lets it go on as one queued then
  would, or wait scheduled when it has a time that has not come;
  **Reject** (`rejectMinionTask`) cancels it, its reason saying who did.
  The task keeps who decided and when. An agent decides nothing.
- **30 minutes** at most: nobody having decided, core cancels it ("not
  approved within 30 minutes").
- **What cannot be scheduled cannot wait**: core's own commands and a
  tunnel's are refused to such a key.
- **Stop** cancels it at once. A session's row says how many of its tasks
  await approval (`MinionSession.awaitingApproval`).
- **The minion learns nothing of it**, as of a scheduled task.

## Acknowledging

```cddl
ack = {
  0: 11,                ; t: ack
  ? 1: [* task-id],     ; tasks: tasks received
  ? 2: xfer-id,         ; xfer, with next: the receiver has every byte of
  ? 3: uint,            ;   the transfer before next
  ? 4: bool,            ; hold, with xfer: the transfer waits (see File
                        ;   transfers)
  ? 5: bstr,            ; ctx, with xfer: the transfer's ctx (see File
                        ;   transfers)
}
```

A minion acks the tasks it received with `tasks`, in its next message: core
stops sending them. `xfer`, `next` and `hold` move a file transfer along
([File transfers](../file-transfers/#chunks)).

The ack is also where core records who a task runs as: the session's
identity when the ack came, unless the task said its own. A message may
carry several acks, in the order the minion took the tasks, so a change of
the session's identity between them covers only those after it
([Identity](../identity/#message-order)).

## Cancelling a task

```cddl
cancel = {
  0: 9,                 ; t: cancel
  1: task-id,           ; task
  ? 2: bstr,            ; ctx: the ctx of the task's newest part that said
                        ;   one (Resuming a task)
}
```

When an operator stops a task, core sends `cancel` with **every reply** until
the task ends; a task not sent yet is cancelled in core at once and never
goes out. The minion stops the task and still sends a final `result`
(`done`). A `cancel` for a task the minion does not have gets an `err`
`unknown_task` naming it (`task`), and core ends it cancelled: a minion that
lost a task (it restarted) does not leave it stopping for good. A task
still unacknowledged after 3 cancels that got across (one a round trip)
most likely never reached the minion: core ends it cancelled. Either end is
core's own word: a done part the minion sends after it (its reply to the
first was lost) still says how the task ended, and is kept. A minion that
answers a cancel for a task whose end core has not had yet acks it (it has
the task), and sends its done part again. Core also
asks on its own when a minion may have lost tasks ([Tasks the minion
lost](#tasks-the-minion-lost)). A task whose
parts said a `ctx` gets it on its `cancel`, and one whose parts did not gets
its transfer's (a file going either way, or a stream): a minion that keeps
nothing ends the task from there (its next `seq`), a page removing a
partial upload.

## Tasks the minion lost

```cddl
reack = {
  0: 19,                ; t: reack (core → minion)
  1: [+ task-id],       ; tasks: those core thinks the minion has, 256 at
                        ;   most
}
```

Core counts a task running from its `ack` until its last `result`. A
minion can lose one in between: a process that restarts has none of the
tasks the one before ran, and a channel acting as the minion (an
[agentless](../../agentless-channels/) one) runs its commands inside its
connection to the server, so they go when that connection goes. Core is not
told: without asking, it would show the task running for good, and count it
against the minion's [`get_tasks`](#asking-for-tasks) room, so a minion
that lost as many tasks as it runs at once would get no more.

So when the minion comes back in a way that may have lost them, core asks
with a `reack` naming the tasks it thinks the minion runs:

- **after a claim**: a new process took the [persisted
  session](../sessions/#persisted-sessions) over;
- **over a new `bind-persistent` connection**, at the minion's first message
  under its session there: the commands of a channel acting as the minion
  ran inside the connection that went.

It goes once, in core's next message to the minion that gets across (the
reply to the message that brought the minion back, or a push; one that
failed, or that its codec wrote only part of, leaves it for the next), as
many tasks as the message has room for and the rest in the next. The minion answers in its
next message:

- an **`ack`** naming those it has: running, or ended with an end core has
  not had yet (it sends that end as it would). They go on; over a
  `bind-persistent` connection they are the new connection's, which [stays
  open](../../channel-core-connections/#bind-persistent-connections-opening-and-closing)
  while they run;
- an **`err` `unknown_task`** naming each it does not have (`task`, with
  `item` the `reack`'s place): core ends it failed, or cancelled when an
  operator had asked to stop it.

A minion that does not take a `reack` answers `unknown_item`, and core
knows no more than before: the tasks stay as they were, and a `cancel`
still ends one the minion does not have. A minion that keeps its tasks
across restarts (on disk, say) acks them.

## Resuming a task

```cddl
resume = {
  0: 15,                ; t: resume
  1: task-id,           ; task
  2: bstr,              ; ctx: as the task's newest part said it, 1024
                        ;   bytes at most
}
```

A minion that keeps nothing between messages (a
[`bind-call`](../../channel-core-connections/#bind-call-minions-when-core-calls)
page) cannot carry a long task (a walk) through one exchange: one answer is
768 KiB at most, a call ends with its channel's timeout. It hands the task
over instead: a part that is not done says where the minion stands
(`ctx`, its own bytes: core never reads them), and core answers it with
`resume`, giving them back. The minion goes on from there, and its next
part says the next `ctx`, until a part says `done`.

- **Core keeps the newest part's `ctx`** on the task: a call that fails
  loses no walk, as the next call core makes to the page carries the
  `resume` again; and a `cancel` carries it, so the minion can end the task
  where it stood.
- **Sent once a part asks**: a part without `ctx` gets no `resume`; a
  minion that keeps its own state never sees one. Once an operator stops
  the task, no `resume` goes: the `cancel` does.

## Results

```cddl
result = {
  0: 10,                ; t: result
  1: task-id,           ; task
  2: uint,              ; seq: 0, 1, 2, …, the parts of one task's output
  ? 3: bool,            ; done: the last part; ok is then required
  ? 4: bool,            ; ok: the minion did what the task asked
  ? 5: bstr,            ; out: output as raw bytes, in the host's own encoding
  ? 6: tstr,            ; err: what went wrong, with ok: false
  ? 7: { * any => any },  ; data: structured output, its command's
                        ;   result's shape: numbered for core's results
  ? 8: int,             ; exit: the exit code of a process the task ran,
                        ;   done part only
  ? 9: [* listing-piece],  ; ls: what the task saw of the file system,
                        ;   Listings
  ? 10: bstr,           ; ctx: where the minion stands with the task, on a
                        ;   part that is not done (Resuming a task)
  ? 11: [* reg-piece],  ; reg: what the task saw of the Windows registry,
                        ;   Registry listings (draft)
}
```

A task's output comes in **parts**, `seq` 0, 1, 2, …, the last with `done`. A
long task streams them as it goes; a short one may send one part. A part can
carry what a person reads (`out`), what a program reads (`data`), listings
(`ls`), registry listings (`reg`), or several of these.

- **`out`** is the output as raw bytes, as the command produced it: no
  conversion, so a host's code page (866 on a Russian Windows, 850 or 1252 on
  others) and binary output pass unchanged. stdout and stderr may be mixed in
  it. Core and the web app decode it by guesswork, and offer the bytes as a
  download where they do not decode. The parts' `out` join in `seq` order.
- **`data`** is structured output, such as a walk's progress or a process
  list, in the shape of its command's [result](../../task-results-and-actions/)
  (named in the build schema). The data of core's results travels numbered,
  and core names it as it takes the part; a factory's own shape (a command
  without a result) keeps its text keys, and shows as raw JSON. Data core
  only shows, that no other result fits, can be a
  [`table`](../../task-results-and-actions/#table): columns the data
  names, and rows; what happened over time, an
  [`event_sequence`](../../task-results-and-actions/#event_sequence):
  event types the data names, and events at their times, which
  core keeps apart from the data. Core checks each part, keeps it as
  CBOR, and joins the parts by the result's rule. Output too big for one
  message goes in several parts.
- **`ok`** says whether the minion did what the task asked. **`exit`** is what
  a process the task ran reported, so a program that exits with 1 is still
  `ok: true`, and a command the minion could not start is `ok: false` without
  `exit`. Only commands that start a process have one (`shell`); those the
  minion carries out itself (`ls`, `download`) do not. A process killed by a
  signal has no exit code: the minion says so in `err`.

How core keeps a task's parts (the done part is the last, a late part fills a
gap, output and data share 4 MiB, missing parts are flagged) is in [What core
does with a result](../../task-results-and-actions/#what-core-does-with-a-result).
Operators read a task's output and data in its console; the bytes as they came
download from `GET /api/v1/minion-tasks/{id}/output`, and the data as a CBOR
sequence from `GET /api/v1/minion-tasks/{id}/data`.

A minion sends `out` as its host wrote it, with no conversion: a Windows
console program's output is in the host's OEM code page (CP866 on a Russian
one), not UTF-8. Core reads the output as UTF-8 unless an operator picked
another encoding for the session; the console's encodings table shows a
piece of the output read in each one core knows, to pick from. The pick
holds for every task of the session, and the download is the same bytes
whatever it is.

## Listings

What a task saw of the host's file system travels as **listings**, on its
result parts (`ls`), beside or instead of `out` and `data`: a directory's
entries, read by any command (an `ls` of one folder, a walk over many). Core
keeps them in the machine's [file browser](../../file-browser/) as they come.

```cddl
listing-piece = {
  1: uint,              ; id: which listing of the task, 0, 1, 2…
  2: uint,              ; part: which piece of it, 0, 1, 2…
  ? 3: bool,            ; last: the listing's last piece
  ? 4: tstr,            ; path: the directory, absolute, as the host
                        ;   writes it
  ? 5: "/" / "\\",      ; sep: the host's separator
  ? 6: tstr,            ; parent: the directory above, left out at a root
                        ;   (path, sep, parent: part 0 only, which needs
                        ;   path and sep)
  ? 7: [* entry],       ; entries
  ? 8: bool,            ; partial: some entries could not be read, not the
                        ;   whole
  ? 9: uint,            ; err: the directory could not be read at all
                        ;   (denied 1, not found 2, other 3): part 0, last,
                        ;   no entries
  ? 10: [* tstr],       ; owners: the owner and group names its entries
                        ;   name, each once
  ? 11: tstr,           ; err_msg: more on err, for a person
}

entry = {
  1: tstr,              ; name
  2: uint,              ; type: dir 1, file 2, link 3, other 4
  ? 3: uint,            ; size
  ? 4: int,             ; modified: unix seconds
  ? 5: uint,            ; mode: the host's own bits, st_mode (Unix) or the
                        ;   file attributes (Windows)
  ? 6: uint,            ; owner: its place in the piece's owners, from 1
  ? 7: uint,            ; group: its place in the piece's owners, from 1
  ? 8: tstr,            ; target: a link's
  ? 9: bool,            ; hidden
  ? 10: { * tstr => any },  ; x: the factory's own fields, text keys
}
```

```mermaid
flowchart LR
    T[A task's result parts] -- "ls: pieces" --> C[Core]
    C -- each piece, as it comes --> S[(The machine's file browser)]
    C -- "a dir_listing command: its first listing" --> D[The task's data]
```

- **A listing is one directory**, numbered `id` within its task. An `ls`
  sends one; a walk sends one a folder.
- **It comes in pieces**, numbered `part` from 0, the last with `last`. The
  first names the directory; every piece adds entries. One result part can
  carry pieces of several listings, and one listing can span several parts.
- **Whole** is a listing whose pieces 0 to `last` all came and none says
  `partial`. Only a whole listing tells core what the folder no longer has;
  one cut short adds what it has.
- **`err`** is a directory the minion could not read: one piece, `part` 0
  and `last`, no entries, the reason as a code (permission denied, not
  found, other) with `err_msg` for more. Core marks the folder so, by the
  code's name.
- **Entries as the host has them.** An entry's `mode` is the host's bits, not
  their rendering, and its `owner` and `group` are places in the piece's
  `owners`, so names that recur (every file `root`) travel once a piece. Core
  names it all as it takes the piece: the type by name, the mode as the host
  shows it (`-rw-r--r--` as `ls -l` does, or on Windows `-a-h--` as
  PowerShell does, by the session's `os`), the owners by name.

Core, as each result part comes:

1. **Takes its pieces into the file browser at once**, not when the task
   ends: a long walk fills the browser as it goes, and a stopped one keeps
   what it saw. A listing's time is when core took its first piece (not the
   minion's clock); every piece of it shares it. A piece that comes before
   its listing's first (a part resent late) waits for it.
2. **Keeps them apart from the task's output and data**: listings do not
   count toward its 4 MiB (nor do an
   [event sequence's](../../task-results-and-actions/#event_sequence)
   events, kept apart the same way).
3. **Makes a [`dir_listing`](../../task-results-and-actions/#dir_listing)
   command's data from its first listing** (`id` 0), so its task shows what
   it read as any task's data.

## Registry listings

:::caution[Draft]
An agreed design, not built yet.
:::

What a task saw of a Windows host's registry travels as **registry listings**,
on its result parts (`reg`), beside or instead of `out` and `data`: a key's
subkeys and values, read by any command (a single key query, a walk over a
subtree, a host-side search). Core keeps them in the machine's [registry
browser](../../registry-browser/) as they come.

```cddl
reg-piece = {
  1: uint,              ; id: which key listing of the task, 0, 1, 2…
  2: uint,              ; part: which piece of it, 0, 1, 2…
  ? 3: bool,            ; last: the key listing's last piece
  ? 4: tstr,            ; path: the key, from its hive ("HKLM",
                        ;   "HKLM\\SOFTWARE\\Microsoft"): part 0 only, required
                        ;   there
  ? 5: int,             ; modified: the key's last write time, unix seconds
                        ;   (part 0 only)
  ? 6: [* reg-subkey],  ; subkeys
  ? 7: [* reg-value],   ; values
  ? 8: bool,            ; partial: not the whole key (cut short, or a search's
                        ;   matches)
  ? 9: uint,            ; err: the key could not be opened at all (denied 1,
                        ;   not found 2, other 3, as a listing's): part 0,
                        ;   last, no subkeys or values
  ? 10: tstr,           ; err_msg: more on err, for a person
  ? 11: tstr,           ; sid: for HKCU, the user SID of the hive that was
                        ;   opened ("S-1-5-21-…"): part 0 only
  ? 12: tstr,           ; user: for HKCU, the account name of the hive that was
                        ;   opened ("CORP\\alice"): part 0 only
}

reg-subkey = {
  1: tstr,              ; name: the subkey's name in the key, never empty,
                        ;   without "\\"
  ? 2: int,             ; modified: unix seconds, as RegEnumKeyEx reports it
  ? 3: { * tstr => any },  ; x: the factory's own fields, text keys
}

reg-value = {
  1: tstr,              ; name: "" for the key's unnamed (Default) value
  2: uint,              ; type: Win32 REG_* value type (none 0, sz 1,
                        ;   expand_sz 2, binary 3, dword 4, dword_be 5,
                        ;   link 6, multi_sz 7, resource_list 8,
                        ;   full_resource_descriptor 9,
                        ;   resource_requirements_list 10, qword 11, or any
                        ;   other Win32 dwType)
  ? 3: uint,            ; size: the value's full size on the host, in bytes
  ? 4: reg-data,        ; data: inline up to 16 KiB; omitted when empty
  ? 5: bool,            ; truncated: true when the host's value exceeded
                        ;   16 KiB and data holds only its prefix (or nothing)
  ? 6: { * tstr => any },  ; x: the factory's own fields, text keys
}

reg-data = tstr / [* tstr] / uint / bstr
```

```mermaid
flowchart LR
    T[A task's result parts] -- "reg: pieces" --> C[Core]
    C -- each piece, as it comes --> S[(The machine's registry browser)]
    C -- "a reg_key command: its first listing" --> D[The task's data]
```

- **A registry listing is one key**, numbered `id` within its task, split across
  pieces `part` `0` to `last` just as a directory listing is: a key with
  thousands of subkeys (`HKCR\CLSID`) or values spans as many pieces and result
  parts as it needs.
- **`path` starts with a standard hive**, short or full (`HKLM` or
  `HKEY_LOCAL_MACHINE`, `HKCU` or `HKEY_CURRENT_USER`, `HKU` or `HKEY_USERS`,
  `HKCR` or `HKEY_CLASSES_ROOT`, `HKCC` or `HKEY_CURRENT_CONFIG`), with `\`
  between key names; core normalizes the hive to its short name. Under `HKCU`,
  `sid` and `user` report the SID and account name (`LookupAccountSidW`) of the
  **target user hive** that was opened (not the calling process's own user when
  a privileged session opened another user's `HKCU`), so core scopes the `HKCU`
  tree to that target user while still recording the session that ran the task
  ([`HKCU` per host user](../../registry-browser/#hkcu-per-host-user)).
- **Whole versus `partial`.** A key listing whose pieces `0` to `last` all
  came and none says `partial` tells core what subkeys and values the key no
  longer has. One marked `partial` — cut short, or carrying only the subkeys
  and values a [`search_reg`](../../task-results-and-actions/#search_reg)
  matched on that key — adds and updates what it carries without marking
  missing siblings gone.
- **`err`** is a key the minion could not open: one piece, `part` 0 and `last`,
  no subkeys or values, with the same error codes as a directory listing
  (`denied` 1, `not_found` 2, `other` 3) and optional `err_msg`.
- **Values by their Win32 `REG_*` type, capped at 16 KiB.** `type` is the
  host's `dwType` as `RegEnumValue` reports it. `data` is `tstr` for `sz` (1),
  `expand_sz` (2) and `link` (6) (UTF-8, without the trailing NUL); `[* tstr]`
  for `multi_sz` (7); `uint` for 4-byte `dword` (4) and `dword_be` (5) and
  8-byte `qword` (11); and `bstr` for `none` (0), `binary` (3), resource types
  (8–10), any unknown `dwType`, or a string/integer value whose raw bytes on
  the host are malformed (such as a `REG_DWORD` whose length is not 4 bytes).
  A value's inline `data` is at most **16 KiB** (`16 384` bytes of UTF-8 or raw
  bytes); beyond that, the minion sets `truncated: true`, reports the full host
  byte count in `size`, and sends at most a 16 KiB prefix (or omits `data`).

Core handles each piece as it handles a directory listing's:

1. **Takes its pieces into the registry browser at once**, stamped with when
   core took `part` 0, waiting for `part` 0 if a later piece arrives first.
2. **Keeps them apart from the task's output and data**, outside the task's
   4 MiB budget (save while a command with `postprocess` runs, when pieces are
   held back until `postprocess` finishes).
3. **Makes a [`reg_key`](../../task-results-and-actions/#reg_key) command's
   data from its first registry listing** (`id` 0).

## Open questions

- **Unsolicited data.** Output that belongs to no task (a minion-side
  monitor) would need an `event` item.
