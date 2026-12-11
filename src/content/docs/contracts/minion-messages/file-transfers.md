---
title: "File Transfers"
---

Files move between a minion and core in **chunks**, in either direction, for
a task. A file is either **kept** by core (up to a size limit) or **streamed**
through it (any size; one within the limit kept too, as it passes). Four
flows, all made of the same `chunk` and `ack` items:

| Flow | Direction | The task's action | Core keeps it | Who sets the pace |
|---|---|---|---|---|
| [A minion sending a file](#a-minion-sending-a-file) | minion → core | [`download_file`](../../task-results-and-actions/#download_file); a [`screenshot`](../../task-results-and-actions/#screenshot)'s picture | yes, in its minion files bucket | the minion, acked by core; a cap may slow it ([a capped transfer](#a-capped-transfer)) |
| [Core sending a file](#core-sending-a-file) | core → minion | [`upload_file`](../../task-results-and-actions/#upload_file) | it was kept already (a task file) | the minion, pulling; a cap may slow it ([a capped transfer](#a-capped-transfer)) |
| [Streaming a file](#streaming-a-file) | minion → core → a downloader | [`stream_file`](../../task-results-and-actions/#stream_file) | a copy, within its size limit | the downloader, or a cap ([a capped transfer](#a-capped-transfer)) |
| [Streaming a file to a minion](#streaming-a-file-to-a-minion) | an uploader → core → minion | [`upload_stream`](../../task-results-and-actions/#upload_stream) | no | the uploader and the minion, or a cap ([a capped transfer](#a-capped-transfer)) |

How operators start and watch each flow in the web app (Download, Upload
here, the stream's link and curl command) is in [Task Results and
Actions](../../task-results-and-actions/).

## Chunks

```cddl
chunk = {
  0: 12,                ; t: chunk
  1: xfer-id,           ; xfer: the transfer, 16 random bytes
  2: uint,              ; off: where data starts in the whole
  3: bstr,              ; data: at most 512 KiB, and within the
                        ;   connection's max_message
  ? 4: uint,            ; total: the whole's size, in the first chunk (off 0)
  ? 5: bstr .size 32,   ; sha256: of the whole, in the last chunk
  ? 6: task-id,         ; task: the task the transfer belongs to, in the
                        ;   first chunk
  ? 7: tstr,            ; name: the file's name, or its path on the host,
                        ;   in the first chunk
  ? 8: bstr,            ; ctx: the transfer's ctx, at most 1024 bytes
                        ;   (below)
}
```

The receiver answers with an [`ack`](../tasks-and-results/#acknowledging)
naming the transfer:

| `ack` field | Means |
|---|---|
| `xfer` with `next` | the receiver has every byte before `next`: go on from there |
| `hold` (with `xfer`) | the transfer waits: send (or, pulling, ask for) nothing more until an ack without `hold` |
| `ctx` (key 5, with `xfer`) | the transfer's ctx (below) |

**The transfer's ctx.** A minion may put its own bytes, at most 1024, on
its chunks and acks (`ctx`): core never reads them, and the chunk, ack or
`err` core sends to answer that item carries them back. A minion that keeps
nothing between messages (a [`bind-call`](../../channel-core-connections/#bind-call-minions-when-core-calls)
page) keeps there what it needs to go on: the file's path, where it writes
it, the SHA-256 it expects. Being inside the sealed message, it is as
private as the rest. Core echoes the ctx of the item it answers. A
stream's acks may come unasked (a downloader came or made room, an
uploader's bytes came), so core keeps a stream's ctx: a stream to core
keeps its announcement's, a stream to the minion its latest ask's, and
every ack of the stream carries it.

These rules hold for every flow, on every [connection
kind](../#mechanics-by-connection-kind):

- **Sized by the connection.** Chunks are 512 KiB at most, smaller where
  the connection carries less (its `max_message`): core sizes those it
  sends to the room its message has, and a minion sizes its own.

- **In order only.** The receiver keeps a chunk only when it starts where it
  has the file (`off` = its `next`); one sent again, or out of order, is not
  kept twice, and the ack says where to go on from. A lost message costs a
  chunk sent again, nothing more. Two copies of one chunk that come at once
  (sized for two connections) are taken one after the other: the second
  starts where the first left the file.
- **Resumable.** The sender always continues from the receiver's `next`, so a
  transfer resumes after a restart of either side.
- **Checked.** The last chunk (`off` + its size = `total`) carries `sha256`
  of the whole, which the receiver checks.
- **Ended with its task.** A task that ends, stopped or failed, while its
  file moves ends the transfer; what was received is dropped. A transfer
  that would begin after its task ended is refused.

## A minion sending a file

A file core asked for, kept in core (a `download_file` task, or a
`screenshot` task's picture):

1. The minion picks the transfer's `xfer` and sends the first chunk, `off` 0,
   with `total`, `task` and `name` (the file's path on its host; a
   screenshot's, a name alone: the picture is on no file system). It sends
   the next chunk in each message, from where core's last ack said, and
   checks in again **at once** while it has a chunk to send.
2. Core keeps each chunk in order and acks the new `next`.
3. With the last chunk (and its `sha256`), core joins the file and checks its
   size and SHA-256, in the background: the file is kept, or failed with
   why. The minion ends the task with the
   [`file_download`](../../task-results-and-actions/#file_download) data (a
   picture: the [`screenshot`](../../task-results-and-actions/#screenshot) data) once core has every byte.

Core refuses a chunk with an `err` naming it, and the minion ends the task
failed with the reason:

| `code` | When |
|---|---|
| `unknown_task` | a first chunk naming no task of the session, or a task that ended; a chunk from past 0 of a transfer core does not have |
| `bad_message` | a task whose command sends no file (no result `file_download` or `screenshot`), a chunk past `total`, a last chunk without `sha256`, or a transfer that ended |
| `too_large` | a file over core's limit (`MINION_FILE_MAX_SIZE`, 2 GiB by default) |

A task has one file coming. A first chunk in another transfer (a minion
that lost what it kept and started the file over) ends the one before,
its chunks dropped. A transfer with no chunk for a day is given up, its
chunks dropped.

## Core sending a file

A file an operator uploaded to core for the task (a **task file**), sent to
the minion (an `upload_file` task). The minion **pulls** it: each ack asks
for the next chunk, and core's reply brings it. Pulling works the same on
every kind (through the sync call core can only answer, and a page keeps
no file open between calls) and lets the minion set the pace.

1. The task names the file in an arg of type `file`, a
   [`file-offer`](../tasks-and-results/#tasks): `{xfer, name, size, sha256}`. Core picks `xfer` per task, so the same file sent to two tasks is
   two transfers. `name` is the file's name as uploaded (no path); `size` and
   `sha256` are the whole's.
2. The minion gets ready to write (it checks the destination, opens a
   temporary file next to it), then asks for the first chunk:
   `ack {xfer, next: 0}`. A minion that cannot write the file ends the task
   failed without asking, and nothing is sent.
3. Core answers each ack with the chunk from `next` (the first with `total`
   and `task`, the last with `sha256`), in the room its reply has left once
   its other items are in; with too little room (under 4 KiB, or under what
   the connection's messages have for a chunk when that is less) it sends
   none, and the minion asks again. The minion writes the chunk and asks again **at once**.
   Its ack is also how far it has the file: core shows that as the task's
   progress.
4. With every byte written, the minion says so with one more ack (`next` the
   file's size: core sends nothing for it, and the progress reads whole),
   checks the size and SHA-256 against the arg's, moves the temporary file
   into place, and ends the task with the
   [`file_upload`](../../task-results-and-actions/#file_upload) data. A file
   that does not check out ends the task failed, its temporary file removed.

A chunk that came twice is written once (the minion keeps its own `next`).
Core answers an ack it cannot serve with an `err`, and the minion ends the
task failed:

| `code` | When |
|---|---|
| `unknown_task` | a transfer no task of the session has, or whose task ended (but an ack saying the minion has the whole file, which may come with the task's end) |
| `bad_message` | a `next` past the file's size, or a file core no longer has |

## Streaming a file

A file of any size, sent straight to whoever downloads it (a `stream_file`
task), and kept in core as it passes when it is within core's limit for kept
files (`MINION_FILE_MAX_SIZE`, 2 GiB by default: [core's
copy](#cores-copy-of-a-stream)). It is [a minion sending a
file](#a-minion-sending-a-file) with two differences: the minion first
announces the file without data, and core's acks may say `hold`. Core acks a
chunk when its downloader has room for it, so the downloader sets the pace;
it acks `next` where the downloader wants the bytes from, so a download
resumed from any offset is the minion reading from there again.

1. The minion opens the file and sends a first chunk with no `data`: `off` 0,
   `total`, `task` and `name`. Core answers `ack {xfer, next: 0, hold: true}`:
   the stream waits for a downloader.
2. While held, the minion sends nothing of the transfer. When the stream
   may go on (a downloader came; it took a chunk from a full window; it has
   every byte, which ends the task), core tells the minion the way its
   connection allows: over a persistent connection it pushes the stream's
   ack; a [`bind-call`](../../channel-core-connections/#bind-call-minions-when-core-calls)
   page is called with it, and its ctx. A minion that polls hears it in a
   reply: it checks in on its own schedule while no downloader is there,
   and while one is, core's replies ask it to come back within a second
   ([`poll`](../tasks-and-results/#coming-back-sooner)). The minion holds,
   so an ack core sends on its own never crosses a chunk of its.
3. A downloader attaches (`GET /api/v1/minion-streams/{task}`, with a `Range`
   to resume). Core sends `ack {xfer, next}` without `hold`, `next` where the
   downloader wants the bytes from: at once, pushed over a persistent
   connection serving the session (the minion holds, sending nothing, so the
   ack crosses no chunk of its); through calls, in the reply to its next
   check-in. The
   minion sends the chunk from `next`, at once and again with each ack; an
   ack may set `next` back (a download resumed from earlier), and the minion
   reads from there. Its chunk from 0 says `total`, `task` and `name` again,
   as any first chunk does.
4. Core passes each chunk to the downloader through a small buffer (a few
   chunks, shared by core's instances). When the buffer is full, or the
   downloader goes away, core acks with `hold`; a downloader that goes
   leaves none of its chunks in the buffer.
5. The last chunk carries `sha256` when the minion read the whole file in
   order once; a stream resumed from the middle may end without it. When the
   downloader has every byte, core acks `next` = `total`, and the minion ends
   the task with the [`file_stream`](../../task-results-and-actions/#file_stream)
   data.

A stream ends when its task does: stopped by an operator (core sends no more
acks, cuts the download, and the minion closes the file), or after **an hour
with no downloader**, when core cancels the task. A file that grows while
streamed is sent as far as the size announced; one that shrinks fails the
task.

### Core's copy of a stream

For a file within the limit, core keeps each chunk it passes to the
downloader, from the start on, as it keeps [a sent file's](#a-minion-sending-a-file):
a chunk passed again (a download resumed from earlier) adds only what the
copy lacks. Once the last comes, core joins them and checks the whole
against its `sha256`; a stream resumed from the middle may end without one,
and the copy is kept with its own. The copy is a kept file like a
download's: the task's Data tab shows it once it is whole, and the
[file browser](../../file-browser/) opens it.

A stream that goes on past what core has (a download resumed from further
on), a chunk core cannot keep, or a stream stopped before its end leaves no
copy; the download goes on all the same. Over the limit core keeps nothing,
and the file browser marks the file streamed, not downloaded.

## Streaming a file to a minion

A file of any size, sent to the minion as its uploader sends it to core, with
nothing kept in core (an `upload_stream` task). It is [core sending a
file](#core-sending-a-file), the minion pulling it, with three differences:

1. The task's `stream` arg is `{xfer, name, stream: true}`: core knows neither
   the size nor the SHA-256 when the task goes out. The first chunk says
   `total`, which core learns from its uploader.
2. Core passes the uploader's bytes through a small buffer (a few chunks,
   shared by core's instances). It answers each ask with the bytes from
   `next` the buffer has, as many as the reply has room for (512 KiB at
   most, as any chunk), and drops what is before `next`. With
   nothing to send yet (no uploader, or the uploader behind), it answers
   `ack {xfer, next, hold: true}`, and the minion asks no more until an ack
   without `hold`. An ask from before what core still has (a minion that
   lost what it wrote, or bytes that waited in the buffer past 15 minutes)
   is answered `err bad_message` ("core no longer has the bytes from N"),
   and the minion ends the task failed: core keeps none of the file to send
   again. How far the minion has the file never goes back. Every reply carries the stream's ack, so the minion hears
   when bytes are there; as soon as the uploader's bytes reach a minion that
   holds, core pushes it over a persistent connection, calls a `bind-call`
   page with it, and asks a minion that polls to come back within a second
   while the uploader is there.
3. The last chunk says `sha256` of the bytes core passed on, hashed in order
   as they went. The minion checks it, as it checks a file core sends, and
   ends the task with the
   [`file_upload`](../../task-results-and-actions/#file_upload) data.

A stream ends when its task does: stopped by an operator, or after **an hour
with no uploader**, when core cancels the task. Its uploader then gets an
error, and the minion removes its temporary file.

## A capped transfer

:::note[Status]
Built in the protocol, core, and BOB, SSH, and Dumbo for `download_file` and
`upload_file`. `max_rate` on `stream_file` and `upload_stream` is a **draft**
(not yet built in the protocol, core, or factories).
:::

A `download_file`, `upload_file`, `stream_file`, or `upload_stream` task may
carry `max_rate`
([Max speed](../../task-results-and-actions/#max-speed)): the most the file
moves, bytes a second; `0`, or none, for no cap. Where the flows above say a
file goes **at once**, a capped one goes as the cap allows:

- **A bucket.** The transfer's bytes come from a bucket that fills at the
  cap and holds one chunk, a second's worth of it (4 KiB at least), as a
  tunnel's ([Bandwidth cap](../tunnels/#bandwidth-cap)). A chunk goes when
  the bucket holds one, and takes its bytes from it. One bigger than the
  bucket (a page sizes its own) goes once the bucket is full.
- **Small pieces.** A chunk of a capped transfer is a second's worth of the
  cap, 4 KiB at least and 512 KiB at most. The minion sizes those it sends;
  core sizes those it sends a capped upload. A cap of 64 KiB a second goes
  in 64 KiB pieces a second apart, not in a 512 KiB chunk every 8 seconds.
- **A minion sending a file** sends its next chunk when the bucket holds
  one: as soon as then over a connection it holds, and by checking in then
  over a call, on its own clock.
- **Core sending a file** goes as the minion asks: the minion asks for its
  next chunk when the bucket holds one. Core's chunk of a capped upload is
  a second's worth of the cap.
- **No catching up.** The bucket holds a second, so after a pause (no
  connection, a restart of either side) at most a second of the cap goes at
  once, then the cap again. A transfer resumed keeps its task's cap.
- **A `bind-call` page** can wait in no call, so there core keeps the cap,
  in the calls it makes, and not at once:
  - A download: the page's chunk is kept, and its ack waits until the
    bucket holds one again. Core calls the page with the ack then; it
    carries the chunk's `ctx` back, and the page answers with its next
    chunk.
  - An upload: a pull that comes before the bucket holds a chunk is
    answered with `ack {xfer, next, hold}`, as a stream's is. Once it holds
    one, core calls the page with an ack without `hold`; the page asks
    again, and the chunk follows.
- **Streams with a cap.**
  - A `stream_file` sends its empty announcement (`off` 0, no data) at once;
    once un-held by a downloader, its data chunks follow the bucket (and
    pause on `hold` when the downloader's buffer is full).
  - An `upload_stream` pulls from core's buffer only when both the bucket
    holds a chunk and core is not holding (`hold`). Core sizes the chunks it
    sends by the cap, and for a `bind-call` page holds pulls until both the
    bucket and the buffer have bytes.
- **Nothing else changes.** A capped transfer resumes, ends with its task
  and is refused as any other. A slow one is no stalled one: the day
  without a chunk stands.

## What core keeps

- **Kept files** (a minion's downloads and screenshots, and task files for
  uploads) live in
  core's **minion files bucket** (`MINION_FILE_BUCKET`, `minion-files`),
  apart from the wiki's and the builds'. While a minion's file comes, core
  keeps each chunk as an object of its own, so any core instance takes the
  next one, and joins them at the end, a few files at a time. Files stay
  until their operation is deleted.
- Core reads a file's **type** from its first chunk, and again from the
  whole once it is joined. Any member of the operation can download it from
  `GET /api/v1/minion-files/{id}`, which answers byte ranges and names it as
  the host did. It comes as an attachment; with `?preview=1` it comes inline,
  but only for the types the wiki shows inline (PDF, plain text, pictures,
  audio and video), with a sandbox CSP and `nosniff`, so nothing in it runs.
  The `minionFileStrings` query reads its printable strings (ASCII and
  UTF-16LE), a page at a time.
- **A file still coming** reads too, nothing in it checked before its end:
  - the same URL answers a range of the bytes that have come at once, and
    `409` for one past them;
  - with `?follow=1`, the bytes from where the range starts to the file's
    end as they come: one response of the length the minion announced, cut
    short if the transfer fails, unbuffered, never cached (no `ETag`),
    inline with `?preview=1` as a kept file of its first chunk's type would
    be;
  - `minionFileStrings` reads what has come: a page that read all of it
    says how far (`readTo`), and the next is asked for once the file's
    `received` is past it.
- **A screenshot's thumbnail**, a JPEG fitted into 400 pixels a side, is
  kept beside its picture once the picture is, and goes with it:
  `GET /api/v1/minion-files/{id}?thumb=1` ([`screenshot`](../../task-results-and-actions/#screenshot)).
- **Streams** pass through a few chunks at a time, buffered where every core
  instance sees them, and nothing stays when they end. Their links are
  signed and last a day at most.

| | |
|---|---|
| A chunk's data | 512 KiB |
| A download's or an upload's speed | `max_rate` of its task, bytes a second; none by default ([a capped transfer](#a-capped-transfer)) |
| A kept file | 2 GiB by default (`MINION_FILE_MAX_SIZE`, at most 64 GiB) |
| A screenshot's thumbnail | 400 pixels a side; none for a picture of over 40 million pixels or 64 MiB |
| A streamed file | no limit |
| A minion's file with no chunk | given up after a day |
| A stream with no downloader or uploader | cancelled after an hour |
