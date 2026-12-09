---
title: "Media"
---

Live audio and video from the minion's host: a screen, a webcam, a
microphone, the system's sound, whatever a factory's command captures. The
command's result is [`media_stream`](../../task-results-and-actions/#media_stream):
its data names the tracks, and their frames travel as `media` items (`t`
32), apart from the task's result parts. Core passes them to whoever watches
in the web app and records them.

```mermaid
sequenceDiagram
    participant M as Minion
    participant C as Core
    participant V as Viewers
    M->>C: result part 0, the tracks (media_stream)
    M->>C: media items, each a frame of a track
    C->>V: frames as they come (WebSocket)
    C->>C: frames into the recording
    M->>C: done part (stopped, or its own end)
    C->>C: the recording converted to MP4
```

## The item

```cddl
media = {
  0: 32,                ; t: media
  1: task-id,           ; task
  2: uint,              ; track: its id in the task's tracks
  3: uint,              ; ts: milliseconds from the stream's start
  ? 4: bool,            ; key: a frame that decodes alone
  5: bstr,              ; payload: the frame, or a part of it, in its track's codec
  ? 6: uint,            ; dropped: frames of the track dropped before it
  ? 7: uint,            ; offset: where a part's bytes go in its frame
  ? 8: uint,            ; size: a frame in parts: its whole size, on each part
  ? 9: [+ media-frame], ; more: the track's next frames, each whole
}

media-frame = {
  ? 1: uint,            ; delta: milliseconds after the frame before it
  ? 2: bool,            ; key
  3: bstr,              ; payload: the frame, whole
}
```

- **A frame** (1 byte to 4 MiB), in its track's codec: a JPEG picture
  (`mjpeg`), an H.264 access unit in Annex B form (`h264`), a VP8 frame
  (`vp8`), an Opus packet (`opus`), or a run of interleaved 16-bit
  little-endian samples (`pcm_s16le`, 20 to 100 ms of them). A frame that
  fits the message goes whole, in one item, with no `offset` or `size`.
- **A frame in parts.** One that does not fit the message's room goes in
  parts, each an item: its payload a run of the frame's bytes (1 byte at
  least), `offset` where the run starts, `size` the whole frame's on every
  part, and the frame's `track`, `ts` and `key` on each. Parts may go in
  different messages and come in any order, each once, none overlapping
  another; core puts the frame together and passes on only a whole one,
  every byte of it from a part. A part that overlaps one core has (sent
  again, or cut otherwise) adds nothing, and a frame comes in 8192 parts
  at most. A frame over 4 MiB goes in no item: the minion drops it.
- **Several frames in one item.** An item of a frame whole may carry its
  track's next frames in `more`, each whole (1 byte to 4 MiB), at its time:
  the one before's plus its `delta`. Core takes them as items of their own,
  in order, the item's `dropped` with its first frame. A further frame costs
  a few bytes besides its payload rather than an item's 30 or more, which
  counts for an audio track's small frames, 50 a second. An item carries
  256 frames at most, its own with them; a part or a count alone carries
  none.
- **A count alone.** An item with no payload carries `dropped` alone (1 at
  least; no `offset`, `size` or `key`): the frames of the track the minion
  dropped while none went to carry the count.
- **Time** is the stream's own: `ts` counts from the minion's first frame
  of the task, every track on one clock, so core plays them together.
- **`key`**: a frame that decodes without those before it (every `mjpeg`
  and audio frame, by nature; an H.264 IDR or a VP8 key frame). A viewer
  who joins, or falls behind, starts at the next one.
- **No acks, no resends.** A `media` item is sent once: a message lost on the
  way loses its frames. Core never asks for one again.

## Sending

- **The tracks first.** The minion sends the task's first result part,
  with the tracks, before any `media` item of the task, in the same message
  or an earlier one; core drops a frame of a stream it has not opened, or
  of a track it does not have. A `media` item that does not read is
  answered `bad_message`; any other is never answered.
- **Within the message.** Frames share a message with everything else: a
  task's frames after its first part (in that message or an earlier one),
  and before its done part, which ends the stream (core drops a frame
  after it); `media` items may be [packed](../wire-format/#compression),
  though compressed codecs gain nothing.
- **Dropping, not stalling.** A minion with more frames waiting than its
  connection carries drops the oldest of a track, back to its next `key`
  frame (audio, any), and counts them in the next item's `dropped`. Live
  media goes on at the pace of the host, never of the link: over a
  connection that polls, it comes in bursts, a check-in each. A frame
  already part sent is not dropped by the minion.
- **Every drop counted.** While a track's frames are dropped and none goes,
  the minion sends its count alone, an item with no payload, at most once a
  second a track: core shows a stream that drops all it captures as
  dropping, not as silent.
- **Parts that do not all come.** A message lost on the way loses its parts
  too. Core drops a frame it has only some parts of once a later frame of
  its track is whole, or once 10 seconds passed since its first part, and
  counts it as dropped by core. It keeps 64 of a stream's unfinished
  frames at most, and 16 MiB of what came of them (their parts' bytes,
  with a little for each frame and part), the oldest dropped past either.
- **Ending.** A `cancel` ends the stream: the minion stops capturing, sends
  what waits if it fits, and the task's done part, `ok` (a stream runs
  until stopped, as a tunnel does, so Stop, or core's own after
  `stop_idle`, is how it ends, not a failure). A source that goes away (a
  webcam unplugged) ends the task the same way but failed, its `err`
  saying so.
- **Pace.** A connection's limits are the command's: its params (a frame
  rate, a size, a JPEG quality, a bit rate) say how much a stream sends.
  Core caps a stream at `cap` bytes a second, as a tunnel's: past it, core
  drops frames as the minion would.

## Design notes

- **Why an item of its own, not a file stream.** A file stream is paced by
  its downloader and loses nothing: a viewer who falls behind would hold
  the minion back, and a slow link would stall the picture for minutes.
  Live media wants the newest frame; a lost one is skipped, not sent
  again. Neither chunks nor tunnel data (offsets, windows, every byte)
  drop.
- **Why parts, not a bigger message.** A message's size bounds what every
  hop carries at once: a channel's request bodies, a proxy in front of it,
  a minion's buffers. A frame's size has no such bound (a screen of several
  monitors at full scale), so a frame is cut to the message rather than the
  message raised to the frame. Parts are not sent again, as frames are not:
  a lost part loses its frame.
- **Why frames, not a container.** Core relays, records and converts by
  track and time; a frame each item lets it drop, join late and mix
  tracks without parsing a container, and lets a minion send the simplest
  thing it has (a JPEG it encoded with Go's own library).
- **Why one clock for the stream.** A host's clock jumps; the tracks' frames
  must line up with each other, not with the wall. Core keeps when each
  frame came besides.
