---
title: "Task Results and Actions"
---

A build command can say two things about itself, each by naming one of
core's own:

- its **result**: what its task's [`data`](../minion-messages/#items) is
  (`dir_listing`). Core checks the data against the result's shape, joins
  its parts by the result's rule, and the web app shows it with the
  result's view;
- its **action**: what core can ask it to do itself (`list_dir`). Core
  runs it from a view's menu, a button, or a crumb, with the action's params
  alone.

```mermaid
flowchart LR
    F[Factory] -- "build schema: ls, result dir_listing, action list_dir" --> CORE[Core]
    M[Minion] -- "result parts: data in the dir_listing shape" --> CORE
    CORE -- "checked, joined" --> UI[Web app: a file browser]
    UI -- "List directory: a list_dir command, path" --> CORE
```

They are apart because they part ways: a `find` returns a listing (result
`dir_listing`) but is no way to list a folder (no action); a `download`
belongs in a file's menu (action `download_file`) but gives no listing. Both
say nothing about how the minion does it: one lists a directory with
`readdir`, another with `FindFirstFile`, a third through a shell.

Results and actions are **core's vocabulary**, the same for every factory,
each with a contract on this page. A factory picks from them only. One
result, [`table`](#table), is generic: its columns are the data's own, for
data core only shows and no other result fits; and so is
[`event_sequence`](#event_sequence), for what happened over time:
its event types are the data's own.

## Naming them

A command names them in the [build schema](../minion-build/#commands):

```json
{
  "id": "ls",
  "label": "List a directory",
  "result": "dir_listing",
  "action": "list_dir",
  "params": [
    { "key": "path", "type": "string", "label": "Path", "default": "." }
  ]
}
```

- Both are optional. A command with no result shows its output, and its
  `data` only as raw JSON; one with no action is never run by core on its
  own.
- Only names core knows: one it does not (`dir_listng`, or one from a
  newer protocol than core's) **refuses the schema** at registration
  (`validation_failed`), naming the command and the names core knows.
  factory-core runs the same check before it starts, so the factory's
  developer sees it at once.
- An **action's params**: the action names its own (`list_dir`: `path`),
  each of a type, and the command must take them. **Every other param the
  command takes must have a default** (required or not): core runs it with
  the action's params alone, and the rest take their defaults. A param that
  is optional without a default is refused too: the default says what the
  minion does without it.
- An **action's result**: the action names the result its commands must
  have, so what core does with the task next works (`list_dir` needs
  `dir_listing`: the folder listed opens in the file browser). An action
  may name none (`delete_path`): its commands then name none either.
- Any number of a schema's commands may name the same result, or the same
  action (an `ls` by system call and an `ls_sh` through a shell).

## The vocabulary

| Result | What `data` is | View |
|---|---|---|
| [`dir_listing`](#dir_listing) | One directory's entries | A file browser |
| [`file_download`](#file_download) | A file the minion sent core: which one | A file card: progress, check, Download |
| [`file_upload`](#file_upload) | A file core sent the minion: where it went | The upload's progress, then where and whether it checked out |
| [`file_stream`](#file_stream) | A file the minion streamed: which one, how big | Download and a curl line, the stream's progress |
| [`dir_walk`](#dir_walk) | Where a walk through a directory stands (its listings go to the file browser) | Its progress, Open in File Browser |
| [`volumes`](#volumes) | The host's volumes: its drives, its mounts (each a folder of the file browser) | A table of them: kind, file system, space |
| [`reg_key`](#reg_key) *(draft)* | One Windows registry key's subkeys and values | Key crumbs, subkeys and values table, actions, Open in Registry Browser |
| [`reg_walk`](#reg_walk) *(draft)* | Where a walk or search through the Windows registry stands (its listings go to the registry browser) | Its progress, Open in Registry Browser |
| [`reg_users`](#reg_users) *(draft)* | The Windows host's user profiles and their `HKCU` hives (loaded or offline) | A table of them: user, SID, state, profile path, Open in Registry Browser |
| [`screenshot`](#screenshot) | A picture of the host's screen the minion sent core: which one | The picture, in its file's Preview |
| [`process_list`](#process_list) | The host's processes | A table of them, a tree at first: Kill, List its folder, Download |
| [`table`](#table) | Rows under columns the data names, each column of a field type | A table of them: sort, search, Download CSV, and any declared `row_actions` |
| [`media_stream`](#media_stream) | Live audio and video: the tracks, their frames as [`media`](../minion-messages/media/) items apart from the data | A player, live, then the recording; no actions |
| [`event_sequence`](#event_sequence) | Events at their times, of types the data names, each type's fields of a field type (kept apart from the task's data) | A timeline: filtered by time and a search; updated as they come; no actions |

| Action | Core gives | Needs result | Run from |
|---|---|---|---|
| [`list_dir`](#list_dir) | `path` (string) | `dir_listing` | a listing's Up, crumbs and List directory; Browse files |
| [`download_file`](#download_file) | `path` (string), `max_rate` (bytes; [Max speed](#max-speed)) | `file_download` | a listing's file: Download |
| [`upload_file`](#upload_file) | `path` (string), `file` (file), `overwrite` (bool), `max_rate` (bytes; [Max speed](#max-speed)) | `file_upload` | a listing's folder: Upload here |
| [`upload_stream`](#upload_stream) | `path` (string), `stream` (stream), `overwrite` (bool), `max_rate` (bytes; [Max speed](#max-speed)) | `file_upload` | a listing's folder: Upload here |
| [`delete_path`](#delete_path) | `path` (string), `recursive` (bool) | none | a listing's entry: Delete |
| [`stream_file`](#stream_file) | `path` (string), `max_rate` (bytes; [Max speed](#max-speed)) | `file_stream` | a listing's file: Stream |
| [`walk_dir`](#walk_dir) | `path` (string) | `dir_walk` | a listing's or the file browser's folder: Walk from here |
| [`list_volumes`](#list_volumes) | nothing | `volumes` | the file browser's roots: Refresh, and once by itself |
| [`list_reg_users`](#list_reg_users) *(draft)* | nothing | `reg_users` | the registry browser's roots: Refresh, and once with Auto-list |
| [`list_reg_key`](#list_reg_key) *(draft)* | `path` (string), `user` (string) | `reg_key` | a registry key's Up, crumbs and Refresh; Registry Browser |
| [`walk_reg`](#walk_reg) *(draft)* | `path` (string), `user` (string) | `reg_walk` | a `reg_key`'s or the registry browser's key: Walk from here |
| [`search_reg`](#search_reg) *(draft)* | `path` (string), `query` (string), `user` (string) | `reg_walk` | a `reg_key`'s Search from here; the registry browser's Search on host |
| [`create_reg_key`](#create_reg_key) *(draft)* | `path` (string), `user` (string) | none | a `reg_key`'s or the registry browser's key: New key |
| [`delete_reg_key`](#delete_reg_key) *(draft)* | `path` (string), `recursive` (bool), `user` (string) | none | a `reg_key`'s or the registry browser's subkey: Delete |
| [`set_reg_value`](#set_reg_value) *(draft)* | `path` (string), `name` (string), `value` (structured `reg_value`), `user` (string) | none | a `reg_key`'s or the registry browser's New value and Edit value |
| [`delete_reg_value`](#delete_reg_value) *(draft)* | `path` (string), `name` (string), `user` (string) | none | a `reg_key`'s or the registry browser's value: Delete |
| [`list_processes`](#list_processes) | nothing | `process_list` | a process list's Refresh |
| [`kill_process`](#kill_process) | `pid` (int), `started` (int), `force` (bool) | none | a process list's process: Kill |
| [`switch_connection`](#switch_connection) | `conn` (int) | none | a session's connection: Switch to |
| [`edit_connection`](#edit_connection) | `conn` (int), `connection` (structured) | none | a session's connection: Edit |
| [`add_connection`](#add_connection) | `connection` (structured) | none | a session's connections: Add connection |
| [`remove_connection`](#remove_connection) | `conn` (int) | none | a session's connection: Remove |
| [`tunnel`](#tunnel) | nothing of the command's; core adds `front`, `port`, `routes`, `host`, `to`, `credential`, `stop_idle`, `cap`, and where the command opens them `path`, `source`, `tls`, `program`, `args`, `rows`, `cols` | none | the session's commands: core puts a SOCKS proxy, an HTTP proxy, a forward, a terminal, a VPN or a desktop in front |
| [`reverse_tunnel`](#reverse_tunnel) | `bind` (string), `listen` (int); `udp` (bool) in a command that opens `udp`; core adds `host`, `to`, `stop_idle`, `cap` | none | the session's commands: the minion listens at `bind:listen`, core connects each connection there to `host:to` (with `udp`, sends each source's datagrams on) |
| [`delegate`](#delegate) | nothing of the command's (each of its params has a default); core adds `stop_idle` | none | core, when a target that names the session as its delegate needs one; the session's commands |
| [`reverse_delegate`](#reverse_delegate) | nothing (its params are the factory's: where it listens); core adds `stop_idle` | none | the session's commands |

More come as commands need them: each gets a section here first, then a
release of the protocol and core.

## Running an action

A factory may give several commands one action, and a build carries the ones
its operator picked. A [legacy](../minion-build/#legacy-commands) command
is never one of them. Which one core runs:

- **From a view's item** (List directory on a folder): the session's
  commands with the action, the view's own command first when it has the
  action, in a submenu when there are more than one. The view's own command
  keeps its other args; another runs with the action's params alone.
- **From a view's own navigation** (Up, a crumb): the view's own command
  when it has the action, else the session's first with it.
- **Afresh** (Browse files): the one the operator picked for the session,
  while the session has it; otherwise the first in the factory's order: a
  factory lists the command it prefers for an action first. With more than
  one, the web app says which will run and lets the operator pick another,
  remembered for the session in their browser.

## How core keeps data

A result part's `data` is CBOR, as everything in a
[message](../minion-messages/wire-format/#message) is. Core preserves the CBOR
values faithfully — byte strings stay bytes and integers stay exact.

The results on this page travel **numbered**, as every protocol map does:
each one's keys have numbers (given under its shape below), and core turns
them into the names as it takes the part, so what it keeps, shows and serves
has the names on this page. Data of a command without a result, the
factory's own shape, comes and stays as the minion sent it.

Core decodes the CBOR when it needs it:

- once as the part comes, to [check it](#what-core-does-with-a-result)
  against the command's result;
- when the task's data is read: to join the parts and give the result to the
  web app (only the task an operator looks at; the browser keeps it a while).

A **download** gives the parts' `data` as core keeps them (named):
`GET /api/v1/minion-tasks/{id}/data`, a CBOR sequence
([RFC 8742](https://www.rfc-editor.org/rfc/rfc8742),
`application/cbor-seq`), one item per part in `seq` order. Like the
[output download](../minion-messages/tasks-and-results/#results), it takes a member of the
operation.

### As JSON, for the web app

The web app reads JSON (GraphQL), so the data it shows is converted on the
way out, by one mapping:

| CBOR | JSON |
|---|---|
| map (text keys only: data keeps text keys, though the protocol's own maps number theirs) | object |
| array | array |
| text | string |
| integer within ±2^53 | number |
| integer beyond ±2^53 | string of its decimal digits |
| float | number; `NaN` and the infinities as the strings `"NaN"`, `"Infinity"`, `"-Infinity"` |
| `true`, `false`, `null`; `undefined` | `true`, `false`, `null`; `null` |
| byte string | `{"$bytes": "<base64>"}` |

Tags never come: the protocol's [CBOR rules](../minion-messages/wire-format/#cbor-rules)
refuse them.

A result's view does not go through this mapping for the fields it knows:
it decodes them into their types (a `dir_listing`'s `modified` is seconds,
shown as a date). The mapping is what the raw JSON toggle, the task's JSON,
and the data of commands without a result show.

## What core does with a result

For a command with a result, core:

1. **Checks each result part's `data`** against the result's shape as it
   comes, by decoding it into the result's types. A part that does not fit
   is still kept, so nothing is lost, but the task is flagged with the first
   problem found, and the web app shows that task's `data` as raw JSON with
   the problem above it. The minion gets no error: it delivered the part,
   and only its factory can fix the shape.
2. **Joins the parts by the result's rule** ([dir_listing's](#parts): its
   entries appended; [dir_walk's](#dir_walk): the latest part;
   [volumes'](#volumes): the generic one, their volumes appended; a
   [table's](#table): its rows appended to the first part's columns; an
   [event sequence's](#event_sequence): its events kept as records of their
   own, apart from the data; a [media stream's](#media_stream): its first
   part's tracks, its frames never data), in `seq` order.
3. **Shows it with the result's view**, with the raw JSON a toggle away.

A task keeps the result its command had when it was queued.

Some rules hold for every task, with a result or without:

- **The done part is the last.** A part that comes after the task ended
  (done, failed, or cancelled) is ignored and logged: it changes neither the
  task's state nor its output. The one exception is a part the task lacks
  before its done part, resent late: it is kept, and fills the gap. A task
  core ended on its own word (its minion said it does not have it, or it
  never acknowledged its cancels) still takes the minion's done part, which
  says how it ended.
- **Output and data share one budget**, 4 MiB per task, and each part kept
  costs 64 bytes of it besides its bytes. Past it, parts are still
  acknowledged but their output and data are dropped (a part that keeps
  nothing is not kept at all), and the task is marked truncated. Listings
  and an event sequence's events do not count: each has its own bound. A
  result that says itself whole in every part keeps the newest whole one:
  a part whose data the budget cuts leaves it as it was.
- **Missing parts are flagged.** When the done part is `seq` *n* but fewer
  than *n* + 1 parts are kept, the task is marked incomplete. A minion resends
  a part until it is acknowledged, so this means parts lost for good.

## dir_listing

One directory's entries: the result of a command that lists a directory on
the host (`ls`, `dir`, `list`, whatever the factory calls it), or of one that
finds files and gives them the same way.

The minion does not send it as `data`: it sends what it read as a
[listing](../minion-messages/tasks-and-results/#listings) (`ls` on its result parts), which
core also keeps in the machine's [file browser](../file-browser/), and core
makes the task's `data` from the task's first listing (`id` 0). For the
task's view, its actions and every reader of its data, nothing else
changes.

### Data

The data core makes, in CBOR, described in CDDL as in [Minion
Messages](../minion-messages/#items). The protocol package has it as Go
types (`protocol.DirListing`, `protocol.DirEntry`); a listing's pieces carry
the same entries:

```cddl
dir-listing = {
  path: tstr,           ; the directory listed, absolute, as the host writes
                        ;   it: "/usr/bin", "C:\\Users\\ann"
  sep: "/" / "\\",      ; the host's path separator
  ? parent: tstr,       ; the parent directory; left out at a root
  entries: [* entry],   ; may be empty
}

entry = {
  name: tstr,           ; the entry's name in the directory, never empty,
                        ;   without a separator
  type: "dir" / "file" / "link" / "other",
  ? size: uint,         ; bytes; files (a link: the link's own size)
  ? modified: int,      ; unix seconds, as a task's datetime args; negative
                        ;   before 1970
  ? mode: tstr,         ; as the host shows it: "-rw-r--r--", "drwx------"
                        ;   (ls -l), or on Windows its attributes as
                        ;   PowerShell's Mode does, "-a-h--"
  ? owner: tstr,
  ? group: tstr,
  ? target: tstr,       ; a link's target, as the link holds it
  ? hidden: bool,       ; hidden by the host's own rule (a dot name, the
                        ;   Windows hidden attribute)
}
```

- `.` and `..` are not entries.
- `type` is the entry itself, not what a link points to: a link to a folder
  is a `link` with its `target`. `other` is anything else (a device, a socket,
  a pipe). A later version may add types; a reader shows one it does not
  know as `other`.
- The minion sends entries in any order; the view sorts them.
- A listing carries entries numbered, with `type` as a number, `mode` as the
  host's own bits (`st_mode`, or the Windows file attributes) and `owner` and
  `group` named once a piece ([Listings](../minion-messages/tasks-and-results/#listings));
  core makes the entries above of them, `mode` rendered by the session's OS.
- A key this page does not list is ignored, so a later version can add
  optional keys (see [Changing the vocabulary](#changing-the-vocabulary)). A factory's
  own fields go under `x`, as in a `hello`.
- A directory the minion may not read is a listing with `err` and no
  entries (core marks the folder in the file browser), and the task ends
  `ok: false` with the reason in `err`; core makes no `data` of it. One that
  is not a directory at all is no listing: just the failed task.

For example, the data core makes of an `ls` of `/home/ann/Downloads`, in
CBOR's diagnostic notation:

```cddl
{
  "path": "/home/ann/Downloads",
  "sep": "/",
  "parent": "/home/ann",
  "entries": [
    {"name": "reports", "type": "dir", "modified": 1793347920, "mode": "drwxr-xr-x"},
    {"name": "notes.txt", "type": "file", "size": 1832, "modified": 1793438413, "mode": "-rw-r--r--"},
    {"name": "latest", "type": "link", "target": "reports/2026-10", "mode": "lrwxrwxrwx"}
  ]
}
```

That part is 237 bytes of CBOR; the same values as JSON take 315.

### Parts

A large directory does not fit one message, so its listing comes in pieces
([Listings](../minion-messages/tasks-and-results/#listings)), several to a result part or one
over several. Core makes each result part's `data` from the first listing's
pieces on it:

- The listing's **first piece** (`part` 0), with `path`, `sep`, `parent`
  and the first entries, comes on the task's **first result part** (`seq`
  0): that part's data names the directory.
- **Later pieces**, on later parts, give data of `entries` only.
- The **done part** may carry pieces or none.

Core joins the parts' data into one listing as before: `path`, `sep` and
`parent` from the first part, the entries of every part appended in `seq`
order. The listing's data counts toward the task's 4 MiB; what goes into
the file browser does not.

### View

The web app shows a listing as a file browser:

- The **path** at the top, as breadcrumbs. The root is the path's start up
  to its first separator (`/`, `C:\`, or `\\server\share\` for a Windows
  share).
- **Up**, to `parent`; not there at a root.
- The **entries** as a table, folders first, then by name: an icon by type,
  then name, size, modified (in the app's format), mode, owner. A link shows
  its target next to its name.
- An entry's **actions are in its context menu** (a right click), not on a
  click: a click runs nothing. The menu copies the entry's path or name, and
  on a `file` offers **Download** ([`download_file`](#download_file)): the
  session's commands with it, a submenu when there are several, run with
  the file's path alone.
- On a `file`, **Stream** ([`stream_file`](#stream_file)): as
  Download, the session's commands with it, with the file's path alone.
- On a `dir` entry, and for the listed folder itself (a button by the
  crumbs), **Upload here…** ([`upload_file`](#upload_file)). It opens a
  dialog: the file (a picker: the file goes to core at once, with its
  progress), its destination (the folder + `sep` + the file's name, until
  the operator edits it), **Overwrite** (off; the dialog says so when the
  listing already has an entry of that name) and, where the command
  declares `max_rate`, **Max speed** ([Max speed](#max-speed)). Upload runs
  the command with them; the button by the crumbs uses the session's first
  `upload_file` command. With
  [`upload_stream`](#upload_stream) commands
  too, Upload here is a submenu: the session's `upload_file` and
  `upload_stream` commands, each its own dialog. A stream's file may be
  picked (it goes from the browser), or not: it goes with curl, and the
  path must name the file.
- On any entry, **Delete…** ([`delete_path`](#delete_path)): a
  confirmation first, always, with the entry's full path, and for a
  folder a **Delete everything in it** box (`recursive`). The listing stays
  as it was listed; re-list the folder to see it gone.
- Up, a crumb, and an entry's **List directory** (on a `dir` entry or a
  `link`, which may lead to one) run [`list_dir`](#list_dir) on that
  folder, as [Running an action](#running-an-action) says. Without a
  `list_dir` command in the session, or for a viewer, the listing is read,
  not browsed.

The Data tab's toggle shows the joined listing as raw JSON instead.

Every result's view works this way: an item's actions in its context menu,
each the session's commands with an action, a submenu when there are
several.

## list_dir

Lists a directory: what Up, a crumb, List directory and Browse files run.

- **Core gives** `path`, a `string`: the directory to list, as the host
  writes paths; `path` + `sep` + an entry's name for a folder in a listing,
  `parent` for Up. The command may require it or default it (`.`); Browse
  files gives none, so the command's default (or the minion's working
  directory) is listed.
- **Needs result** `dir_listing`.
- The command may take other params, each with a default (`all`, default
  `false`, to show hidden entries).

## file_download

A file the minion sent core in a [file transfer](../minion-messages/file-transfers/):
the result of a command that downloads a file from the host. Core keeps the
file itself; the task's `data`, in one part at its end, says which one:

```cddl
file-download = {
  xfer: bstr .size 16,  ; the transfer the file came in
  path: tstr,           ; the file's path on the host
  size: uint,
  sha256: bstr .size 32,
}
```

On the wire: `xfer` 1, `path` 2, `size` 3, `sha256` 4, `x` 5. The protocol
package has it as `protocol.FileDownload`, read and checked by
`protocol.ReadFileDownload`. Core checks `xfer`, `size` and `sha256` against
the file it received: data that does not match shows as a problem, as data
that does not fit its result does. A task's file shows from its first chunk,
before the data: GraphQL gives it as the task's `file`.

### View

The task's File tab has four views:

- **Overview**, centred in the pane:
  - the file's kind, name, size and type;
  - while it comes, how much has arrived, with a progress bar;
  - then whether it checked out against its size and SHA-256 (or why not);
  - once kept, **Download** (`GET /api/v1/minion-files/{id}`, the bytes as
    they came);
  - its details: path, exact size, type, SHA-256 (to copy) and state.
- **Preview**, for a kept file of a type the wiki previews: pictures, PDF,
  video and audio, and documents converted into a sandboxed frame (Word,
  Excel, HTML, Markdown, CSV, JSON, YAML, scripts, text). It uses the same
  renderers as wiki attachments.
- **Hex**, read-only. It shows offset, hex and text columns, and reads the
  file in 64 KiB blocks as they come into sight. It handles files of any
  size, and offers:
  - go to offset;
  - select with the mouse or the arrow keys (Shift extends);
  - copy as hex or as text;
  - read the bytes at the caret as integers.
- **Strings**: the printable strings in it, from core
  (`minionFileStrings`), with their offsets. You can search them, set the
  shortest length and pick the encoding. Double-click one to show it in Hex.

While the file comes, its views open on what has come ([a file still
coming](../minion-messages/file-transfers/#what-core-keeps)), the tab
saying none of it is checked yet:

- **Preview** draws a picture row by row as its bytes come (PNG, JPEG, GIF,
  WebP, BMP), and shows text (and JSON) as it grows, its first 1 MiB; a
  PDF, a video or a document previews once the file is kept;
- **Hex** and **Strings** read the part that has come, and more as it does;
- **Download** starts at once and finishes with the transfer.

The same views show a file from the file browser.

The toggle shows the task's data as raw JSON.

## download_file

Sends a file to core: what a listing's file's **Download** runs.

- **Core gives** `path`, a `string`: the file to send, `path` + `sep` + the
  entry's name for a file in a listing.
- `max_rate`, a `bytes` ([Max speed](#max-speed)): the most the file moves,
  bytes a second.
- **Needs result** `file_download`.
- The command's minion sends the file in a
  [transfer](../minion-messages/file-transfers/) for the task, and ends the
  task with the `file_download` data once core has it all.

### Max speed

`max_rate` caps how fast a file moves, so one transfer does not fill a slow
connection's messages or a scarce network. It is a param of all four file
actions: `download_file`, `upload_file`, `stream_file`, and `upload_stream`.
A tunnel's `cap` ([Bandwidth cap](../minion-messages/tunnels/#bandwidth-cap))
is the same kind of param.

- **What it says.** Bytes a second, over the whole transfer. `0` (the
  default), or no value, for none: as fast as the connection carries (or as
  fast as a stream's far end). Each task is capped on its own, so two
  downloads at 512 KiB a second take 1 MiB a second together. A cap past what
  the connection carries changes nothing.
- **Every command of the four actions declares it**, a `bytes`, as it
  declares `path`, with a default: `0`, unless a factory caps its own
  instead. A task may leave it out and runs at the default.
- **The minion keeps it**, both ways
  ([a capped transfer](../minion-messages/file-transfers/#a-capped-transfer)).
  Core puts it in the task's args as any param, and for an upload (including
  `upload_stream`) sizes the chunks it sends by it. A `bind-call` page can
  wait in no call, so there core keeps the cap, both ways
  ([A capped transfer](../minion-messages/file-transfers/#a-capped-transfer)).
- **Where it is set.** In the command form and on the command line, as any
  param, with its default shown. **Upload here…** has **Max speed** beside
  Overwrite: the command's default, to change for that one upload (for both
  `upload_file` and `upload_stream`). **Download** and **Stream** from a menu
  (a listing's file, the file browser, a process list) give the path alone
  and run at the default; a capped download or stream is run from the
  console.
- **On streams.** A `stream_file` also honours its downloader's pace and an
  `upload_stream` its uploader's: when the far end is slower than `max_rate`,
  the far end sets the pace; when the far end is faster, `max_rate` caps how
  fast the minion sends or pulls.

## file_upload

A file core sent the minion in a [transfer](../minion-messages/file-transfers/#core-sending-a-file):
the result of a command that puts a file on the host. The task's `data`, in
one part at its end, says where the file went and what the minion wrote:

```cddl
file-upload = {
  xfer: bstr .size 16,  ; the transfer it came in
  path: tstr,           ; where it is on the host, as the host writes it
  size: uint,
  sha256: bstr .size 32,
}
```

On the wire: `xfer` 1, `path` 2, `size` 3, `sha256` 4, `x` 5. The protocol
package has it as `protocol.FileUpload`, read and checked by
`protocol.ReadFileUpload`. It is the data of a [stream](#upload_stream)
too. Core checks `xfer`, `size` and `sha256` against the file it sent (a
stream's: the bytes it passed on, hashed as they went): data that does not match shows as a problem, as data that does not
fit its result does. The upload's progress shows from the task's start,
before the data: GraphQL gives it as the task's `upload`. That holds the
file (name, size, SHA-256), how far the minion has acked, and the
transfer's state: waiting for the minion's first ack, sending, done, failed
or cancelled.

### View

The task's Upload tab, laid out like a downloaded file's Overview (two
columns, centred):

- the file's kind, name and size, and where it goes: the data's `path` once
  it came, the `path` arg until then;
- while it goes, a progress bar of what the minion has acked, the rate and
  the time left; before the minion's first ack, "Waiting for the minion";
- at its end, whether it checked out (the minion's size and SHA-256 against
  core's), or why it failed;
- its details: source name, size, SHA-256 (to copy), destination, state,
  when it started and ended.

A stream's shows its uploader too: "Waiting for an uploader" (with
a file picker and the curl command), how far the uploader is and the
minion is, and, after the uploader went away, "Paused", with a **Resume**:
pick the file again, or the curl command from where core is.

The toggle shows the task's data as raw JSON.

## upload_file

Puts a file on the host: what a listing's **Upload here…** runs.

- **Core gives**:
  - `path`, a `string`: where the file goes, the folder + `sep` + the
    file's name for one uploaded from a listing;
  - `file`, a `file`: the [task file](#task-files) to send;
  - `overwrite`, a `bool`: whether a file already at `path` is replaced.
    When it is `false`, such a file fails the task with "exists", and
    nothing is sent.
  - `max_rate`, a `bytes` ([Max speed](#max-speed)): as a download's.
- **Needs result** `file_upload`.
- A `path` that is a folder that exists puts the file in it under its own
  name (the arg's `name`), so a path typed in the console may name the
  folder alone.
- The command's minion gets the file in a
  [transfer from core](../minion-messages/file-transfers/#core-sending-a-file). It writes
  it to a temporary file next to `path`, moves that into place once its
  size and SHA-256 check out, and ends the task with the `file_upload` data.

### Task files

The operator uploads the file to core before the task is queued, with
`POST /api/v1/minion-files`: a multipart body with `operationId` first,
then `file`, at most `MINION_FILE_MAX_SIZE` (2 GiB by default). Core reads
it as it streams (an operator of the operation; the role is checked before
the file is taken) straight into the minion files bucket, never holding it
whole, and answers with its id, name, size, SHA-256 and content type.
nginx passes this one path through unbuffered, with a body limit of its
own above the 2 GiB.

- A `file` arg names one of the operation's task files, checked against the
  param's `accept` and `max_size` when the task is queued.
- One upload can serve several tasks (one command fired at several
  sessions).
- A task file is kept **while a task that names it has not ended**. When
  the last one ends (done, failed or stopped), the file is dropped. One that
  no task names is dropped a day after its upload.
- So **Run again** on an upload that ended asks for the file again.

## upload_stream

Puts a file of any size on the host, streamed from its uploader through
core, with nothing kept.

- **Core gives** `path` (a `string`, as for
  [`upload_file`](#upload_file)), `stream` (a `stream`: the file's name;
  without one, the path's last part names it), `overwrite` (a `bool`), and
  `max_rate` (a `bytes`, [Max speed](#max-speed)).
- **Needs result** `file_upload`.
- The command's minion gets the file [streamed from
  core](../minion-messages/file-transfers/#streaming-a-file-to-a-minion), writes it to a
  temporary file next to `path`, and moves it into place once its size and
  SHA-256 check out.

### Uploading a stream

`PUT /api/v1/minion-streams/{task}`: the body is the file, or a part of it.

- A part says where it is: `Content-Range: bytes N-M/total`. A body without
  one is the whole file, from 0. Core takes a part only from where it is:
  any other gets `409`, with `Upload-Offset` saying where. `HEAD` says it
  too (`Upload-Offset`, `Upload-Length` once known). The first part, or the
  whole, says the size (`total`, or `Content-Length`).
- Core reads the body as the minion takes it: while its buffer is full, the
  uploader waits.
- One uploader at a time: **the newest wins**, as for a download.
- Auth: the session cookie, or a **signed link** for that one stream (as
  for [downloading a stream](#downloading-a-stream)).

From the console the browser sends the picked file in parts of 8 MiB, one
after the other, and after a failure goes on from core's offset by itself.
With none picked, the view gives `curl -T <file> '<link>'`; after a drop,
**Resume** gives `curl -C <offset> -T <file> '<link>'` with core's offset
filled in. (curl's `-C -` finds the offset for downloads only.)

## delete_path

Removes a file, a link or a folder on the host: what a listing's
**Delete…** runs.

- **Core gives** `path`, a `string`: the entry to remove, `path` + `sep` +
  the entry's name for one in a listing; and `recursive`, a `bool`: a
  folder that is not empty goes with everything in it. Without it, such a
  folder stays and the task fails, saying so.
- **No result.** An action needs no result when nothing comes back for core
  to show: the task's output says what went (`removed /tmp/x (file)`), and
  its commands name no result either.
- A link goes itself, never what it points to. A command should refuse a
  filesystem's root (`/`, `C:\`), whatever `recursive` says.

## dir_walk

A walk through a directory and the folders under it: the result of a command
that lists many folders in one task (a `walk`, say). What it read goes to
core as [listings](../minion-messages/tasks-and-results/#listings), one a folder, into the
machine's [file browser](../file-browser/) as they come; its `data` only says
where the walk stands:

```cddl
dir-walk = {
  root: tstr,           ; the directory walked, absolute, as the host writes it
  folders: uint,        ; folders listed so far
  entries: uint,        ; their entries
  ? unread: uint,       ; folders it could not read (each a listing with err)
  ? skipped: uint,      ; folders it did not enter: deeper than it goes, past
                        ;   its limit, on another file system, hidden
  ? current: tstr,      ; the folder it is reading; left out once it ended
  ? x: { * tstr => any },
}
```

On the wire: `root` 1, `folders` 2, `entries` 3, `unread` 4, `skipped` 5,
`current` 6, `x` 7.

- **Every part says it whole**, `root` included, and core shows the latest
  (`DirWalk`, `ReadDirWalk` in the protocol package). A minion sends one as
  the walk goes (every few seconds, say) and one at its end.
- **Core keeps only the newest**, by `seq`: it counts against the task's
  4 MiB budget once (its current size), so a long walk's progress is never cut
  off. A part resent late does not take an older progress back.
- **How it walks is the command's**: a minion that answers calls may go
  depth first, folders in name order, so where it stands fits a `resume`'s
  ctx (the last folder it listed), across as many calls as it takes; one on
  a persistent connection may go breadth first (the top levels first).
  Whether it follows links, leaves its file system or enters hidden
  folders, and how deep and how far it goes, are the command's to say. One
  that reads on only while few of its pieces wait to be sent goes as fast
  as the channel takes it, and does not crowd out other tasks.
- **Its view** shows the folder walked, the folders and entries so far, how
  many it could not read or did not enter, and the folder it is reading,
  with **Open in File Browser** at the folder walked.

## walk_dir

Walks a folder and those under it: what **Walk from here** runs, on a
listing's folder, and in the file browser on a folder or the folder shown.

- **Core gives** `path`, a `string`: the folder to walk. How deep and how
  far are the command's own params, with defaults of its own (a `depth` and
  a `max_folders`, say, 0 for no limit).
- **The result is a `dir_walk`.** The file browser shows the walk's folders
  as their listings come, the folder walked marked "walking…".

## volumes

The host's volumes: the result of a command that says what file systems
the host has (a `volumes`, say). On Windows, its drives, `A:` to `Z:`, its
mapped network drives with them; on Linux, the file systems mounted where
the minion sees them (a container's own), less the kernel's own (`/proc`,
`/sys`, cgroups) and the like:

```cddl
volumes = {
  sep: "/" / "\\",       ; the host's path separator, on every part
  ? volumes: [* volume], ; some of them, in the host's order
  ? x: { * tstr => any },
}

volume = {
  path: tstr,            ; where its files are, absolute, as the host writes
                         ;   it: a drive's root "C:\\", a mount point "/boot"
  kind: tstr,            ; fixed, removable, optical, network, ram or other
  ? device: tstr,        ; what it is mounted from: "/dev/sda1",
                         ;   "\\\\server\\share"
  ? label: tstr,         ; its name, where it has one
  ? fs: tstr,            ; its file system, as the host names it: NTFS, ext4
  ? size: uint,          ; bytes; left out where the host does not say
  ? free: uint,          ; bytes the minion's user may still write
  ? read_only: bool,     ; mounted, or made, read only
  ? no_media: bool,      ; a drive with nothing in it (an empty DVD drive or
                         ;   card reader): no fs, size or free
  ? x: { * tstr => any },
}
```

On the wire: `sep` 1, `volumes` 2, `x` 3; a volume's `path` 1, `kind` 2,
`device` 3, `label` 4, `fs` 5, `size` 6, `free` 7, `read_only` 8,
`no_media` 9, `x` 10.

- **In parts, if it takes several** (a host with many mounts, a connection
  that carries little: half a message each, say, as a listing's pieces
  may be). Core joins them by the generic rule, the volumes appended in
  `seq` order (`Volumes`, `ReadVolumes` in the protocol package). Every
  path is checked absolute for the host's `sep`.
- **A kind a later version adds** reads as `other`.
- **The file browser takes them** when the task ends done
  ([file browser](../file-browser/#what-feeds-it)): each volume's path is a
  folder there holding its volume, a Windows drive one of the machine's
  roots, and a volume the machine no longer has (a drive taken out) loses
  it.
- **Its view** is a table: each volume's kind (an icon), path and label,
  file system, how full it is ("12 GB free of 64 GB", a bar), and what it
  is mounted from, with **Open in File Browser** on each one that has a
  medium.

## list_volumes

Lists the host's volumes: what the file browser's roots run, through the
tab's session.

- **Core gives** nothing: a command of it takes no param core must give,
  and its own have defaults.
- **The result is a `volumes`.** At the machine's roots, **Refresh** runs
  it, and so does entering the roots while none holds a volume (with
  Auto-list on, once while the tab shows them): a Windows machine shows
  all its drives, not only those something was listed on.

## reg_users

:::caution[Draft]
An agreed design, not built yet.
:::

The Windows host's user profiles and their `HKCU` registry hives: the result of
a command that enumerates user profiles on the host (from
`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`, readable even
by standard users, together with `HKEY_USERS` to tell which hives are currently
mounted in memory):

```cddl
reg-users = {
  ? users: [* reg-user], ; some of them, in the host's order
  ? x: { * tstr => any },
}

reg-user = {
  sid: tstr,             ; the profile's SID: "S-1-5-21-…-1001", "S-1-5-18"
  ? user: tstr,          ; account name ("CORP\\alice"), when LookupAccountSid
                         ;   resolves it
  ? profile_path: tstr,  ; ProfileImagePath ("C:\\Users\\alice"), where present
  loaded: bool,          ; true when HKEY_USERS\\<sid> is currently mounted;
                         ;   false when offline (NTUSER.DAT on disk)
  ? x: { * tstr => any },
}
```

On the wire: `users` 1, `x` 2; a user's `sid` 1, `user` 2, `profile_path` 3,
`loaded` 4, `x` 5 (`protocol.RegUsers`, `protocol.RegUser`,
`protocol.ReadRegUsers`).

- **In parts, if it takes several.** Core joins them by the generic rule,
  `users` appended in `seq` order. Every `sid` is non-empty.
- **The registry browser takes them** when the task ends done ([registry
  browser](../registry-browser/#what-feeds-it)): each profile creates or
  updates an `HKCU` user scope on the machine (linking `user` and `sid` and
  merging any earlier `user:<name>` scope without a SID into `sid:<SID>`), so
  every user's `HKCU` branch appears at the browser's roots before any key of
  theirs is listed.
- **Its view** is a table: user account name, SID, whether the hive is `loaded`
  in memory or `offline` on disk, and `profile_path`, with **Open in Registry
  Browser** on each row (opening that user's `HKCU` root).

## list_reg_users

:::caution[Draft]
An agreed design, not built yet.
:::

Lists the Windows host's user profiles and whether their `HKCU` hives are
loaded: what the [registry browser](../registry-browser/)'s roots run on
**Refresh** (and once with **Auto-list** when no `reg_users` listing has been
recorded yet), through the tab's session.

- **Core gives** nothing: a command of it takes no param core must give, and
  its own have defaults.
- **Needs result** `reg_users`.

## reg_key

:::caution[Draft]
An agreed design, not built yet.
:::

One Windows registry key's subkeys and values: the result of a command that
reads a key on a Windows host (`reg_query`, `reg_ls`, whatever the factory
calls it).

As with [`dir_listing`](#dir_listing), a minion sends what it read as a
[registry listing](../minion-messages/tasks-and-results/#registry-listings)
(`reg` on its result parts), which core also keeps in the machine's [registry
browser](../registry-browser/), and core makes the task's `data` from the
task's first registry listing (`id` 0). When the command declares
[`postprocess`](../task-processing/), `postprocess` may return `data` in the
`reg_key` shape directly, and core feeds the registry browser from it when the
task ends.

### Data

In CBOR (`protocol.RegKey`, `protocol.RegSubkey`, `protocol.RegValue`):

```cddl
reg-key = {
  path: tstr,           ; the key read, from its normalized short hive:
                        ;   "HKLM", "HKLM\\SOFTWARE\\Microsoft"
  ? parent: tstr,       ; the parent key; left out at a hive root
  ? modified: int,      ; the key's last write time, unix seconds
  ? sid: tstr,          ; for HKCU, the user SID of the hive that was opened
  ? user: tstr,         ; for HKCU, the account name of the hive that was opened
  subkeys: [* reg-subkey],  ; may be empty
  values: [* reg-value],    ; may be empty
}

reg-subkey = {
  name: tstr,           ; the subkey's name in the key, never empty, no "\\"
  ? modified: int,      ; unix seconds
  ? x: { * tstr => any },
}

reg-value = {
  name: tstr,           ; "" for the unnamed (Default) value
  type: "none" / "sz" / "expand_sz" / "binary" / "dword" / "dword_be" /
        "link" / "multi_sz" / "resource_list" /
        "full_resource_descriptor" / "resource_requirements_list" /
        "qword" / "other",
  ? raw_type: uint,     ; when type is "other": the host's Win32 dwType
  ? size: uint,         ; the value's full size on the host, in bytes
  ? data: tstr / [* tstr] / uint / bstr,  ; inline up to 16 KiB
  ? truncated: bool,    ; true when capped at 16 KiB
  ? x: { * tstr => any },
}
```

- `path` starts with `HKCR`, `HKCU`, `HKLM`, `HKU` or `HKCC` (core normalizes
  full hive names such as `HKEY_LOCAL_MACHINE` to their short forms).
- Under `HKCU`, `sid` and `user` identify the target user whose hive was read
  (shown beside `HKCU` in the task view and used by **Open in Registry Browser**
  to select that user's `HKCU` scope).
- Subkeys and values may arrive in any order across the listing's pieces; the
  view sorts subkeys by name and values with `(Default)` (`name` `""`) first.
- A key that could not be opened (`err` on the `reg` piece) fails the single-key
  task (`ok: false`, with `err`) and records `list_err` on the key in the
  registry browser.

### View

In the console, a `reg_key` task shows:

- **Path crumbs** from the hive root (with the target `user` / `sid` badge when
  under `HKCU`), **Up** (above a hive root: disabled), **Refresh**, **Walk from
  here**, **Search from here…**, **New key…**, **New value…** and **Open in
  Registry Browser** (at `path`, in its `HKCU` user scope; actions initiated
  from the view forward the task's `user` arg).
- **Subkeys** (clickable to run [`list_reg_key`](#list_reg_key), with a context
  menu for **List key**, **Walk from here**, **Search from here…**, **Delete
  key…** and **Copy path**) and **Values** (`(Default)` first, showing Name,
  Type as `REG_SZ` / `REG_DWORD` / …, rendered Data, a `truncated` size badge
  when capped at 16 KiB, and a context menu for **Edit value…**, **Delete
  value…**, **Copy name** and **Copy data**), filtered by a search box.

## list_reg_key

:::caution[Draft]
An agreed design, not built yet.
:::

Lists one Windows registry key's subkeys and values: what a `reg_key`'s crumbs,
Up and **List key** run, and what the [registry browser](../registry-browser/)
runs on **Refresh** and **Auto-list**.

- **Core gives**:
  - `path`, a `string`: the key to read (`"HKLM"`,
    `"HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run"`).
  - `user`, a `string` (`required: false`, `default: ""`): when `path` starts
    with `HKCU`, which user's `HKCU` hive to open ([Targeting another user's
    `HKCU`](#targeting-another-users-hkcu)); `""` opens the minion's current
    token's `HKCU`. Ignored under other hives.
- **Needs result** `reg_key`.
- Opens the key in the host's native 64-bit view (`KEY_WOW64_64KEY` on 64-bit
  Windows, unless a command's own defaulted param asks for the 32-bit view).

### Targeting another user's `HKCU`

Every registry key and value action (`list_reg_key`, `walk_reg`, `search_reg`,
`create_reg_key`, `delete_reg_key`, `set_reg_value`, `delete_reg_value`) takes
`user` (`string`, `required: false`, `default: ""`), and follows one rule when
`path` is under `HKCU` (under `HKCR`, `HKLM`, `HKU` and `HKCC`, `user` is
ignored):

1. **`user` is `""` (the default)**: the minion opens `HKEY_CURRENT_USER` for
   its current effective token, and reports that token's SID and account name in
   `sid` and `user` on any `reg` piece (`part` 0) it sends.
2. **`user` is non-empty** (a SID `"S-1-5-21-…-1001"` or an account name
   `"CORP\\alice"` / `"alice"`, resolved to a SID via `LookupAccountNameW`):
   - If the resolved SID matches the calling token's own SID, the minion opens
     `HKEY_CURRENT_USER`.
   - Else if `HKEY_USERS\<SID>` is currently mounted (the user is logged in),
     the minion opens `HKEY_USERS\<SID>` (or `HKEY_USERS\<SID>\<subpath>`).
   - Else (the user is logged out and their hive sits in
     `<ProfileImagePath>\NTUSER.DAT` under `ProfileList\<SID>`): a factory's
     minion may, when privileged (`SeBackupPrivilege` and
     `SeRestorePrivilege`), temporarily mount `NTUSER.DAT` with `RegLoadKeyW`
     (under a temporary key in `HKEY_USERS`, serialized per SID and unloaded
     with `RegUnLoadKeyW` before the task ends), or else fail the task saying
     the user hive is not loaded (for `list_reg_key`, sending an `err` piece).
   - Every `reg` piece (`part` 0) the minion emits still writes `path` starting
     with `HKCU` (`"HKCU"`, `"HKCU\\Software\\…"`), and sets `sid` and `user` to
     the **target hive's** SID and account name so core places the entries in
     that user's `HKCU` scope.
3. **Write and delete actions**, which send no `reg` pieces, have their target
   `HKCU` scope resolved by core from the task's `user` arg when non-empty
   (matching an existing scope on the machine by `sid` or case-folded account
   name, or creating one), falling back to the task's effective host user
   (`MinionTask.as.user`, else `hello.user`) only when `user` is `""`.

## reg_walk

:::caution[Draft]
An agreed design, not built yet.
:::

A walk or host-side search over a Windows registry key and the keys under it:
the result of a command that visits many keys in one task. What it reads or
matches goes to core as [registry
listings](../minion-messages/tasks-and-results/#registry-listings) (`reg` on
result parts), straight into the machine's [registry
browser](../registry-browser/) as they arrive; its `data` says where the walk
or search stands:

```cddl
reg-walk = {
  root: tstr,           ; the key walked or searched, normalized
  keys: uint,           ; keys visited so far
  values: uint,         ; values read so far
  ? matches: uint,      ; keys and values matched, when searching
  ? unread: uint,       ; keys it could not open (each a reg piece with err)
  ? skipped: uint,      ; keys it did not enter: past depth or limit
  ? current: tstr,      ; the key it is reading; left out once it ended
  ? x: { * tstr => any },
  ? sid: tstr,          ; for HKCU, the target hive's user SID
  ? user: tstr,         ; for HKCU, the target hive's account name
}
```

On the wire: `root` 1, `keys` 2, `values` 3, `matches` 4, `unread` 5,
`skipped` 6, `current` 7, `x` 8, `sid` 9, `user` 10 (`protocol.RegWalk`,
`protocol.ReadRegWalk`).

- **Every part says it whole**, `root` (and `sid` / `user`, under `HKCU`)
  included, and **core keeps only the newest**, by `seq`, just as
  [`dir_walk`](#dir_walk) does.
- **Its view** shows `root` (with the target `user` / `sid` when under `HKCU`),
  the keys and values visited (and `matches` when present), `unread`,
  `skipped`, `current`, and **Open in Registry Browser** at `root` (in that
  `HKCU` user scope).

## walk_reg

:::caution[Draft]
An agreed design, not built yet.
:::

Walks a Windows registry key and the keys under it: what **Walk from here**
runs on a key in [`reg_key`](#reg_key) or the [registry
browser](../registry-browser/).

- **Core gives**:
  - `path`, a `string`: the root key to walk.
  - `user`, a `string` (`required: false`, `default: ""`): target user for
    `HKCU` ([Targeting another user's `HKCU`](#targeting-another-users-hkcu)).
  - Depth and key/value limits are the command's own params, with defaults of
    its own.
- **Needs result** `reg_walk`. Each key visited sends a whole `reg` listing
  (or an `err` piece when opening it fails).

## search_reg

:::caution[Draft]
An agreed design, not built yet.
:::

Searches a Windows registry subtree on the host without sending unmatched keys
over the wire: what **Search on host** in the [registry
browser](../registry-browser/#search) and **Search from here…** on a key run.

- **Core gives**:
  - `path`, a `string` (the root key to search under, such as `"HKLM"` or
    `"HKCU\\Software"`).
  - `query`, a `string` (required: matched without case by substring, or as a
    glob when it holds `*` or `?`, against key names, value names and string
    value data `sz`, `expand_sz` and `multi_sz`).
  - `user`, a `string` (`required: false`, `default: ""`): target user for
    `HKCU` ([Targeting another user's `HKCU`](#targeting-another-users-hkcu)).
  - Depth, max matches, case sensitivity, or which of key names, value names
    and value data to check may be the command's own params, each with a
    default.
- **Needs result** `reg_walk` (reporting `keys` scanned and `matches` found).
- For every key where the key itself, a subkey name or a value matches, the
  minion sends a `reg` piece for that key marked **`partial: true`** carrying
  the matched subkeys and values (and `sid` / `user` when under `HKCU`): core
  adds them to the machine's registry snapshot as they arrive, without marking
  unmatched siblings on that key gone.

## create_reg_key

:::caution[Draft]
An agreed design, not built yet.
:::

Creates a Windows registry key (and any missing keys along the path to it, as
`RegCreateKeyEx` does; succeeds when the key already exists): what **New key…**
runs.

- **Core gives**:
  - `path`, a `string`: the key to create (`"HKCU\\Software\\App"`).
  - `user`, a `string` (`required: false`, `default: ""`): target user for
    `HKCU` ([Targeting another user's `HKCU`](#targeting-another-users-hkcu)).
- **No result.** When the task ends with `ok: true`, core marks the key and its
  ancestors up to the hive present in the target scope of the machine's
  [registry browser](../registry-browser/#what-feeds-it).

## delete_reg_key

:::caution[Draft]
An agreed design, not built yet.
:::

Removes a Windows registry key: what **Delete key…** runs.

- **Core gives**:
  - `path`, a `string`: the key to remove.
  - `recursive`, a `bool`: when `true`, removes the key together with every
    subkey and value under it (`RegDeleteTree`); when `false`, a key that still
    has subkeys stays and the task fails, saying so.
  - `user`, a `string` (`required: false`, `default: ""`): target user for
    `HKCU` ([Targeting another user's `HKCU`](#targeting-another-users-hkcu)).
- **No result.** A command must refuse the five hive roots (`HKCR`, `HKCU`,
  `HKLM`, `HKU`, `HKCC`), whatever `recursive` says. When the task ends with
  `ok: true`, core marks the key and everything under it gone in the target
  scope of the [registry browser](../registry-browser/#what-feeds-it).

## set_reg_value

:::caution[Draft]
An agreed design, not built yet.
:::

Creates or updates a value on a Windows registry key: what **New value…** and
**Edit value…** run.

- **Core gives**:
  - `path`, a `string`: the key holding the value.
  - `name`, a `string` (`required: false`, `default: ""`): the value's name on
    the key; `""` targets the key's unnamed `(Default)` value.
  - `value`, a `structured` param with `format: "reg_value"` ([Structured
    values](../minion-build/#structured-values)): `{"type", "data"}`, sent to
    the minion in its numbered CBOR form `reg-value-arg`.
  - `user`, a `string` (`required: false`, `default: ""`): target user for
    `HKCU` ([Targeting another user's `HKCU`](#targeting-another-users-hkcu)).
- **No result.** Opens `path` and writes the value (`RegSetValueEx`), failing
  when the key does not exist (unless a command's own defaulted param creates
  it). When the task ends with `ok: true`, core records the value and its
  `written` mark on the key in the target scope of the [registry
  browser](../registry-browser/#what-feeds-it).

## delete_reg_value

:::caution[Draft]
An agreed design, not built yet.
:::

Removes a value from a Windows registry key: what **Delete value…** runs.

- **Core gives**:
  - `path`, a `string`: the key holding the value.
  - `name`, a `string` (`required: false`, `default: ""`): the value's name;
    `""` removes the key's `(Default)` value (`RegDeleteValue` with `""`).
  - `user`, a `string` (`required: false`, `default: ""`): target user for
    `HKCU` ([Targeting another user's `HKCU`](#targeting-another-users-hkcu)).
- **No result.** When the task ends with `ok: true`, core marks the value gone
  on `path` in the target scope of the [registry
  browser](../registry-browser/#what-feeds-it).

## file_stream

A file the minion [streamed](../minion-messages/file-transfers/#streaming-a-file) to
whoever downloaded it: the result of a command that sends a file of any
size, with nothing kept in core. The task's `data`, in one part at its end
(when the downloader had every byte), says which file:

```cddl
file-stream = {
  xfer: bstr .size 16,
  path: tstr,            ; the file's path on the host
  size: uint,
  ? sha256: bstr .size 32,  ; when the minion read it whole, in order
}
```

On the wire: `xfer` 1, `path` 2, `size` 3, `sha256` 4, `x` 5. The protocol
package has it as `protocol.FileStream`, read and checked by
`protocol.ReadFileStream`. Core checks `xfer`, `size` and (when given)
`sha256` against the stream it relayed: data that does not match shows as a
problem, as data that does not fit its result does.

The stream shows from the minion's announcement, before the data: GraphQL
gives it as the task's `stream`: the file's name and size, how far the
minion has sent and the downloader has, and the stream's state: waiting
for a downloader, streaming, paused (its downloader went away, or is
slow), done, or cancelled. A file within core's limit for kept files is
kept as it passes ([core's copy](../minion-messages/file-transfers/#cores-copy-of-a-stream)):
the task's `file`, which the Data tab shows as a download's once it is
whole.

### Downloading a stream

`GET /api/v1/minion-streams/{task}`: to a browser or curl, a download like
any other.

- It answers at once with `Content-Length` (the size the minion
  announced), `Content-Disposition` (the file's name), `Accept-Ranges:
  bytes` and a strong `ETag`; the bytes follow as the minion sends them.
- `Range: bytes=N-` resumes from N: `206 Partial Content`, as a browser's
  Resume and `curl -C -` ask. `If-Range` with the `ETag` is honoured.
- Before the minion has announced the file, a request waits for it (an
  hour at most, then `503`); once the stream's task ended, `410 Gone`. A
  range past the end is `416`.
- One downloader at a time: **the newest wins**. A second request takes the
  stream from its own `Range`, and the first is cut, so a retry whose old
  connection core has not yet seen die works.
- Auth: the session cookie (the view's Download button), or a **signed
  link** (`?sig=…`) for that one stream, valid while the stream lasts and
  24 hours at most: the view's **Copy curl** gives
  `curl -C - -o <name> '<link>'`, which resumes when run again.

### View

The task's Stream tab, laid out as a file's Overview:

- the file's kind, name, size and path on the host;
- **Download**, and **Copy curl**;
- the state: "Waiting for a downloader", or the downloader's progress (a
  bar, the rate, the time left), "Paused" when it went away;
- **Stop** (the task's own): ends the stream;
- its details: path, size, SHA-256 once the data says it, state, when it
  started and ended.

## stream_file

Streams a file to whoever downloads it: what a listing's file's **Stream**
runs.

- **Core gives**:
  - `path`, a `string`: the file to stream, `path` + `sep` +
    the entry's name for a file in a listing;
  - `max_rate`, a `bytes` ([Max speed](#max-speed)): as a download's.
- **Needs result** `file_stream`.
- The command's minion [streams](../minion-messages/file-transfers/#streaming-a-file) the
  file for the task, and ends the task with the `file_stream` data once its
  downloader has every byte.

## screenshot

A picture of the host's screen: the result of a command that takes one.
The picture is no file on the host: the minion makes it, and sends it as
[a minion sends a file](../minion-messages/file-transfers/#a-minion-sending-a-file),
its first chunk's `name` a file name it picks, without a path
(`screen.png`). Core keeps it in its minion files bucket, as a download.
The task's `data`, in one part at its end (once core has every byte), says
which picture:

```cddl
screenshot = {
  xfer: bstr .size 16,  ; the transfer the picture came in
  size: uint,
  sha256: bstr .size 32,
  width: uint,          ; pixels
  height: uint,
  ? display: tstr,      ; the screen, as the host names it ("\\\\.\\DISPLAY2",
                        ;   "HDMI-1"); left out for all of them in one picture
  ? x: { * tstr => any },
}
```

On the wire: `xfer` 1, `size` 2, `sha256` 3, `width` 4, `height` 5,
`display` 6, `x` 7. The protocol package has it as `protocol.Screenshot`,
read and checked by `protocol.ReadScreenshot`.

- **One picture a task.** Which screen, and in what format, are the
  command's own params (`display`, `format`), each with a default; without a
  screen, the picture holds every screen as the host lays them out.
- **A PNG or a JPEG.** Core reads the file's type from its first bytes, as
  for any kept file, and when the task's last part comes checks its `xfer`,
  `size` and `sha256` against the file it kept. A file that is neither, or
  does not decode, or data that does not match it, shows as a problem, as
  data that does not fit its result does.
- **Not the file system's.** It has no path: the
  [file browser](../file-browser/) takes nothing from it.
- **Marked as a screenshot.** Screenshots have `kind: "screenshot"` (a
  download's is empty, a [task file](#task-files)'s `task`). GraphQL's
  `minionFiles(operationId, kind, machine, sessionId, last, before)` lists an
  operation's files of one kind (`screenshot`, or `task` for the files
  operators uploaded), every session's, newest first, a page at a time (50,
  at most 200), for any member of the operation. `machine` narrows them to
  one machine, `sessionId` to one session, and both may be given together.
  Each says its task and session, and a screenshot's its machine key,
  `width`, `height`, `display` and `thumb`.
- **A thumbnail.** Core provides a 400 × 400 px JPEG thumbnail for each
  screenshot (pictures over 40 million pixels or 64 MiB get none).
  `GET /api/v1/minion-files/{id}?thumb=1` serves it inline.
- **Deletion.** An operation's operator can delete a complete screenshot from
  its task view or the machine's Media viewer (`deleteScreenshot(id)`). Core
  deletes its picture, thumbnail, staging chunks and record; the task and its
  result stay. Downloads and task files cannot be deleted through this
  mutation, and agent keys are rejected.

How the picture moves, and where core keeps it and its thumbnail, is in
[File Transfers](../minion-messages/file-transfers/#a-minion-sending-a-file).
The session's **Media** tab shows its machine's screenshots from every
session as thumbnails, with an optional session filter; each picture is
labeled with the session that produced it. A screenshot keeps the machine key
its session had when the transfer began (or `session:<id>` for a missing or
ephemeral machine ID). Older pictures are backfilled the same way as
[recordings](../tunnel-fronts/#recordings).

### View

The task opens on its File tab, before its output (which only says which
screen), and the tab, as a download's, on **Preview**: the picture, fitted
to the pane. The Overview's details give its name, its size in
pixels and its screen where a download's give its path, and its small
picture beside Download is the thumbnail. The toggle shows the task's data
as raw JSON.

## process_list

The host's processes: the result of a command that lists them (a `ps`, a
`processes`), those the minion sees (on Linux, its PID namespace's: a
container's own):

```cddl
process-list = {
  sep: "/" / "\\",          ; the host's path separator, on every part
  ? processes: [* process], ; some of them, in any order
  ? x: { * tstr => any },
}

process = {
  pid: uint,
  ? ppid: uint,             ; its parent's pid, as the host keeps it, the
                            ;   parent alive or not; left out for none
  name: tstr,               ; its image's name, without a path: "sshd",
                            ;   "svchost.exe"
  ? path: tstr,             ; its executable, absolute, as the host writes it
  ? cmdline: tstr,          ; its command line as the host shows it: a
                            ;   Windows process's own, a Unix one's args
                            ;   joined by spaces
  ? user: tstr,             ; who it runs as, as the host names them: "root",
                            ;   "CORP\\ann", "NT AUTHORITY\\SYSTEM"
  ? started: int,           ; when it started, unix seconds
  ? session: uint,          ; Windows: the session it runs in, 0 for services
  ? integrity: "low" / "medium" / "high" / "system" / "root" / "user",
                            ; as the hello's: its token's level on Windows,
                            ;   root or user (its effective uid) on Unix
  ? arch: tstr,             ; GOARCH-style, as the hello's: "386" for a
                            ;   32-bit process on 64-bit Windows
  ? threads: uint,
  ? memory: uint,           ; bytes resident: its working set, its RSS
  ? cpu_time: uint,         ; milliseconds of CPU it used, user and kernel
  ? state: "running" / "sleeping" / "waiting" / "stopped" / "zombie",
                            ; waiting: in the kernel, uninterruptible (D);
                            ;   stopped: by a signal, or every thread
                            ;   suspended (Windows); zombie: ended, not yet
                            ;   reaped by its parent
  ? x: { * tstr => any },
}
```

On the wire: `sep` 1, `processes` 2, `x` 3; a process's `pid` 1, `ppid` 2,
`name` 3, `path` 4, `cmdline` 5, `user` 6, `started` 7, `session` 8,
`integrity` 9, `arch` 10, `threads` 11, `memory` 12, `cpu_time` 13, `state`
14, `x` 15. `integrity` goes by the hello's numbers (`low` 1 … `user` 6),
`state` by its own: `running` 1, `sleeping` 2, `waiting` 3, `stopped` 4,
`zombie` 5. Core keeps their names, as it does a listing's entry types; one
a later version adds shows by its number. Both sets are in the
[Registry](../minion-messages/wire-format/#registry).

- **In parts, if it takes several**, as `volumes` may: core joins them by
  the generic rule, the processes appended in `seq` order (`ProcessList`,
  `ReadProcessList` in the protocol package). A list past a
  task's 4 MiB (tens of thousands of processes, or very long command lines)
  is truncated, as any task's data, and its view says it is not whole.
- **Checked as it comes**: `sep` on every part; each process a pid and a
  name; a path absolute for the host's `sep`. A pid the data gives twice
  shows once, as it first came.
- **What the minion could read.** A process it may not open (another
  user's, a protected one) has what it could read of it: its pid and its
  name at least.
- **Not the file system's.** The [file browser](../file-browser/) takes
  nothing from it; a process's path opens its folder there when an operator
  asks (its view, below).
- **This session's minion** is the process whose pid its latest
  [hello](../minion-messages/sessions/#hello) said: core marks it, the data
  says nothing of it.

More of a process's actions come as commands need them: suspend and resume,
a memory dump (a `file_download`), its modules and handles.

### View

The task's Data tab shows the list as a table, read from core a page at a
time, searched and sorted by core:

- **A tree** at first: each process under its parent, siblings in the order
  they started, then by pid. A process whose parent is not in the list (it
  ended, or the chain of parents loops back, as reused pids on Windows can
  make it) is a root. Lines draw the tree beside the names: from each
  parent down to its processes, a corner at each, its last one's closing
  the line.
- **Folding**, in the tree with no search: a process's toggle folds away
  the processes under it (how many shows beside its name), and the toolbar
  folds them all, folds the operating system's own trees (its kernel's
  threads on Linux, `kthreadd`; on Windows its kernel's processes,
  `System`, and its services, `services.exe`), or unfolds them all. Nothing
  is folded at first; a search shows every match, folds aside.
- **Flat**, sorted by pid, name or user (their columns' headers), or by
  any of those, memory, CPU time, threads or started (**Sort**), either way
  (again: the other way; memory, CPU time, threads and started the largest
  or the latest first). **Tree**, a toggle, turned off lists them flat by
  pid, and turned on shows the tree again.
- **A search** matches the name, the pid, the user, the path and the
  command line. In the tree, a match shows under its ancestors, muted where
  they do not match.
- **Its columns**: pid; name, indented by depth, this session's minion
  marked; user; the command line. The width goes to the pid and the name
  first, whole, then to the user, and the command line takes the rest; the
  widths hold as the table scrolls, a value too long for its column cut,
  whole in its title. A click on a row opens it (another closes it): its
  values whole and wrapped, and under its command line its memory, CPU
  time, threads and start time. Integrity, session, state and architecture where the list has
  them: the integrity where it says more than who (a Windows level; a Unix
  one is its uid's, so only `root` for an account of another name), the
  architecture where it is not the host's (the hello's), the state where it
  is not running or sleeping.
- **Marks**, each user's own: **Mark by name…** in a process's context
  menu marks every process of its name (a color or a style, an icon or an
  emoji, as sessions are marked), in every process list of every
  operation; a name matches whatever its case (`Firefox.exe` is
  `firefox.exe`). Nobody else sees them. **Built-in marks**, the
  deployment's own, mark names for every user, who sees one until they clear
  it or set their own (**Use the built-in mark** goes back to it): core reads
  them at start from a file the deployment mounts ([Built-in process
  marks](../../core-infrastructure/#built-in-process-marks)), none without
  one. The mark dialog's tooltips say each choice's value as that file
  writes it: `color: red-strong`, `icon: Flame`, `emoji: 🦊 (U+1F98A)` (the
  file takes the emoji itself; its code points are there to check it by).
- **A process's context menu**: copy its pid, name, path or command line;
  **Kill…** ([`kill_process`](#kill_process)): a confirmation first, with
  the process's name and pid, **Force** (off), and for this session's
  minion a warning that the minion ends with it. Where it has a path, **List
  its folder** ([`list_dir`](#list_dir), the path up to its last `sep`) and
  **Download** ([`download_file`](#download_file)). Each runs the session's
  commands with the action, a submenu when there are several.
- **Refresh**, above the table, runs [`list_processes`](#list_processes): a
  new task, which the view opens.

GraphQL's `minionTaskProcesses(taskId, search, sortBy, sortDirection, first,
after, fold, flip)` gives a page of a task's processes to a member of its operation
(50, at most 2000), each with its `depth` in the tree, its `children` in the
list, `minion` (this session's), `context` (shown for a match below it, not
matching itself), the lines that draw the tree to it: `last` (the last of
its parent's processes shown) and `guides` (for each level above its
parent's, whether a line goes on down there; a root and a flat list's rows
have neither), `stem` (its processes shown below it), `hidden` (how many
under it a fold hides), `mark` (the one it shows the caller: their own on
its name, else its built-in mark unless they cleared it; `builtin` says
which; null for none), and `builtinMark` (its name has one). `order` is `TREE` (the default), `PID`, `NAME`,
`USER`, `MEMORY`, `CPU_TIME`, `STARTED` or `THREADS`; in the tree with no
search, `fold` is `NONE` (the default), `SYSTEM` or `ALL`, and `flip` the
pids folded the other way. `totalCount` counts the matches (those folds hide
too), `hidden` how many folds hide, `systemTrees` how many of the operating
system's own trees the list has, and `sep` is the host's separator. Core
reads the task's data, joined, and orders and folds it for each page.
`setMinionProcessMark(name, mark)` sets the caller's mark on a name, a mark
as a session's, in place of its built-in mark (null, or one with nothing
set, clears it: none shows, a built-in one hidden too);
`resetMinionProcessMark(name)` takes theirs, or their clearing, away, back
to the built-in mark. An agent API key may do neither.
The toggle shows the data as raw JSON.

## list_processes

Lists the host's processes: what a process list's Refresh runs.

- **Core gives** nothing: a command of it takes no param core must give,
  and its own have defaults (a command may leave out command lines, or
  Linux's kernel threads, by a param of its own).
- **The result is a `process_list`.**

## kill_process

Ends a process on the host: what a process list's Kill runs.

- **Core gives** `pid`, an `int`: the process; `started`, an `int`: when it
  started, unix seconds, as the list said it, or 0 when the list did not
  say; `force`, a `bool`.
- **No result.** The task's output says what it did. The list stays as it
  was read: Refresh shows the process gone.
- **The process listed, or none.** Pids are reused: given a `started`, the
  minion ends the process only if the one with that pid started then (to
  the second), and fails the task otherwise, saying the pid is another
  process's now. Given 0, it ends whatever has the pid.
- **`force`**: off, the minion asks the process to end where the host has a
  way every process gets (SIGTERM on Unix: it may clean up first, or not
  end at all); on, it ends it at once (SIGKILL; Windows' TerminateProcess).
  Windows has no ask that every process heeds: a minion ends the process
  at once either way, unless its factory says otherwise.
- **Its own process** the minion ends last: it sends the task's done part,
  then exits.
- The task fails, saying why, for a pid no process has, or a process the
  minion may not end (another user's, a protected one).

## table

Rows of values under columns the data names itself: the result of a command
whose data core only shows, and that no other result fits (a query's rows,
a host's settings, the accounts a minion found). A factory's command uses it
in place of its own shape, which would show only as raw JSON. Where a result
of core's fits the data (a listing, a process list), the command names that
one: a table's rows offer no actions, and core takes nothing from them.

```cddl
table = {
  ? title: tstr,          ; what the table is, shown above it: first part
  ? columns: [+ column],  ; its columns, in order: first part, required there
  ? rows: [* row],        ; some of its rows, in order
  ? x: { * tstr => any },
}

column = {
  key: tstr,              ; ^[a-z][a-z0-9_]{0,62}$, unique in the table
  ? label: tstr,          ; its header; the key when left out
  type: "string" / "int" / "number" / "bool" / "bytes" / "duration" /
        "datetime" / "url",
  ? unit: tstr,           ; shown after an int's or a number's value: "ms",
                          ;   "%"
  ? x: { * tstr => any },
}

row = [* cell]            ; a cell a column, in the columns' order; a row
                          ;   shorter than the columns leaves the rest empty
cell = tstr / int / float / bool / null   ; by its column's type; null: empty
```

On the wire: `title` 1, `columns` 2, `rows` 3, `x` 4; a column's `key` 1,
`label` 2, `type` 3, `unit` 4, `x` 5. `type` goes by its own numbers,
`string` 1, `int` 2, `number` 3, `bool` 4, `bytes` 5, `duration` 6,
`datetime` 7, `url` 8 (the [Registry](../minion-messages/wire-format/#registry)),
and core keeps the names. A row is an array, not a map: its cells take their
keys from the columns, once for the table rather than once a row.

### Cells

Each column's type is one of the [field types](../field-types/#types), and
its cells take that type's minion value, so they read and show as a form's
fields of that type do:

| Type | A cell | Shown |
|---|---|---|
| `string` | text | as it is |
| `int` | an integer | as it is, its `unit` after it |
| `number` | an integer or a float | as it is, its `unit` after it |
| `bool` | `true` / `false` | yes or no |
| `bytes` | an unsigned integer, bytes | a size, `12.4 GB` |
| `duration` | an unsigned integer, milliseconds | a duration, `1m 30s` |
| `datetime` | an integer, unix seconds | the app's date and time, `2026.12.05 10:30:00` |
| `url` | text, an absolute URL | as text, to copy: never a link |

- **`null` is an empty cell**, in any column; so are the cells a short row
  leaves out.
- **A float that is no number** (`NaN`, an infinity) is refused, as a value
  of the wrong type is.
- **Text** is a cell's own: a factory that has bytes to show puts them as
  hex or base64 in a `string` column.

### Parts

A table that does not fit one message comes in parts, as a `volumes` may:

- The **first part** (`seq` 0) carries `columns`, and `title` if it has one,
  and may carry rows.
- **Later parts** carry rows only: core joins them by the generic rule, the
  rows appended in `seq` order.
- A table with **no rows** is its first part's columns alone: the view says
  it is empty.

The rows count toward the task's 4 MiB, as any data does; past it, the
table is cut, and its view says it is not whole.

### Checked as it comes

As every result's data is ([What core does with a
result](#what-core-does-with-a-result)): a part that does not fit is kept,
and the task flagged with the first problem, its data shown as raw JSON.

- The first part has `columns`: 1 to 64, each `key` unique and of the
  pattern above, each `type` one of the eight. A later part with `columns`
  or `title` does not fit.
- `label` and `unit` up to 120 bytes, `title` up to 200.
- Each row has no more cells than columns, and each cell the type its
  column takes (or `null`); a cell's text, up to 64 KiB, UTF-8.
- A later part's rows are checked against the first part's columns, which
  core reads from the part it kept; one that comes before the first part
  (a late resend of seq 0) is checked alone (its cells plain values, its
  rows 64 cells at most), and against the columns when the table is read.
- A type a later version adds shows its cells as text, and takes any plain
  value.

### View

The task's Data tab shows the table, read from core a page at a time,
searched and sorted by core, as a process list is:

- **Its title**, when it has one, above it, with how many rows it has (or
  match a search), and **not whole** when its data was cut or parts of it
  never came.
- **Its columns** in the data's order, each header its label. The widths go
  by type (a `bool`, a `bytes`, a `datetime` the room their values take),
  and the text columns share the rest; numbers (`int`, `number`, `bytes`,
  `duration`) at the column's right end, an empty cell a dash; the widths hold as the table
  scrolls, a value too long for its column cut, whole in its title. A click
  on a row opens it (another closes it): each column's label and its value
  whole, wrapped.
- **Sort** by a column's header, by its type (a `bytes` by size, a
  `datetime` by time, text as text, case aside), again the other way; empty
  cells last either way. Sizes, durations and times sort the largest or the
  latest first, the rest the smallest first. At first, the rows in the
  data's order, and **Data order** goes back to it.
- **A search** matches a row by any of its cells, as text, case aside: every
  word in one cell or another.
- **A row's context menu** copies the cell right-clicked as it is shown,
  and its value where that differs (a size's bytes, a time's seconds), or
  the row: its values tab-separated, in the columns' order. When the command
  declares `row_actions` ([Commands](../minion-build/#commands)), each action
  whose target `command` is available in the session also appears as a button
  on the row and at the top of its context menu: `"prefill"` (default) opens
  the session's command form with the bound params filled from the row's
  cells (matching or clamping enum options and falling back to defaults when
  a cell is empty), while `"run"` queues the command directly.
- **Download CSV**, above the table: the whole table, its header the
  columns' labels, each cell its value (a `bytes` its bytes, a `duration`
  its milliseconds, a `datetime` RFC 3339 in UTC, an empty cell empty),
  from `GET /api/v1/minion-tasks/{id}/table.csv`. A text cell a spreadsheet
  would take as a formula (one that starts with `=`, `+`, `-`, `@`, a tab or
  a carriage return) starts with a `'` there: the cells are the host's. A
  task whose result is not a table answers 404, one whose data does not
  fit 422.

GraphQL's `minionTaskTable(taskId, search, sortBy, sortDirection, first, after)` gives a
member of the task's operation its `title`, its `columns` (each `label`
its label, else its key) and a page of its rows (50, at most 2000), each
row's `index` (its place in the table) and `cells`, one a column, as JSON
(the [JSON mapping](#as-json-for-the-web-app): an integer beyond 2^53 as
its digits); `sort` is a column's key, none for the data's order;
`totalCount` counts the matches, and `whole` is false when the task's data
was cut or parts of it are missing. A search's text of a cell is its value
(a `datetime` as RFC 3339 in UTC). A task whose data does not fit is
refused, its data shown raw. Core reads the task's data, joined, and
searches and orders it for each page. The toggle shows the data as raw
JSON.

## event_sequence

Things that happened on the host, each at its time, of kinds the data
names itself: the result of a command that watches something and says what
changed, or that reads what a host recorded. What an event is, the factory
decides. A monitor of a laptop's battery sends its level at every 10%
step, and a change of power source as the charger is plugged in or out;
another sends the USB devices plugged in, the windows that took focus, or
the files a folder gained. Core knows only what every event has, its time
and its type; the rest are the fields its type declares, each of a field
type, as a [table's](#table) columns are.

A **monitor** runs until it is stopped (Cancel), or until its own end comes
(a count, a time, the thing it watches gone), sending its events as they
happen; a command that reads a history (a battery's log, the devices a host
has seen) sends them and ends. Both are the same result.

```cddl
event-sequence = {
  ? title: tstr,               ; what the sequence is, shown above it:
                               ;   first part
  ? types: [+ event-type],     ; its types: any part, before (or beside)
                               ;   its first event; each key once a task
  ? events: [* event],         ; some of its events, in order
  ? dropped: uint,             ; events the minion dropped before this
                               ;   part's, unsent (it had no room for them)
  ? x: { * tstr => any },
}

event-type = {
  key: tstr,                   ; ^[a-z][a-z0-9_]{0,62}$, unique in the task
  ? label: tstr,               ; its name, shown; the key when left out
  ? fields: [* column],        ; its fields, in order: a table's columns
  ? x: { * tstr => any },
}

event = [time, type, * cell]   ; time: unix milliseconds, the minion's
                               ;   clock; type: its type's key; a cell a
                               ;   field, in the fields' order, a table's
                               ;   cell (an event shorter than its fields
                               ;   leaves the rest empty)
```

On the wire: `title` 1, `types` 2, `events` 3, `dropped` 4, `x` 5; an event
type's `key` 1, `label` 2, `fields` 3, `x` 4; a field is a table's
[column](#table), with its numbers, and its `type` goes by the table column
types' numbers (the [Registry](../minion-messages/wire-format/#registry)).
An event is an array, as a table's row is: its fields' keys come once, with
its type.

A battery monitor's first part, named (as core keeps it), in CBOR's
diagnostic notation:

```cddl
{
  "title": "Battery",
  "types": [
    {"key": "battery_level", "label": "Battery level", "fields": [
      {"key": "level", "type": "int", "unit": "%"},
      {"key": "charging", "type": "bool"}]},
    {"key": "power", "label": "Power source", "fields": [
      {"key": "source", "type": "string"}]}
  ],
  "events": [
    [1796139043120, "battery_level", 80, false],
    [1796139651007, "power", "ac"],
    [1796140023554, "battery_level", 80, true]
  ]
}
```

- **An event's time** is when it happened, by the minion's clock, in
  milliseconds: an event that waited for the minion's next message (a
  minion that checks in every hour) keeps its own time. Core also keeps
  when it took each event, by its own clock: a host's clock may be wrong.
- **Its fields** take the [cells' rules](#cells) of a table: each one's
  value of its field's type, `null` empty. A `datetime` field stays unix
  seconds; only the event's own time is in milliseconds.
- **A type with no fields** is an event that only happened ("lid closed").

### Parts

The events come in parts, sent as they happen:

- The **first part** (`seq` 0) carries `title` if it has one. Any part may
  carry `types`, so a monitor can start sending a kind of event it had not
  sent before; a type comes in the part of its first event, or before it.
  A key comes once in a task: its fields never change.
- Every part may carry events. The sequence's **order** is the parts' `seq`
  order, then each part's own: a minion sends them in the order they
  happened.
- **A minion that has no room** for what it has not sent yet (it lost its
  connection for days) drops its oldest unsent events and says how many in
  its next part's `dropped`. How much it keeps is the factory's to say.
- **A monitor's done part** ends the sequence, after a Cancel too; it may
  carry the last events. Stopped or out of time, a monitor ends `ok`, as a
  tunnel does: that is how it ends, not a job cut short. The thing it
  watches gone or unreadable ends it failed, `err` saying so.

### What core keeps

A sequence can outgrow any task's data: a monitor runs for days. So core
keeps its **events apart from the task's data**, as it keeps
[listings](../minion-messages/tasks-and-results/#listings) apart:

- **Events do not count toward the task's 4 MiB data limit**: the sequence's
  metadata (`title`, `types`, `dropped` and `x`) counts toward the task's
  4 MiB as any data does, while the events themselves are bounded separately.
- **A task keeps 1,000,000 events** by default (core's
  `MINION_TASK_EVENTS_MAX`, 1 to 100,000,000). Past it, core drops the
  oldest, by their place in the sequence, and counts them: a monitor's latest events
  are the ones that matter. The view says how many were dropped, by core
  and by the minion (the parts' `dropped`, added up).
- **Events go with their task**: deleted when it is.
- **A monitor holds a place in the minion's [max
  tasks](../minion-messages/tasks-and-results/#max-tasks)**, as long as it
  runs: it is the minion's own work, unlike a tunnel's.

### Checked as it comes

As every result's data is ([What core does with a
result](#what-core-does-with-a-result)), with one difference: a monitor's
view must outlive one bad event.

- A **part** that does not fit the shape (not a map, a `types` that does
  not, a `title` past the first part) is kept, and the task flagged with the
  first problem; its data shows as raw JSON, as any result's.
- **Types**: up to 64 in a part, each key unique and of the pattern; each
  up to 64 fields, as a table's columns are checked. A key that comes again
  in a later part is refused, and the first stands: the sequence's problem
  names it.
- **An event** that is not `[time, type, …]`, whose time is not an integer
  0 or more, whose cells are more than its type's fields, or one of whose
  cells is not of its field's type is **kept, and marked**: the view shows
  it with its values as they came and the problem. The sequence's problem
  names the first, above the view; the rest of the sequence shows as ever.
- **An event whose type has not come** (its part came before the part that
  declares it: a late resend) is kept, and checked when the type comes.
  Until then the view shows it marked, waiting for its type; once the task
  has ended, its type never came.
- `title` up to 200 bytes, a type's `label` up to 120.
- A field type a later version adds shows its cells as text, and takes any
  plain value.

### View

The task's Data tab shows the sequence as one timeline, every type's
events together, read from core a page at a time, filtered by core, and
updated as events come:

- **Its title**, when it has one, with how many events it has (or match),
  and the dropped ones when there are: "12,034 events · 210 dropped by core
  · 5 by the minion".
- **The timeline**, the latest first, every event whole: its time (the
  app's date and time, to the millisecond: `2026.12.06 10:30:00.123`), its
  type's label, its problem when it is marked, and its fields one a line,
  label and value, wrapped, each shown as a table's cell of its type is
  (`80 %`, yes or no, `12.4 GB`): all its data at once, nothing to open.
  New events come in at the top as the task's parts come. A context menu copies an event: its time,
  type and values, tab-separated.
- **Filters**: a range of time (the app's date and time pickers) on the
  events' own time, and a search, in the query language of every list's
  search (case aside; in quotes, whole words), over each event's type's
  label and its cells as text (a `datetime` as RFC 3339).
- **No actions**: core takes nothing from events, as from a table's rows.

GraphQL gives a member of the task's operation:
`minionTaskEventSequence(taskId)`, its title, its types, how many events
it keeps and dropped, its problem, and `whole` (false when
parts of it never came); `minionTaskEvents(taskId, from, to, search,
sortDirection, first, after)`, a page of its events (50, at most
2000), the latest first (the oldest with `ASC`), each its `seq`
and `index` (its place in the sequence), `time`, `received`, `type`,
`cells` (the [JSON mapping](#as-json-for-the-web-app)) and `problem` when
it is marked, with `totalCount`. The view reads them again when the
task's parts or its state move. The toggle shows the parts' data as raw
JSON, without the events.

## media_stream

Live audio and video from the minion's host: the result of a command that
captures a screen, a webcam, a microphone or the host's sound, whatever the
factory's command does. What the tracks are, the factory decides; core
knows their kinds, codecs and time. The frames travel as
[`media`](../minion-messages/media/) items, never as data: the data says
only the tracks, on the task's first part.

```cddl
media-stream = {
  tracks: [+ track],     ; first part
  ? title: tstr,         ; what it is, shown above it: "Screen 1, mic"
  ? x: { * tstr => any },
}

track = {
  id: uint,              ; unique in the task: a media item's track
  kind: "audio" / "video",
  codec: "mjpeg" / "h264" / "vp8"           ; video
       / "pcm_s16le" / "opus",              ; audio
  ? label: tstr,         ; "Webcam", "Microphone"
  ? width: uint, ? height: uint, ? fps: uint,          ; video
  ? rate: uint, ? channels: uint,                      ; audio: Hz, 1 or 2
  ? x: { * tstr => any },
}
```

On the wire: `tracks` 1, `title` 2, `x` 3; a track's `id` 1, `kind` 2,
`codec` 3, `label` 4, `width` 5, `height` 6, `fps` 7, `rate` 8,
`channels` 9, `x` 10. `kind` and `codec` go by their numbers (the
[Registry](../minion-messages/wire-format/#registry)).

- **Codecs**: a minion in plain Go can send `mjpeg` (Go's JPEG encoder) and
  `pcm_s16le`; one that has an encoder, `h264`, `vp8` or `opus`. A
  `pcm_s16le` track says its `rate` (8000 to 192000 Hz) and `channels` (1
  or 2); an `opus` track's are 48000 Hz and 1 or 2 (1 when it says none);
  a video track may say its `width` and `height` as it starts (a frame may
  differ: a screen resized), and its `fps`.
- **One task, one stream**: a command that sends both sound and picture
  sends two tracks; a later part with `tracks` does not fit.

### Checked as it comes

As every result's data is: the first part has 1 to 8 tracks, ids unique,
each kind and codec one of the above (a codec of the other kind does not
fit), a video's size 8192 pixels a side at most, an audio track with no
size or frame rate and a video track with no rate or channels, `label`
and `title` up to 120 and 200 bytes. A data that does not fit opens no
stream: its frames are dropped. A frame of a track the stream does not
have is dropped and counted (as core's drops); one of a task with no
stream (not a media stream, or ended), dropped. Core does not decode
frames: a frame its codec cannot read shows as a gap.

### What core does

- **Live**: core passes each frame to the task's viewers over a WebSocket
  (`GET /api/v1/minion-tasks/{id}/media`, a member of the operation), as it
  comes. Core's text frames are JSON: the head first (`title`, `tracks`),
  then `stats` each second (frames and bytes taken, the frames dropped by
  the minion and by core, the bytes of the last second, and how late the
  newest frame came, `lagMs`, past the earliest the stream's clock
  allows), and `end` (how the task ended) last. Its binary frames are the
  tracks' frames: the track (4 bytes, big-endian), the time (8), a flags
  byte (1: key) and the payload. A viewer who joins, or falls 256 frames
  behind, gets each track from its next `key` frame on: never a backlog. A
  task with no stream to watch (its tracks not come yet) closes the socket
  with 4000.
- **The recording**: core keeps every frame it took, in the recordings
  bucket, by track and time, as a [desktop's](../tunnel-fronts/#recordings)
  is kept, whether or not anyone watches. When the task ends, core muxes
  the frames as Matroska and the [encoder](../../core-infrastructure/#guacenc--recording-videos-optional)
  makes one MP4 of it: the first video track as H.264, the audio tracks
  mixed as AAC, at a bit rate by their rate and channels (24 kb/s a
  channel at 16 kHz or under, 32 at 24 kHz, 64 above). Each frame keeps
  its time: where frames are missing (dropped, a link that stalled),
  silence fills theirs, so the sound after them does not come early. The task's
  Recordings tab lists it with who started the task and its tracks, and
  plays it and offers it as a download once it is one (before, it neither
  plays nor downloads): a picture as a video, sound alone as an audio file
  (`.m4a`) in a player made to go through it.
- **Cutting it**: an operator cuts a running stream's recording
  (`cutMediaRecording`, the Live tab's Cut): what it holds so far ends a
  recording of its own (its end `cut`), encoded as any, and the stream
  records on in the next, numbered after it, from that moment. Each
  recording's time starts at its first frame, a video track's at its
  first key frame.
- **The audio map**: of a recording with sound, the encoder makes a map
  as it encodes it (or the first time the player asks, for one encoded
  before): its peaks (a lowest and highest sample each 20 ms), a coarse
  spectrogram (4 columns a second, 48 bands from 80 Hz to 8 kHz), and its
  loud parts: the stretches louder than its noise there (10 dB over the
  quietest of the frames within 15 seconds, pauses under a second within
  one, under 0.3 s left out), each with its peak and level. Core keeps it
  beside the video, serves it (`GET /recordings/{id}/audio-map`) and
  deletes it with it. The player draws the whole recording from it (the
  spectrogram, the loud parts, what the waveform shows, where it plays: a
  click goes there), the waveform zoomed in, the loud parts marked: the
  next and the one before (N, P), skipping the quiet between them as it
  plays, the pace.
- **Retention**: the Storage page's retention cleanups take it as they
  take a desktop's. Without an encoder it stays as it was recorded.
- **A core that restarts** opens the stream again at its next frame, from
  the task's first part, and records it anew; the recording it had ends
  as a desktop's whose core stopped.
- **Its place**: the task holds a place in the minion's [max
  tasks](../minion-messages/tasks-and-results/#max-tasks) while it runs:
  the minion's own work.
- **Core adds `stop_idle`** (a duration, `1h` by default, `0s` never) to
  every command of the result: core stops the task once no viewer has
  watched that long (the recording goes on while it runs). And **`cap`**
  (bytes a second, 0 for none): past it, core drops a track's frames to
  its next key frame. Neither carries a `num`, so the minion never sees
  them, and a build schema that declares one is refused. A stream whose
  task ended another way (its session closed) ends once two minutes
  passed with no frame.

### View

The task's Live tab is a player while the task runs:

- **A card each track**, in the stream's order, headed by the track (its
  label, codec, size or rate), which turns it on or off: off, the card is
  that line alone and nothing of the track plays; a codec the browser
  cannot play is said so, and stays off.
- **The picture**: a video track's card holds its canvas, `mjpeg` frames
  drawn as they come, `h264` and `vp8` through the browser's WebCodecs
  (from a key frame, again when it falls behind); it goes full screen
  (its button, or a double-click), fit to the screen.
- **The sound**: an audio track's card shows its level now (with its
  peak, and whether it is silent or clips), and its last 10 seconds as a
  waveform over a spectrogram, whether or not it plays. It plays through
  Web Audio (`pcm_s16le` as it is, `opus` through WebCodecs), queued just
  ahead of now, so a burst from a link that polls plays at once rather
  than lagging (over a second queued, it starts again from the newest).
  The sound starts off (a browser plays none before a click): Sound on
  plays it, and the picture's now is then what is heard.
- **Above them**: the title, whether it is live, how late the newest frame
  is, the bytes a second, the frames dropped by the minion and by core,
  the recording core keeps now (its number, how long it has run) with Cut
  for an operator, and Sound on.
- **Once it ends**: the recording, in the Recordings tab, as a desktop's;
  a task opened after it ended opens on that tab.
- **No actions**: core takes nothing from the frames.

## switch_connection

Moves the minion to another of its build's connections: what a session's
**Switch to** runs ([Channel ↔ Core: Connections](../channel-core-connections/#connection-management)).

- **Core gives** `conn`, an `int`: the connection's place in the build's
  connections, from 1, as a [`hello`](../minion-messages/sessions/#connections)
  names it. The command's `conn` should have the [format](../field-types/#formats)
  `connection`: operators then pick the connection from a list of the
  session's (each its place, channel, kind and address) in the command
  form, and in the console type its place (`connect 2`; Tab lists them).
  Core keeps with the task what that connection was when it was queued (its
  place, channel and kind, and the settings the channel's
  [`summary`](../minion-connection/#the-schema) names), and the task list
  shows it beside the line: the place alone may name another connection
  later.
- **No result.** The task's output says how it went ("switched to connection
  2"), and it fails when the minion stays where it is ("connection 2 did not
  answer, staying on 1", "already on connection 2"). A minion that moved
  tells core with a `conn_update` over the new connection, which the session
  shows.
- A command may take more, each with a default: a `for`, say, a duration
  after which the minion moves back (`0s` staying).
- It goes as tasks go, within the minion's `get_tasks` allowance: a minion
  that takes no tasks takes no switch.

## edit_connection

Changes one of the minion's connections in place: its settings, its kind,
or its channel. What a session's connection's **Edit** runs.

- **Core gives** `conn`, an `int`: the connection's place in the minion's
  connections, from 1 (its own when its hello or a `connection_update` said
  them, else the build's), as for [`switch_connection`](#switch_connection);
  and `connection`, a [`structured`](../minion-build/#structured-values)
  value: the connection it becomes, whole. Both params should have the
  [format](../field-types/#formats) `connection`. `conn` is then picked
  from the session's connections, and `connection` is filled from the one
  it picks and
  edited as a connection's form; core checks it whole against its
  channel's fields and the factory's connection parameters.
- **The minion gets what changed** ([below](#the-patch)): core compares the
  checked connection, in its numbered form, with the one the session has at
  `conn` (the minion's own, else the build's) and sends only the
  difference. An edit that changes nothing is refused when it is queued
  ("connection 2: nothing changed").
- **The minion** applies it to the connection at that place, keeping the
  others and their order, and says its connections again, whole, with a
  [`connection_update`](../minion-messages/sessions/#refreshing-the-connections),
  which the session shows. A connection it is using goes on with the new
  settings from its next exchange; whether it can change the one under
  way, or moves first, is the factory's to decide and say.
- **No result.** The task's output says what changed ("connection 2: url
  changed"), and it fails when the minion cannot take it (a channel or a
  kind it was not built with: "this minion speaks no dns").
- It goes as tasks go, within the minion's `get_tasks` allowance.

### The patch

```cddl
connection-patch = {
  ? 1: tstr,            ; channel  ┐ both, or neither: with them, the
  ? 2: tstr,            ; kind     ┘ connection whole, in place of the old
  ? 4: uint,            ; version: the new one
  ? 5: { * uint => any / null },  ; params: those that changed, by num;
                        ;   null: gone
  ? 6: { * uint => any / null },  ; values: likewise
  ? 7: { ? 1: bool, ? 2: uint },  ; failover: the new settings, whole
  ? 8: uint,            ; max_message: the new one (0: the protocol's)
}
```

- **A change of channel or kind sends the connection whole**, `channel` and
  `kind` with the rest, as a [hello's](../minion-messages/sessions/#hello)
  connection: its params follow another schema, so a difference from the
  old ones means nothing. The minion replaces the old one with it.
- **Otherwise only what differs**: a param or value that changed, by its
  number, with its new value (in its type's CBOR form, as a task's args);
  one the new connection does not have, `null`; `version`,
  `failover` and `max_message` only when they change. The minion changes
  those and keeps the rest.
- **Defaults are filled in on both sides first**, so a param left out that
  has a default does not count as gone: `null` is for an optional one
  without a default, and for one that no longer applies
  ([`when`](../minion-connection/#fields-that-depend-on-another)).
- **Core's view of the old one can lag** (an edit queued before the last
  one's `connection_update` came): a patch touches only what the operator
  changed, so it does not undo an edit core had not heard of, and the
  minion's `connection_update` afterwards puts core's view right.

## add_connection

Gives the minion a connection it did not have: another endpoint of a
channel it speaks, or another channel. What a session's connections' **Add
connection** runs. It is [`edit_connection`](#edit_connection) without a
connection to change.

- **Core gives** `connection`, a [`structured`](../minion-build/#structured-values)
  value of the [format](../field-types/#formats) `connection`: the
  connection whole. The form shows it as a connection's form, empty, or
  filled from one of the session's connections as a start. Core checks it
  against its channel's fields and the factory's connection parameters, as
  a build's connection.
- **The minion gets it whole**, in its numbered form (a hello's
  [connection](../minion-messages/sessions/#hello)): there is nothing to
  compare it with, so no [patch](#the-patch).
- **The minion** puts it after its connections, the others keeping their
  places and order, and says its connections again, whole, with a
  [`connection_update`](../minion-messages/sessions/#refreshing-the-connections),
  which the session shows. It does not move to it:
  [`switch_connection`](#switch_connection) does, and failover may, as to
  any of its connections.
- **No result.** The task's output says what it added ("connection 3: ws,
  http reverse-persistent"), and it fails when the minion cannot take it (a
  channel or a kind it was not built with: "this minion speaks no dns"; no
  room for another, where the factory bounds them).
- A command may take more, each with a default: a `switch`, say, moving to
  the new connection once it is added.
- Whether a minion that restarts keeps it is the factory's to say, as for an
  edit; one that keeps it says it in its hello's `connections`.
- It goes as tasks go, within the minion's `get_tasks` allowance.

## remove_connection

Takes one of the minion's connections away: an endpoint no longer to be
used. What a session's connection's **Remove** runs. It names the
connection as [`switch_connection`](#switch_connection) does.

- **Core gives** `conn`, an `int` of the [format](../field-types/#formats)
  `connection`: the connection's place in the minion's connections, from 1
  (its own when its hello or a `connection_update` said them, else the
  build's).
- **Core refuses it when it is queued** for the connection in use
  ("connection 2 is in use: switch first"), the minion's only connection,
  and one a [target](../channel-core-connections/) names (a connection
  core dials: "remove its target first").
- **The minion** takes it out, the ones after it each moving up a place,
  and says its connections again, whole, with a
  [`connection_update`](../minion-messages/sessions/#refreshing-the-connections)
  whose `removed` says the place it took out. Core takes the list as any
  update and moves what it keeps with it: the names of the ones after it,
  and the place in use when it was after it, recording no move. A target
  names its build's connection, which a removal leaves as it is.
- **No result.** The task's output says what it removed ("connection 2: ws
  removed"), and it fails when the minion cannot ("connection 2 is in use";
  its only one; no connection 4).
- Whether a minion that restarts keeps the removal is the factory's to say,
  as for an edit.
- It goes as tasks go, within the minion's `get_tasks` allowance.

## tunnel

A tunnel through the minion's host ([Tunnels](../minion-messages/tunnels/)):
core puts the task's front in front of it, the operator's pick: `socks`
(core's SOCKS proxy, the default; `BIND` too where the command opens
`accept`), `http` (its HTTP proxy), `forward` (every connection a stream to
`host:to`), `terminal` (every connection a process on the minion's host,
raw on the port or in the web app), `vpn` ([VPN Front](../vpn-front/):
`logos-vpn` routing `routes` over core's own address, with no operational
port) or a desktop (`rdp`, `vnc`, `ssh` or `telnet`,
[Desktops](../tunnel-fronts/#desktops), where core has a guacd). For every
front except `vpn`, core opens an operational port when the task is queued.
The task runs until stopped, its streams going as tunnel items. No result:
the task's view is core's.

- **Core adds its own params** to every command of the action, beside the
  command's (the protocol's `CommandAction.Adds`): `front` (an enum),
  `port` (an `int`: 0 for any free one), `routes` (a `string_list`: a VPN's
  networks as CIDRs, required for `vpn`), `host` (a `string`: a name, which
  the minion resolves, or an address) and `to` (an `int`: the port; none on
  a desktop for its protocol's default), `credential` (a desktop's login: a
  `PLAINTEXT` password or, for SSH, a `KEY`), and `cap` (bytes a second each
  way, 0 for none); where the command opens them, `path` (a forward to a
  unix socket or a named pipe, instead of `host` and `to`), `source` (the
  address of the minion's host its TCP streams go from) and `tls` (TLS to a
  forward's destination); where it opens `process`, the terminal front's
  `program`, `args` and `rows`/`cols`
  ([Terminal](../minion-messages/tunnels/#terminal)). They carry no `num`, so the minion never sees them, and
  a build schema that declares one is refused. Each stream's tunnel item
  names where it goes.
- **Each applies by the front** (its [`when`](../field-types/#the-field-description)):
  `port` with every front except `vpn`, `routes` with `vpn` alone, `host`
  and `to` with `forward` and the desktops, `path` and `tls` with `forward`
  alone, `credential` with the desktops alone, `source` with every front
  except `terminal`, and `program`, `args`, `rows` and `cols` with
  `terminal` alone. The form shows only those of the front picked; one given
  with another front is refused (`host: only when front is forward, rdp,
  vnc, ssh or telnet`), and takes
  no default. `source`, `rows`, `cols`, `stop_idle` and `cap` are
  `advanced`: under the form's More options.
- Its command's own params, each with a default, are the minion's
  (`timeout`, `max_streams`, say; a param may apply by core's `front` too:
  a connect `timeout` means nothing to a terminal), and it says what its minion opens (`opens`:
  `tcp`, `udp`, `unix`, `pipe`, `source`, `tls`, `process`, `accept`,
  `icmp`; none said, `tcp` alone; a target narrows it): core opens nothing
  else through it.
- Its task holds no place in the minion's max tasks. Core adds `stop_idle`
  too (a duration, `1h` by default): core stops the task once no stream has
  been open that long
  ([Stop when idle](../minion-messages/tunnels/#the-tunnel-commands)).

## reverse_tunnel

A tunnel the other way ([Tunnels](../minion-messages/tunnels/#reverse-tunnel)),
as `ssh -R` does: the minion listens on its host at `bind` (a `string`: an
address of its host, `0.0.0.0` for all of them, or a name it resolves) and
`listen` (an `int`: a port, 0 for any free one), and opens each connection
that comes there as a stream. With `udp` (a `bool`, the param of a command
that opens `udp` alone), it listens for datagrams instead: a stream for each
address they come from. Core connects each stream to `host` and `to`
from its own network, sending a UDP one's datagrams on: a reverse port
forward, its one front, which no param names. No operational port, no
result.

- **`host` and `to` (both required), `stop_idle` (never by default) and
  `cap` are core's alone**, added to every command of the action. They carry no `num`, so a task never takes them to
  the minion: it never learns where core sends its connections. Core checks
  them as a destination, and `bind` and `listen` as an address to listen
  at, when it queues the task.
- The command may require `bind`, `listen` and, if it opens `udp`, `udp`
  (the action's own: `udp` is required of a command that opens `udp` and
  refused in one that does not); its other params
  need defaults (`timeout`, `max_streams`). Its task holds no place in the
  minion's max tasks.

## delegate

The minion serves the bind kinds its command's `serves` names for other
minions while its task runs ([Delegation](../minion-messages/delegation/)):
core sends it the calls and opens of the targets that name its session as
their delegate, and it calls or dials each target as the channel would. No
result: the task's view is core's (what it serves, what it carried, the
connections through it).

- **Core starts one itself** when a target that names the session needs it
  and none runs: the first command serving the target's kind, its params
  their defaults (so every param of the command has one), issued by no
  user. An operator may start one too.
- **Core adds `stop_idle`** (a duration, `1h` by default, never sent to the
  minion): core stops the task once nothing has gone through it that long.
- Its task holds no place in the minion's max tasks.

## reverse_delegate

The minion serves the reverse kinds its command's `serves` names while its
task runs: it listens as the command's own params say (a transport's
server side is its channel's business, never in a connection schema), and
carries the requests and connections minions bring. An operator starts it,
so its params need no defaults. Core adds `stop_idle` (never by default). No
result; no place in the minion's max tasks.

## Changing the vocabulary

**For now, nothing stays for compatibility.** While Logos is before 1.0
(the maintainers' decision), a result, an action, or one of
their keys or params is renamed or removed without an alias, and every
repository it touches (the protocol, core, the factories and their minions)
moves to the change in the same release round; a build made before it is
built again ([No backward compatibility, for
now](../../contributing/changing-the-protocol/#no-backward-compatibility-for-now)).

**Later, the rule is this one.** A result only grows: a later version may
add optional keys to its `data` or its entries, never remove one, change
its meaning, or make it required. Core ignores keys it does not know, so a
minion newer than core still fits. An action may only gain params core adds
itself (the protocol's `CommandAction.Adds`: core puts them beside every
command's own, and a factory declares none of them), so factories built
before stay valid. A change that cannot be made that way is a new name
(`dir_listing_v2`), and the old one stays for the minions already built.

## Design notes

- **A connection added goes last.** Every place a minion and core share
  (a hello's `conn`, a `conn_update`, a switch's `conn`, the session's
  record of moves) stays the connection it was, and failover tries the new
  one after the ones it had: the order changes only when the operator
  edits it, not as a side effect of adding one.
- **A removal moves the places after it, and says so.** A minion's
  connections are a list without gaps, in the order failover tries them,
  so the ones after a removed one move up. The `connection_update` that
  follows says which place went (`removed`): a minion knows few of its
  connections' names, so core, which keeps them by place, could not tell
  otherwise which went, and would shift the names onto the wrong
  connections. Knowing it, core moves the names and the place in use with
  the list, the same connection kept rather than a move recorded. The one
  in use, and the last, cannot go: a minion is never left without a
  connection it is using.

- **Why core's vocabulary, not each factory's own shapes.** A generic table
  cannot know that a row is a folder to open, a process to kill, or an image
  to show, and every factory's `ls` would look different. A result is a
  shared contract: one shape, one view, the same for every factory, and
  core can act on it because it knows what it is. So where core acts on the
  data, or takes it elsewhere (the file browser, Kill, the screenshots), the
  data gets a result of its own.
- **Why one generic result all the same.** Much of what factories return
  core only shows: a query's rows, a host's settings, accounts found. Each
  its own result would be a protocol release for a view no different from
  the last, and without one it showed as raw JSON. `table` is that view
  once, for every factory: one shape (columns and rows) whose content is
  the factory's. Its rows offer no actions, so it never stands in for a
  result core would act on.
- **Why a table's columns come with its data.** What a table holds is often
  known only as it runs: a query's columns are the query's, a registry
  key's values its own. Columns declared by the command could not say them;
  the data's first part can, the way a listing's first piece names its
  directory. Core needs nothing of them before: the view only shows them.
- **Why rows are arrays.** A row as a map repeats every key in every row;
  in an array the columns name the cells once. On a link that carries a
  few hundred bytes a call, that is half the table.
- **Why the field types.** A column's values are what a form's fields hold
  (sizes, durations, times), and the web app already reads and shows those
  types; one set means a `bytes` column reads as a `bytes` field does, and
  a factory learns one list.
- **Why a `url` cell is text.** A table's values are the host's, which an
  operator does not control: a link could lead their browser to any address,
  telling it who is looking. Shown as text, it is copied deliberately.
- **Why a media stream is a result of core's.** Core plays it live,
  records it and converts it, so it must know the tracks and codecs; a
  factory's own shape would show nothing. The frames are not data: data
  is checked, kept and joined, and a minute of video is past a task's 4
  MiB.
- **Why record always.** A live picture is gone once watched: what a
  webcam saw at three in the morning matters the next day. A desktop is
  recorded whatever an operator does, and so is a stream.
- **Why core stops it when no one watches.** A stream costs the host its
  CPU and the link its bandwidth; one forgotten in a tab would run for
  days. An hour without a viewer stops it, as a tunnel no stream uses.
- **Why an event sequence beside the table.** A monitor's data is no table:
  its events are of several kinds, each with its own fields (a battery's
  level and its charger's plugging), mixed in the order they happened, and
  they keep coming for as long as it runs. A table a kind would lose the
  order between them; a table of every kind's fields would be mostly empty
  cells. So a sequence is types, each a table's columns, and events, each a
  row of one type with its time: what a table already says, plus when and
  which kind.
- **Why the types come with the data, any part.** As a table's columns do:
  what a monitor watches is often known only as it runs (the devices
  plugged in, the sensors a host has). A later part may add one, so a
  monitor can start sending a new kind of event mid-run; a key comes once,
  so an event's fields never change under it.
- **Why events are kept apart from the task's data.** A monitor runs for
  days: its events would fill the task's 4 MiB and stop it, which is what
  the budget is for in a task that only answers. Listings were kept apart
  for the same reason. Kept a record each, they are read a page at a time
  and filtered by time without reading the whole sequence, and a bound of their own (the oldest dropped) keeps a monitor
  running as long as it is wanted.
- **Why drop the oldest.** A monitor is watched for what it says now: a
  bound that stopped it, or refused its new events, would keep the start
  and lose the present.
- **Why the minion's time, and core's too.** An event can wait hours for
  its minion's next message: only the minion knows when it happened. A
  host's clock can be wrong, so core keeps when it took each event as well
  (`received`, beside `time`).
- **Why milliseconds.** Events can come close together (a device plugged in
  and its driver loaded); a second is too coarse to order them by time. A
  `datetime` field stays in seconds, as it is everywhere else.
- **Why a bad event is kept and marked, not the sequence shown raw.** A
  table is read once; a monitor's view is watched for days, and one event
  of a wrong type (a factory's bug in a rare branch) must not hide the
  thousands around it. Kept and marked, it is still there, with the
  problem, for the factory's author.
- **Why a monitor holds a place in max tasks.** The limit is how much work
  an operator lets a minion do at once; a monitor is the minion's own work
  for as long as it runs. A tunnel's work is carrying streams others open,
  and is bounded by them.
- **Why a result and an action, not one name.** They were one (a
  "handler") until they parted ways: what a command's data is, and what
  core may run it for, are two promises, one about its output and one about
  its inputs. A `find` keeps the file browser without being offered for
  List directory; a `download` can be in a file's menu with no view of its
  own.
- **Why refuse a name core does not know.** Accepting it and showing raw
  data would hide a typo until an operator wonders why a listing is JSON.
  Refusing it names the problem when the factory starts. The cost is a
  factory built against a newer protocol than its core: refused, with the
  reason, until core is updated.
- **Why keep a part that does not fit.** Refusing it would make the minion
  resend it forever, or drop it and leave a hole in the listing. Keeping it
  and flagging the task keeps what came, shows it as JSON, and tells the
  operator, and through them the factory's author, what is wrong.
- **Why data stays CBOR.** Converting `data` to JSON on arrival loses what
  CBOR has and JSON does not: byte strings and integers beyond ±2^53. Kept as
  CBOR, data can be checked strictly against a result's types and downloaded
  back (`application/cbor-seq`) without loss.
- **Why `sep` and `parent` from the minion.** Paths are the host's. Core
  cannot tell a Windows path from a Unix one with a backslash in a name, nor
  where a root ends on a share, so the minion says how its paths join and
  where up leads.
- **Why a screenshot is not a `file_download`.** A download's `path` is a
  file on the host, and the file browser takes it as one; a screenshot is on
  no file system. It also has what a file has not (its size in pixels, its
  screen), and opens as a picture. So it is a result of its own that moves
  as a download does: the same chunks, bucket and checks.
- **Why a process list is a result of core's.** A `table` of processes
  could not offer Kill on a row, nor know which row is the minion: core
  knows both of a `process_list`.
- **Why `kill_process` takes the start time.** The list was read some time
  before Kill, and a pid comes back once its process ends: Windows hands
  them out again soon. A pid and a start time name one process, so the
  minion ends the one listed, or none.
- **Why core pages and orders the list.** A server runs thousands of
  processes: the view reads a page at a time, as every table of the web app
  does, and core searches, sorts and builds the tree over the whole list.
- **Why CPU time, not a percent.** A percent is a rate: two readings, some
  time apart. A list is one reading, and the CPU time used is what it holds.
  A factory that samples may give a percent under `x`.
- **Why core marks the minion's process.** Its hello says its pid: data
  that said it too could only disagree.
- **Why the hello's integrity numbers.** The same levels, with the same
  meaning: one set in the Registry.
- **Why `sep`.** A process's folder, for List its folder, is its path up to
  its last separator, which only the host's `sep` says, as for `volumes`.
- **Why the picture is a kept file, not `data`.** A screen's PNG runs to
  megabytes: past one message, and past a task's 4 MiB of output and data.
  Kept, it has what a download has: chunks that resume, its type read from
  its bytes, a preview, ranges and a download.
- **Why screenshots carry a thumbnail.** A gallery of full-resolution
  screenshots would transfer megabytes per tile; serving a small thumbnail
  (`?thumb=1`) keeps operation-wide screenshot views fast.
- **Why the minion keeps `max_rate`.** Core paces no file it receives from
  a minion that starts its own exchanges: the minion sends a chunk and core
  acks it, and an ack held back only makes the minion send the same chunk
  again. Kept by core, a cap would put more on the wire, not less. Kept by
  the minion, a wait between chunks is all it is, and core changes no rule:
  a slow transfer is no stalled one. A `bind-call` page is the other way
  round: it sends a chunk only for an ack, so there core keeps the cap.
- **Why every command of the action declares it.** An action's params are
  one rule: the command takes them all. A param only some commands take
  would be a second rule, for one param. Before 1.0 nothing stays for
  compatibility ([Changing the vocabulary](#changing-the-vocabulary)), and
  the default is what lets core run the action with the path alone.
- **Why streams also take `max_rate`.** A stream's far end (the downloader or
  uploader) sets a lower bound when it is slow, but a fast client can still
  saturate a minion's link or a scarce network. Giving `stream_file` and
  `upload_stream` the same `max_rate` param caps the minion's side uniformly
  across all four file transfer actions.
