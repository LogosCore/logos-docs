---
title: "File Browser"
---

Core remembers what its minions have seen of each machine's file system, and
shows it as a **file browser**: one per machine, opened from a session, with
the files' actions a click away. Nothing is asked of a minion for it: the
snapshot is made from the tasks' results ([Task Results and
Actions](../task-results-and-actions/)) as they end.

```mermaid
flowchart LR
    LS["listings (ls, any command's), as they come"] --> S[(Snapshot of a machine)]
    RM[rm: delete_path] --> S
    DL[download, stream_download] --> S
    UP[upload, stream_upload] --> S
    VO[volumes: list_volumes] --> S
    S --> FB[File Browser tab]
    FB -- "Refresh, Download, Stream, Upload here, Delete" --> T[Tasks of a session of the machine]
    T --> S
```

## A machine's snapshot

A snapshot belongs to a **machine of an operation**: its key is the
operation and the sessions' [`machine_id`](../minion-messages/sessions/#machine-identity).
Every session of the machine feeds it, and it outlives them: it stays when
sessions close or are archived, and goes with the operation.

- A session whose `machine_id` is missing (a minion built before it was asked
  for) or `ephemeral:` (new with each process) has no machine to share: its
  snapshot is its own, keyed by the session.
- Two machines that share an id (clones that kept it) share a snapshot; the
  browser shows the sessions that fed it, with their hosts.

### Entries

An entry is a path the machine was seen to have, as the host writes it (its
listing's `sep`). Its parent and name, then what was last known of it:

| | |
|---|---|
| `type`, `size`, `modified`, `mode`, `owner`, `group`, `target`, `hidden` | as the last [listing](../minion-messages/tasks-and-results/#listings)'s entry for it said, or the last upload |
| `seen_at`, `seen_by` | when, and by which task and session, it was last seen or changed |
| `known` | false for a folder known only as one on the way to another entry (a download's file's folders, say): nothing was said of it yet |
| `gone_at`, `gone_by` | it was deleted (`rm`), or a later listing of its folder no longer had it; null while it is there |
| `downloaded` | the files core keeps of it ([`file_download`](../task-results-and-actions/#file_download)): each one's id, size, SHA-256 and when |
| `uploaded` | what an operator put there ([`file_upload`](../task-results-and-actions/#file_upload)): size, SHA-256, when, by whom |
| `volume` | a volume's files are here (a drive's root, a mount point), as the newest [`volumes`](../task-results-and-actions/#volumes) task said: its kind, device, label, file system, size and free space, and when and by which task and session it was listed; null once a later one no longer had it |

A **folder** also says when its children were last listed (`listed_at`, by
which session and host user): a folder never listed holds only what other
tasks put in it, and says so. One a task could not read says why
(`list_err`, permission denied), when and by whom, until a listing of it.

On a Windows host (a `\` listing), paths compare without case: `C:\Users` and
`c:\users` are one entry.

### What feeds it

Core changes the snapshot from every task, whatever started it: the
console, a typed line, the browser itself. Listings as they come, any
command's; the rest as each task ends, done.

| What a task sends | The snapshot |
|---|---|
| A [listing](../minion-messages/tasks-and-results/#listings) (an `ls`'s, a walk's: any command's), as its pieces come | The folder's children become the listing's: entries it has are seen, and once the whole listing is in, those it no longer has are gone (a partial one marks nothing gone). The folder, and its parents up to the root, are entries too. A folder not read (`err`) says so. |
| `delete_path` (an `rm`) | The entry is gone; a folder, with everything under it. |
| `file_download`, `file_stream` | The file is seen (its size), and `downloaded` gets the kept file: a download's, or a stream's [copy](../minion-messages/file-transfers/#cores-copy-of-a-stream), kept whole as it passed. A stream core kept no copy of (over the size limit, or not passed through whole) goes to `streamed` instead, its SHA-256 only. |
| `file_upload` | The file is seen, with the size the minion wrote, and `uploaded` gets it. |
| `volumes` (a `list_volumes`) | Each volume's path is a folder holding its `volume` (a Windows drive one of the machine's roots, with its parents up to the root on Linux); a volume a newer list no longer has loses it, and a list older than the newest the machine holds changes nothing (it would bring a drive back). None at all changes nothing either. |

**Newer wins.** Results come out of order (a slow listing ending after a
delete it raced): each change is stamped (a listing with when core took its
first piece, any other with its task's end), and an entry takes a change
only newer than the one it holds. A listing replaces only what it is newer
than.

**The latest listing wins**, whoever's: two sessions as different host users
see different files, and a folder shows the one listed last, saying by whom.

Nothing of a file's content is in the snapshot: what core keeps of a file is
a download's, in the [minion files bucket](../minion-messages/file-transfers/).

## The browser

A session's context menu (a right click in the Sessions table) has **File
Browser**: a work pane tab, beside the session's console tabs, of the
snapshot of the session's machine.

- **Its header**: the session its actions run through (**Act as**), the
  machine's search, **Export / Sync** ([below](#exporting-and-syncing-downloaded-files)),
  **Show deleted**, and **Auto-list**: with it on,
  entering a folder never listed lists it (its `list_dir`, once while the
  tab shows it), and entering the machine's roots while none holds a
  volume lists its volumes (its [`list_volumes`](../task-results-and-actions/#list_volumes),
  the same way). Off by default.
- **Its path** as crumbs (from the machine's roots), and a folder tree beside
  the table: folders open as they are expanded, from core; opening a folder
  opens the tree on the way to it.
- **The folder's entries**, folders first: name (with the type's icon, a
  link's target), size, modified, mode, owner, the marks below. Paged and
  sorted by core, filtered by a search, as every table: a folder of 100 000
  entries reads as one of 100.
- **Freshness**: "listed 3 h ago by #46 (root)", or "never listed: only what
  other tasks put here", on every folder; at the roots, "volumes listed 3 h
  ago by #46 (root)", or "volumes never listed".
- **Volumes**: a volume's path (a drive, a mount point) shows its kind's icon
  (fixed, removable, optical, network, RAM), its label and space beside its
  name ("System · 35 GB free of 79 GB", "No media"), and the rest on hover;
  in the tree too.
- **Listed or not**: a folder listed shows amber, in the table and the tree;
  one never listed (known only as the way to another entry) grey and dashed;
  one a task could not read, a red lock, its line saying why.
- **Marks**: downloaded (opens the kept file's view), streamed (a stream
  core kept no copy of: nothing opens, and its name stays dim, as core does
  not have the file),
  uploaded (when, its SHA-256), deleted (struck through, with when and how).
  **Show deleted** hides them; it is on.
- **In flight**: a task of the acting session on a path, whatever started it,
  shows on its row as it goes ("listing…", "deleting…", "downloading…"), and
  the folder's line says so of the folder (Refresh spins) and of uploads on
  their way into it.

The tab keeps, in the operator's browser as the tabs are, the folder it
shows, the sort, Show deleted, Auto-list and the tree's open
folders; closing it forgets them. The divider between the tree and the
folder is the operator's, kept in core with their sessions layout
(`filesSplit`, as the console's `consoleSplit`): every file browser opens
with it where they left it.

### Its actions

The same as a listing's (see [dir_listing's view](../task-results-and-actions/#view)),
run as tasks of a session of the machine: **Refresh** (the folder's
`list_dir`, with the command picked for the session in its console; at the
machine's roots, its `list_volumes`),
**Upload here** and **Walk from here** (the folder), and in an entry's menu
**Open**, **List directory**, **Walk from here** (a folder and those under
it, [`walk_dir`](../task-results-and-actions/#walk_dir)), **Download**,
**Stream**, **Upload here…**, **Delete…**, **Open downloaded file** and, on a
folder, **Download collected files (.zip)** ([below](#exporting-and-syncing-downloaded-files)), each
a submenu when the session has several commands for it. A queued task says so, with a link to the session's
console; the snapshot changes when it ends.

They go through **the tab's session**. **Act as**, in the tab's header,
picks another of the machine's sessions (each with its host user: a root
session lists what a user's cannot): the tab becomes that session's file
browser, with its number and mark, at the same folder; into the session's
own file browser tab when one is open. A closed session runs nothing: the
snapshot stays readable, and the picker offers the machine's open ones.

A task's listing view ([`dir_listing`](../task-results-and-actions/#dir_listing))
has **Open in File Browser**: the machine's browser, at that folder.

### Search

**Search the machine**, in the tab's header: every entry the snapshot has, by
name (a part of it, any case) or by a glob (`*.kdbx`, `id_rsa*`), over all its
folders, with the deleted ones when Show deleted is on; two characters at
least. Results are paths, paged by core; a folder opens, another entry opens
its folder at it.

## Exporting and syncing downloaded files

Core exports host downloads and serves them together with the machine's
screenshots and recordings over read-only WebDAV. Everything comes from what
core already holds; nothing is asked of a minion for it.

### What is in the tree

- **Host downloads.** Entries without a complete kept file (listed-only
  paths, uploads, or streams core kept no copy of) do not appear; complete
  downloaded files and the folders on the way to them do. Their paths follow
  the host's folder hierarchy. The `.zip` exports contain these downloads
  alone, without the virtual media folders below.
- **Newest download.** When an entry was downloaded more than once, core
  serves its newest complete download, with the entry's `modified` timestamp
  when known (else when the download completed) and `ETag` set to its
  SHA-256.
- **Deleted entries stay.** An entry marked gone (`gone_at` set after it was
  downloaded) stays in the archive and WebDAV tree as long as core holds its
  file.
- **`logos-screenshots/`.** Every complete screenshot of the machine, named
  `<file-id>-<original-name>`, with its content type, completion time and
  SHA-256 `ETag`. Incomplete transfers do not appear. A screenshot deleted
  from its task or Media view disappears from this folder too.
- **`logos-recordings/`.** Every ended recording whose bytes core still
  holds, named with its front, task, number and recording ID. Active, failed
  and retention-cleaned recordings do not appear. A converted recording is
  its MP4; before conversion it is the original `.guac`, `.cast` or `.mkv`.
- **Reserved names.** `logos-screenshots` and `logos-recordings` are virtual
  folders, kept separate from host paths. The operation-wide tree places
  them under each machine's folder.
- **Cross-platform paths.** Host paths map to relative `/` paths safe on
  Unix, macOS and Windows destinations:

| Host path | Path in archive and WebDAV |
|---|---|
| `/etc/ssh/sshd_config` | `etc/ssh/sshd_config` |
| `C:\Users\alice\loot.kdbx` | `C/Users/alice/loot.kdbx` |
| `\\filesrv\share\policies.xml` | `UNC/filesrv/share/policies.xml` |

### From the browser

- **Download collected files (.zip)**, in a folder's context menu (in the
  table and the folder tree), downloads a `.zip` of all kept downloads under
  that folder, with paths relative to that folder.
- **Export / Sync**, in the tab's header, downloads the current folder's or
  the whole machine's kept downloads as `.zip`, and gives the `https://` and
  `webdavs://` WebDAV URLs and `rclone` commands for mirroring the machine or
  the operation to external storage.

### HTTP and WebDAV

Available to any member of the operation (viewers included), with a browser
session, a local account's username and password (on WebDAV when local login is
enabled), or a personal API key (`lgs_…`, read-only keys included; closed to
`lga_…` agent keys):

| Route | What |
|---|---|
| `GET /api/v1/sessions/{id}/file-browser/export.zip` | Streams a `.zip` of the session's machine's kept downloads (`?path=<folder>` narrows to that folder and below; `HEAD` probes availability; `404` when no kept download matches). |
| `/api/v1/operations/{operation_id}/machines/{machine_id}/dav/` | Read-only WebDAV root for one machine, addressed by its snapshot key rather than any one session. Use `session:<session_id>` as the key where no lasting `machine_id` exists. |
| `/api/v1/sessions/{id}/dav/` | Legacy alias for the session's machine's WebDAV root (stays reachable after the session closes). |
| `/api/v1/operations/{id}/dav/` | Read-only WebDAV root for the operation: one top-level folder per machine holding kept downloads and the virtual media folders (`<source>_<value>`, or `session_<id>` where a session has no lasting `machine_id`). |

The WebDAV routes answer `OPTIONS`, `PROPFIND`, `GET` and `HEAD`; write
methods answer `405`. Opening a WebDAV folder URL in a signed-in browser
renders an HTML directory index. Besides `Authorization: Bearer lgs_…`, the WebDAV
routes accept HTTP `Basic` authentication with either a local user's username
and password (when local password login is enabled, under `/login`'s failed-login
rate limit) or any username and a personal `lgs_…` API key as the password, so
`rclone` and OS WebDAV clients (`webdavs://` in Dolphin, Finder, Explorer) work
without custom headers:

```bash
rclone copy \
  --webdav-url "https://<core>/api/v1/operations/<operation-id>/machines/<machine-id>/dav/" \
  --webdav-user "logos" \
  --webdav-pass "$(rclone obscure 'lgs_...')" \
  :webdav: ./collected-files
```

## API

GraphQL, for any member of the operation (actions
take an operator, as tasks do). Each is asked for by a session, and answers
for its machine:

| | |
|---|---|
| `fileBrowser(sessionId)` | The session's machine: its key, and the operation's sessions with its `machine_id`, newest first (number, host, user, open or closed, last seen). |
| `fileBrowserEntries(sessionId, path, after, first, search, sortBy, sortDirection, showDeleted, foldersOnly)` | A folder's entries (`path` null: the machine's roots), folders first, by `name`, `size` or `modified`, a page at a time (200; 500 at most; `pageInfo.endCursor` is the cursor), with the folder's own entry (its freshness). `foldersOnly` is the tree's. |
| `fileBrowserSearch(sessionId, query, after, first, showDeleted)` | Entries anywhere on the machine, by name or glob, by path. |
| `fileBrowserChanged(sessionId)` | A subscription: each folder of the machine that changed, as tasks end. |

Actions are [`queueMinionTask`](../minion-messages/) with the action's
command and params, as from a listing.

## Design notes

- **Why from results, not a minion's own crawl.** Every listing an operator
  makes already says what a folder holds; keeping it costs nothing on the
  host and says nothing new on the wire. A recursive crawl is one more
  command that sends listings.
- **Why listings apart from a task's data.** As data, a listing was one
  folder a task, within its 4 MiB, taken when the task ended: a walk over
  thousands of folders fit none of it. Apart, any command sends any number,
  of any size, taken as they come; an `ls`'s own view is made from its
  first.
- **Why a machine, not a session.** Sessions come and go (restarts,
  persisted sessions replaced, a second minion on the same host); the files
  are the machine's. `machine_id` was asked for this.
- **Why the latest listing wins.** A view per host user is truer to what each
  can see, but most hosts are one or two users, and an operator usually
  wants what was seen last. The folder says who listed it.
- **Why pull over WebDAV, not push from core.** Outbound `rsync` or
  external-storage connectors inside core would make core hold third-party
  storage credentials and open outbound connections from its network.
  Read-only WebDAV lets `rclone` pull incrementally over core's existing
  HTTPS port and personal API keys to any external storage backend.
- **Why deleted entries stay in exports and WebDAV.** An operator often
  downloads a file and deletes it from the host afterward; dropping `gone_at`
  entries from WebDAV would make `rclone sync` delete collected files on the
  destination.
