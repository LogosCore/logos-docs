---
title: "Registry Browser"
---

:::caution[Draft]
An agreed design, not built yet.
:::

Core remembers what its minions have seen and changed of each Windows machine's
registry, and shows it as a **registry browser**: one per machine, opened from
a Windows session, with key and value actions a click away. Nothing is polled
in the background for it: the snapshot is made from the tasks' results ([Task
Results and Actions](../task-results-and-actions/)) as they run and end.

```mermaid
flowchart LR
    RG["registry listings (reg, any command's), as they come"] --> S[(Registry snapshot of a machine)]
    RU["reg_users: list_reg_users"] --> S
    MK[create_reg_key] --> S
    DK[delete_reg_key] --> S
    SV[set_reg_value] --> S
    DV[delete_reg_value] --> S
    S --> RB[Registry Browser tab]
    RB -- "Refresh, Walk, Search on host, New key, Set value, Delete" --> T[Tasks of a session of the machine]
    T --> S
```

## A machine's snapshot

A registry snapshot belongs to a **Windows machine of an operation**: its key
is the operation and the sessions'
[`machine_id`](../minion-messages/sessions/#machine-identity). Every Windows
session of the machine feeds it, and it outlives them: it stays when sessions
close or are archived, and goes with the operation.

- A session whose `machine_id` is missing or `ephemeral:` has no machine to
  share: its snapshot is its own, keyed by the session.
- Paths use `\` and start with one of the five standard hives, normalized to
  its short name: `HKCR` (`HKEY_CLASSES_ROOT`), `HKCU` (`HKEY_CURRENT_USER`),
  `HKLM` (`HKEY_LOCAL_MACHINE`), `HKU` (`HKEY_USERS`) and `HKCC`
  (`HKEY_CURRENT_CONFIG`). Key paths and value names compare **without case**
  (`HKLM\SOFTWARE\Microsoft` and `hklm\software\microsoft` are one key, and
  `ImagePath` and `imagepath` on it are one value), keeping the spelling last
  seen.
- Minions open keys in the host's native 64-bit view (`KEY_WOW64_64KEY` on
  64-bit Windows), where 32-bit keys live under `WOW6432Node` in the same tree.

### `HKCU` per host user

`HKLM`, `HKU`, `HKCR` and `HKCC` are shared across the machine. `HKCU` is a
per-user hive (`HKEY_USERS\<SID>` when loaded, or `<ProfileImagePath>\NTUSER.DAT`
on disk when offline): a `NT AUTHORITY\SYSTEM` session and a `CORP\alice`
session on the same host have different `HKCU` trees, and a privileged session
(`SYSTEM` or an elevated administrator) can read and edit **any** user's `HKCU`
tree on the machine without having a separate session as that user.

Core separates **whose `HKCU` hive** an entry belongs to from **which session
and identity ran the task**:

- **Discovery (`reg_users`).** A
  [`list_reg_users`](../task-results-and-actions/#list_reg_users) task reports
  every user profile on the host (`sid`, `user`, `profile_path`, `loaded` —
  read from `ProfileList` and `HKEY_USERS`), creating or updating an `HKCU`
  scope for each user on the machine before any key of theirs is listed.
- **On registry listings (`reg`).** A [registry
  listing](../minion-messages/tasks-and-results/#registry-listings) under `HKCU`
  carries `sid` (`"S-1-5-21-…-1104"`, `"S-1-5-18"`) and `user`
  (`"CORP\\alice"`) of the **target user hive** that was opened (which differs
  from the session's own user when a privileged session passes the `user` param
  to inspect another user's `HKCU`).
- **Scope resolution and merging.** Core keys an `HKCU` scope by `sid` when
  known (`sid:S-1-5-21-…`), and otherwise by case-folded account name
  (`user:corp\alice`; `"user:unknown"` when neither is known).
  - For a `reg` piece (or `reg_key` data), core resolves the scope from the
    piece's `sid` and `user`; only when both are absent does it fall back to the
    task's `user` arg (if non-empty) or else the task's effective host user
    (`MinionTask.as.user` under an [`identity`](../minion-messages/identity/),
    else `hello.user`).
  - For write and delete actions (`create_reg_key`, `delete_reg_key`,
    `set_reg_value`, `delete_reg_value`) under `HKCU`, core resolves the scope
    from the task's `user` arg when non-empty (matching an existing scope on the
    machine by `sid`, `DOMAIN\user`, or bare `user` when unambiguous, or
    creating one), falling back to the task's effective host user only when
    `user` is `""`.
  - Whenever `reg_users` or a `reg` piece reports both `sid` and `user`, core
    links them on the machine and merges any earlier `user:<name>` scope into
    `sid:<SID>` so earlier entries and new ones share one tree.
- **Provenance stays the actor's.** `listed_by`, `seen_by`, `written_by` and
  `gone_by` always name the task and session (with its acting user) that
  performed the operation — so `HKCU · CORP\alice` shows
  `"listed 2 m ago by #15 (NT AUTHORITY\SYSTEM)"` when `SYSTEM` listed Alice's
  hive.

### Keys and values

Unlike a file system, a registry key holds two namespaces at once: a key
`HKLM\SOFTWARE\Example` can have both a subkey named `Config` and a value named
`Config`, as well as an unnamed `(Default)` value (`name` `""`). Core keeps
keys and values as separate entries.

A **key** is a path from a hive root (`HKLM`, `HKLM\SYSTEM\CurrentControlSet`,
`HKCU\Software\Microsoft`), within its user scope when under `HKCU`:

| | |
|---|---|
| `modified` | the key's last write time on the host, when a listing reported it |
| `seen_at`, `seen_by` | when, and by which task and session, it was last seen or created |
| `known` | `false` for a key known only on the way to a deeper key (an unvisited parent of a walked or edited key): nothing was said of it yet |
| `listed_at`, `listed_by` | when its subkeys and values were last listed, and by which session and host user; a key never listed holds only what deeper tasks or edits put under it, and says so |
| `list_err` | why a task could not open it (`denied`, `not_found`, `other`, with `err_msg` — such as an offline user hive the minion could not mount), when and by whom, until a listing of it succeeds |
| `gone_at`, `gone_by` | it was deleted (`delete_reg_key`), or a later whole listing of its parent key no longer had it; `null` while it is there |

A **value** belongs to one key, identified on that key by its `name` (without
case; `""` is the `(Default)` value):

| | |
|---|---|
| `type` | `none`, `sz`, `expand_sz`, `binary`, `dword`, `dword_be`, `link`, `multi_sz`, `resource_list`, `full_resource_descriptor`, `resource_requirements_list`, `qword`, or `other` (with `raw_type`, the host's Win32 `dwType` number) |
| `size` | its full byte size on the host, when reported |
| `data` | its typed value — text (`sz`, `expand_sz`, `link`), list of text (`multi_sz`), unsigned integer (`dword`, `dword_be`, `qword`), or raw bytes (`binary`, `none`, `other`, or a value whose bytes on the host did not fit its declared type) — inline up to **16 KiB** |
| `truncated` | `true` when the value on the host exceeded the 16 KiB inline cap and `data` holds only its prefix (or nothing) |
| `seen_at`, `seen_by` | when, and by which task and session, it was last seen or set |
| `written` | what an operator put there ([`set_reg_value`](../task-results-and-actions/#set_reg_value)): type, size, when, by whom |
| `gone_at`, `gone_by` | it was deleted (`delete_reg_value`), its key was deleted (`delete_reg_key`), or a later whole listing of its key no longer had it; `null` while it is there |

### What feeds it

Core updates the snapshot from every task, whatever started it: the console, a
typed command, a `postprocess` hook or the browser itself. Registry listings
are taken as their pieces arrive; `reg_users` and write/delete actions update
the snapshot when their task ends with `ok: true`.

| What a task does | The snapshot |
|---|---|
| A [registry listing](../minion-messages/tasks-and-results/#registry-listings) (`reg` on result parts: a `list_reg_key`, a `walk_reg`, a `search_reg`, or any command's), as its pieces come | Subkeys and values it carries are seen on the key (in the piece's target `HKCU` scope when under `HKCU`, and the key with its parents up to the hive are keys too). Once a **whole** listing (`0` to `last`, without `partial`) is in, subkeys and values of that key it no longer has are marked gone (a removed subkey marks everything under it gone). A `partial` listing (one cut short, or a search's matches) marks nothing gone. A key not read (`err`) records `list_err`. |
| `reg_users` (a `list_reg_users`) | Each reported profile (`sid`, `user`, `profile_path`, `loaded`) creates or updates an `HKCU` user scope on the machine (merging any prior `user:<name>` scope into `sid:<SID>`), and records when and by whom the machine's user hives were listed. Newer wins; an empty list changes nothing. |
| `create_reg_key` | The key, and any missing parents up to its hive (in the target `HKCU` scope resolved from `args.user`), are seen (`gone_at` cleared). |
| `delete_reg_key` | The key is gone, with every subkey and value under it. |
| `set_reg_value` | The key (and its parents) are seen; the value is upserted on the key with what the operator set, and `written` records when and by whom. |
| `delete_reg_value` | The value on the key is marked gone. |

**Newer wins.** Results can arrive out of order (a slow listing finishing after
a delete it raced): each change is stamped (a key listing with when core took
its `part` 0, `reg_users` and write/delete tasks with their task's end), and a
key, value or `HKCU` scope takes a change only newer than the one it holds.

**The latest listing wins within its scope.** Under the shared hives — and
within one user's `HKCU` scope when both that user's session and a `SYSTEM`
session inspect it — two sessions with different privileges may see different
keys (`HKLM\SAM`, or another user's `HKCU` denied to an unprivileged session
and listed by `SYSTEM`): the newest listing replaces what it is newer than and
says who listed it.

## The browser

A Windows session's context menu (under **Browsers → Registry Browser** in the
Sessions table) opens a work pane tab, beside the session's console and file
browser tabs, of the registry snapshot of the session's machine.

- **Its header**: the session its actions run through (**Act as**), the
  machine's registry search (with **Search on host** beside it when the session
  has a [`search_reg`](../task-results-and-actions/#search_reg) command),
  **Show deleted**, and **Auto-list**: with it on, selecting a key never listed
  lists it (its [`list_reg_key`](../task-results-and-actions/#list_reg_key),
  once while the tab shows it), and entering the machine's roots while user
  hives have never been listed runs
  [`list_reg_users`](../task-results-and-actions/#list_reg_users) the same way.
  Off by default.
- **Its roots and key tree** on the left (and in the right table when no key is
  selected, mirroring how the [file browser](../file-browser/) shows root
  volumes): one `HKCU` root for each host user scope on the machine (plus the
  acting session's current effective user when not yet seen), labeled with its
  user and state (`HKCU · CORP\alice` with `loaded` or `offline · C:\Users\alice`
  and its SID on hover, the acting session's own first), followed by the four
  shared hives (`HKCR`, `HKLM`, `HKU`, `HKCC`). Keys expand from core a page at
  a time; opening a key opens the tree on the way to it, and crumbs above the
  right pane trace the path from the hive roots.
- **The selected key's subkeys and values** on the right: subkeys first
  (double-click to open), then values (`(Default)` first when present: name,
  type `REG_SZ` / `REG_DWORD` / …, rendered data `0x00001f90 (8080)` for
  integers, joined items for `REG_MULTI_SZ`, hex preview for binary, size, and
  marks). Paged, sorted (`name`, `type`, `size`) and filtered by core.
- **Freshness**: `"Listed 12 m ago by #46 (NT AUTHORITY\SYSTEM)"`, or `"Never
  listed"`, on every key; at the roots, `"User hives listed 12 m ago by #46
  (NT AUTHORITY\SYSTEM)"`, or `"User hives never listed"`.
- **Listed or not**: a key listed shows amber in the tree and table; one never
  listed shows grey; one a task could not open shows a red lock, its header
  line saying why (`permission denied`, `user hive is not loaded`).
- **Marks**: operator-written (`written`: when, by whom), truncated (`truncated`
  with its full host byte size), deleted (struck through in both the key tree
  and the table, with when and how). **Show deleted** hides deleted keys and
  values when turned off; it is on by default.
- **In flight**: a task of the acting session on a key or at the roots,
  whatever started it, shows as it runs (`"listing…"`, `"listing users…"`,
  `"walking…"`, `"searching…"`, `"setting…"`, `"deleting…"`), and Refresh spins
  while it runs.

The tab keeps, in the operator's browser, the selected key (and `HKCU` scope),
the sort, Show deleted, Auto-list and the tree's open keys; closing it forgets
them. The divider between the key tree and the right pane uses the operator's
sessions layout split.

### Its actions

Run as tasks of the acting session ([Task Results and
Actions](../task-results-and-actions/)):

- **At the roots** (`path` `null`): **Refresh** runs
  [`list_reg_users`](../task-results-and-actions/#list_reg_users), discovering
  every user profile on the host (`loaded` and `offline`) and adding their
  `HKCU` roots.
- **On a key** (toolbar, tree context menu, and subkey row menu): **Open**,
  **Refresh** / **List key**
  ([`list_reg_key`](../task-results-and-actions/#list_reg_key)), **Walk from
  here** ([`walk_reg`](../task-results-and-actions/#walk_reg)), **Search from
  here…** ([`search_reg`](../task-results-and-actions/#search_reg)), **New
  key…** ([`create_reg_key`](../task-results-and-actions/#create_reg_key)),
  **New value…** ([`set_reg_value`](../task-results-and-actions/#set_reg_value)),
  **Delete key…**
  ([`delete_reg_key`](../task-results-and-actions/#delete_reg_key), disabled on
  hive roots) and **Copy key path**.
- **On a value** (row double-click or context menu): **Edit value…**
  ([`set_reg_value`](../task-results-and-actions/#set_reg_value), pre-filled
  with the value's current name, type and data unless truncated), **Delete
  value…**
  ([`delete_reg_value`](../task-results-and-actions/#delete_reg_value)), and
  **Copy name** / **Copy data**.

Each action offers a submenu when the session has several commands for it.

**Acting on any user's `HKCU`.** Actions go through **the tab's session**
(**Act as**), without locking other users' `HKCU` roots to read-only:

- Under a shared hive (`HKCR`, `HKLM`, `HKU`, `HKCC`), `user` is `""`.
- Under an `HKCU` root, the browser passes `user` set to that scope's `sid`
  when known, or else its `user` name (passing `""` only when the scope has no
  `sid` and matches the acting session's own effective user).
- A privileged session (`SYSTEM` or an elevated administrator) opens another
  user's loaded hive (`HKEY_USERS\<SID>`) — or mounts their offline
  `NTUSER.DAT` when the factory's minion implements offline mounting — and
  lists or edits it directly. An unprivileged session that tries to open
  another user's `HKCU` simply fails on the host with `permission denied`
  (recorded as `list_err`), just as listing another user's folder does in the
  [file browser](../file-browser/); switching **Act as** to a privileged
  session and clicking **Refresh** reads it.
- A closed session runs nothing: the snapshot stays readable, and **Act as**
  offers the machine's open sessions.

A task's [`reg_key`](../task-results-and-actions/#reg_key),
[`reg_walk`](../task-results-and-actions/#reg_walk) and
[`reg_users`](../task-results-and-actions/#reg_users) views have **Open in
Registry Browser**, opening the machine's browser at that key and target `HKCU`
scope.

### Search

Two ways to search, from the same bar in the tab's header:

- **Search the snapshot** (instant, in core): matches key names, value names
  and string value data (`sz`, `expand_sz`, `multi_sz`) anywhere in the
  machine's snapshot (across all shared hives and every user's `HKCU` scope, or
  within a picked hive / `HKCU` scope), by case-folded substring or glob
  (`*Run*`, `*password*`), two characters at least, including deleted entries
  when Show deleted is on. Double-clicking a key result opens it;
  double-clicking a value result opens its key (in its `HKCU` scope) and marks
  the value.
- **Search on host** ([`search_reg`](../task-results-and-actions/#search_reg),
  on the acting session): queues a host-side search under the selected key (and
  its `HKCU` scope's `user`, when under `HKCU`) or a chosen hive. As the minion
  finds matches, it streams them as `partial` registry listings (with `sid` and
  `user` when under `HKCU`) straight into the snapshot, where they remain for
  instant snapshot searches afterward.

## API

GraphQL (`registry_browser.graphql`), for any member of the operation (actions
take an operator, as tasks do). Each is asked for by a session, and answers for
its machine:

| | |
|---|---|
| `registryBrowser(sessionId)` | The session's machine: its key, the operation's Windows sessions with its `machine_id` (newest first: number, host, user, acting user, integrity, open or closed, last seen), when and by whom `reg_users` was last listed (`usersListedAt`, `usersListedBy`), and the `HKCU` user scopes the snapshot holds (`scopeKey`, `user`, `sid`, `profilePath`, `loaded`, `lastSeenAt`). |
| `registryBrowserKeys(sessionId, parentPath, hkcuScope, after, first, search, showDeleted)` | Subkeys of `parentPath`, in name order, a page at a time (200; 500 at most), with the parent key's own entry (its freshness and `list_err`). |
| `registryBrowserValues(sessionId, keyPath, hkcuScope, after, first, search, sortBy, sortDirection, showDeleted)` | A key's values, `(Default)` first then by `name`, `type` or `size`, a page at a time (200; 500 at most), with the key's own entry. |
| `registryBrowserSearch(sessionId, query, rootPath, hkcuScope, after, first, showDeleted)` | Matching keys and values across the snapshot (or under `rootPath`), paged by path. |
| `registryBrowserChanged(sessionId)` | A subscription: each key (and `hkcuScope`) of the machine that changed, as pieces come and tasks end. |

`hkcuScope` selects which user's `HKCU` tree to read when `parentPath`,
`keyPath` or `rootPath` is under `HKCU`; omitted, core uses the queried
session's current effective user.

Actions are [`queueMinionTask`](../minion-messages/) with the action's command
and params (including `user` when acting on an `HKCU` scope).

## Design notes

- **Why registry listings travel apart from a task's data.** A walk over
  `HKLM\SOFTWARE` or `HKCR\CLSID` visits tens of thousands of keys: held in
  `data`, it would hit the task's 4 MiB cap and appear only at the end. Sent as
  `reg` pieces, any command streams any number of keys into the snapshot as it
  runs, a stopped walk keeps everything it already read, and a single-key
  `reg_key` command still gets its own task `data` made by core from its first
  piece.
- **Why `HKCU` takes an explicit `user` param and `list_reg_users` discovery.**
  On Windows, an operator often holds a single privileged (`SYSTEM` or elevated
  administrator) session on a multi-user host. Tying `HKCU` to the session's
  own token alone would hide every other user's `HKCU` and prevent `SYSTEM`
  from inspecting or editing them. Discovering profiles with `list_reg_users`
  (as `list_volumes` discovers drives for the file browser), passing `user` on
  the registry actions while keeping `path` a real Windows registry path
  (`HKCU\Software\…`), and carrying the target hive's `sid` and `user` on `reg`
  pieces lets one privileged session browse and manage every user's `HKCU`
  branch without impersonation or synthetic path prefixes.
- **Why offline `NTUSER.DAT` mounting is optional per factory.** Logged-in
  users' hives are already mounted under `HKEY_USERS\<SID>` and need only
  `RegOpenKeyEx`. Logged-out users' hives live in `NTUSER.DAT` on disk and take
  `SeBackupPrivilege`, `SeRestorePrivilege` and `RegLoadKeyW` (which touches
  global registry state while mounted). Showing `loaded` versus `offline` from
  `reg_users` tells the operator which hives are live in memory, while letting
  each factory decide whether its minion mounts offline hives or reports that
  the hive is not loaded.
- **Why `partial` serves both cut-short keys and host-side search.** Walking
  all of `HKLM` (`500 000+` keys) over the wire just to search in core is too
  heavy, while a host-side search visits keys quickly and sends only matches.
  Marking those pieces `partial` puts every match into the persistent snapshot
  without telling core that unmatched sibling subkeys or values were deleted.
- **Why inline value data is capped at 16 KiB.** Nearly every registry value is
  a number, a path or a short byte blob that operators expect to read inline in
  a `regedit`-style table without queuing a second task per value. A 16 KiB cap
  per value bounds wire messages and MongoDB documents when a key holds an
  oversized `REG_BINARY` blob, while `size` and `truncated` tell the operator
  the full value is larger.
- **Why `set_reg_value` uses a `structured` `reg_value` param.** Registry
  values range from strings and string lists to unsigned 64-bit `QWORD`s
  (above JavaScript's `2^53 - 1` safe integer limit) and raw bytes. Checking
  `{type, data}` in core under `format: "reg_value"` and sending numbered typed
  CBOR to the minion spares minions from parsing hex strings or integer text on
  the host and gives the web app a native registry value editor.
