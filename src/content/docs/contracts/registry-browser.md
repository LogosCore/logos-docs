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
per-user view (`HKEY_USERS\<SID>` for the token that opened the key): a
`NT AUTHORITY\SYSTEM` session and a `CORP\alice` session on the same host — or
one session running a task under another [`identity`](../minion-messages/identity/) —
have different `HKCU` trees.

Core keeps **`HKCU` scoped per host user** within the machine's snapshot:

- A [registry listing](../minion-messages/tasks-and-results/#registry-listings)
  of `HKCU` may carry `sid` (`"S-1-5-21-…-1104"`, `"S-1-5-18"`), the user SID
  of the token that opened it.
- Core identifies an `HKCU` scope by `sid` when given, and otherwise by the
  task's effective host user (`MinionTask.as.user` when the task ran under an
  [`identity`](../minion-messages/identity/), else the session's `hello.user`,
  compared without case; `"unknown"` when neither was reported). Once a listing
  from a user reports its `sid`, core associates that host user on the machine
  with that `sid`, so write and delete tasks on `HKCU\…` (which send no listing
  of their own) land in the same scope.
- Two sessions as different users never overwrite each other's `HKCU`, and
  every `HKCU` scope the machine has seen stays readable in the browser side by
  side.

### Keys and values

Unlike a file system, a registry key holds two namespaces at once: a key
`HKLM\SOFTWARE\Example` can have both a subkey named `Config` and a value named
`Config`, as well as an unnamed `(Default)` value (`name` `""`). Core keeps
keys and values as separate entries.

A **key** is a path from a hive root (`HKLM`, `HKLM\SYSTEM\CurrentControlSet`),
within its user scope when under `HKCU`:

| | |
|---|---|
| `modified` | the key's last write time on the host, when a listing reported it |
| `seen_at`, `seen_by` | when, and by which task and session, it was last seen or created |
| `known` | `false` for a key known only on the way to a deeper key (an unvisited parent of a walked or edited key): nothing was said of it yet |
| `listed_at`, `listed_by` | when its subkeys and values were last listed, and by which session and host user; a key never listed holds only what deeper tasks or edits put under it, and says so |
| `list_err` | why a task could not open it (`denied`, `not_found`, `other`, with `err_msg`), when and by whom, until a listing of it succeeds |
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
are taken as their pieces arrive; write and delete actions update the snapshot
when their task ends with `ok: true`.

| What a task does | The snapshot |
|---|---|
| A [registry listing](../minion-messages/tasks-and-results/#registry-listings) (`reg` on result parts: a `list_reg_key`, a `walk_reg`, a `search_reg`, or any command's), as its pieces come | Subkeys and values it carries are seen on the key (and the key, with its parents up to the hive, are keys too). Once a **whole** listing (`0` to `last`, without `partial`) is in, subkeys and values of that key it no longer has are marked gone (a removed subkey marks everything under it gone). A `partial` listing (one cut short, or a search's matches) marks nothing gone. A key not read (`err`) records `list_err`. |
| `create_reg_key` | The key, and any missing parents up to its hive, are seen (`gone_at` cleared). |
| `delete_reg_key` | The key is gone, with every subkey and value under it. |
| `set_reg_value` | The key (and its parents) are seen; the value is upserted on the key with what the operator set, and `written` records when and by whom. |
| `delete_reg_value` | The value on the key is marked gone. |

**Newer wins.** Results can arrive out of order (a slow listing finishing after
a delete it raced): each change is stamped (a key listing with when core took
its `part` 0, a write or delete with its task's end), and a key or value takes
a change only newer than the one it holds.

**The latest listing wins within its scope.** Under the shared hives (`HKLM`,
`HKU`, `HKCR`, `HKCC`), two sessions with different privileges may see
different keys (`HKLM\SAM` fails with `denied` for a standard user and lists
under `SYSTEM`): the newest listing replaces what it is newer than and says who
listed it. Under `HKCU`, each host user's scope keeps its own tree.

## The browser

A Windows session's context menu (a right click in the Sessions table) has
**Registry Browser**: a work pane tab, beside the session's console and file
browser tabs, of the registry snapshot of the session's machine.

- **Its header**: the session its actions run through (**Act as**), the
  machine's registry search (with **Search on host** beside it when the session
  has a [`search_reg`](../task-results-and-actions/#search_reg) command),
  **Show deleted**, and **Auto-list**: with it on, selecting a key never listed
  lists it (its [`list_reg_key`](../task-results-and-actions/#list_reg_key),
  once while the tab shows it). Off by default.
- **Its roots and key tree** on the left: the four shared hives (`HKCR`,
  `HKLM`, `HKU`, `HKCC`) and one `HKCU` root for each host user scope the
  machine has seen (plus the acting session's current effective user when not
  yet listed), labeled with its user (`HKCU · CORP\alice`,
  `HKCU · NT AUTHORITY\SYSTEM`), the acting session's own first. Keys expand
  from core a page at a time; opening a key opens the tree on the way to it,
  and crumbs above the values pane trace the path from the hive root.
- **The selected key's values** on the right (`regedit`-style), `(Default)`
  first when present: name, type (`REG_SZ`, `REG_DWORD`, …), rendered data
  (`0x00001f90 (8080)` for integers, joined lines for `REG_MULTI_SZ`, hex
  preview for binary, with a size and `truncated` badge when capped at 16 KiB),
  and marks. Paged, sorted (`name`, `type`, `size`) and filtered by core. When
  no key is selected (at the roots), the right pane lists the hives and their
  last activity.
- **Freshness**: `"listed 12 m ago by #46 (NT AUTHORITY\SYSTEM)"`, or `"never
  listed: only what other tasks put here"`, on every key.
- **Listed or not**: a key listed shows solid in the tree; one never listed
  (known only on the way to a deeper key, or seen only as a parent's subkey
  entry) shows dim and dashed; one a task could not open shows a red lock, its
  header line saying why (`access denied`).
- **Marks**: operator-written (`written`: when, by whom), truncated (`16 KiB of
  1.2 MiB`), deleted (struck through in both the key tree and the values table,
  with when and how). **Show deleted** hides deleted keys and values when
  turned off; it is on by default.
- **In flight**: a task of the acting session on a key or value, whatever
  started it, shows as it runs (`"listing…"`, `"walking…"`, `"searching…"`,
  `"setting…"`, `"deleting…"`), and Refresh spins while the selected key is
  being listed.

The tab keeps, in the operator's browser, the selected key (and `HKCU` scope),
the sort, Show deleted, Auto-list and the tree's open keys; closing it forgets
them. The divider between the key tree and the values pane is kept in core with
the operator's sessions layout (`registrySplit`, alongside `consoleSplit` and
`filesSplit`).

### Its actions

Run as tasks of a session of the machine ([Task Results and
Actions](../task-results-and-actions/)):

- **On a key** (toolbar and tree context menu): **Refresh** / **List key**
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

Each action offers a submenu when the session has several commands for it. A
queued task links to the session's console; the snapshot updates as pieces
arrive or when the task ends.

Actions go through **the tab's session** (**Act as**). Under a shared hive, any
open Windows session of the machine can run them. Under an `HKCU` root,
actions run only when the acting session's effective user matches that `HKCU`
scope (since Windows resolves `HKEY_CURRENT_USER` against the calling token);
viewing another user's `HKCU` offers **Act as** for an open session of that
user when one exists, and stays read-only otherwise. A closed session runs
nothing: the snapshot stays readable, and **Act as** offers the machine's open
sessions.

A task's [`reg_key`](../task-results-and-actions/#reg_key) and
[`reg_walk`](../task-results-and-actions/#reg_walk) views have **Open in
Registry Browser**, opening the machine's browser at that key (and its `HKCU`
scope).

### Search

Two ways to search, from the same bar in the tab's header:

- **Search the snapshot** (instant, in core): matches key names, value names
  and string value data (`sz`, `expand_sz`, `multi_sz`) anywhere in the
  machine's snapshot (or within a picked hive / `HKCU` scope), by case-folded
  substring or glob (`*Run*`, `*password*`), two characters at least, including
  deleted entries when Show deleted is on. Picking a key result selects it in
  the tree; picking a value result opens its key and highlights the value.
- **Search on host** ([`search_reg`](../task-results-and-actions/#search_reg),
  on the acting session): queues a host-side search under the selected key (or
  a chosen hive) when the subtree has not been walked into core. As the minion
  finds matches, it streams them as `partial` registry listings straight into
  the snapshot, so matches appear in the browser and remain there for instant
  snapshot searches afterward.

## API

GraphQL (`registry_browser.graphql`), for any member of the operation (actions
take an operator, as tasks do). Each is asked for by a session, and answers for
its machine:

| | |
|---|---|
| `registryBrowser(sessionId)` | The session's machine: its key, the operation's Windows sessions with its `machine_id` (newest first: number, host, user, acting user, open or closed, last seen), and the `HKCU` user scopes the snapshot holds (`scope`, `user`, `sid`, `lastSeenAt`). |
| `registryBrowserKeys(sessionId, parentPath, hkcuScope, after, first, search, showDeleted)` | Subkeys of `parentPath` (`null`: the hives and `HKCU` roots), in name order, a page at a time (200; 500 at most), with the parent key's own entry (its freshness and `list_err`). |
| `registryBrowserValues(sessionId, keyPath, hkcuScope, after, first, search, sortBy, sortDirection, showDeleted)` | A key's values, `(Default)` first then by `name`, `type` or `size`, a page at a time (200; 500 at most), with the key's own entry. |
| `registryBrowserSearch(sessionId, query, rootPath, hkcuScope, after, first, showDeleted)` | Matching keys and values across the snapshot (or under `rootPath`), paged by path. |
| `registryBrowserChanged(sessionId)` | A subscription: each key (and `hkcuScope`) of the machine that changed, as pieces come and tasks end. |

`hkcuScope` selects which user's `HKCU` tree to read when `parentPath`,
`keyPath` or `rootPath` is under `HKCU`; omitted, core uses the queried
session's current effective user.

Actions are [`queueMinionTask`](../minion-messages/) with the action's command
and params.

## Design notes

- **Why registry listings travel apart from a task's data.** A walk over
  `HKLM\SOFTWARE` or `HKCR\CLSID` visits tens of thousands of keys: held in
  `data`, it would hit the task's 4 MiB cap and appear only at the end. Sent as
  `reg` pieces, any command streams any number of keys into the snapshot as it
  runs, a stopped walk keeps everything it already read, and a single-key
  `reg_key` command still gets its own task `data` made by core from its first
  piece.
- **Why `HKCU` is scoped per user while other hives are shared.** On Windows,
  `HKLM`, `HKU`, `HKCR` and `HKCC` describe the machine, whereas `HKCU`
  resolves per token. Sharing one `HKCU` slot across a `SYSTEM` session and a
  user session on the same host would silently mix or overwrite two different
  hives; scoping `HKCU` by SID / effective user keeps both intact on one
  machine snapshot.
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
