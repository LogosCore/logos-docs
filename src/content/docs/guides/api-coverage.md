---
title: "API and MCP Coverage"
---

What each area of Logos offers through each way in: the web app, the API a
script uses with a personal API key ([Using the API](../using-the-api/)) — or
a factory's task code uses within one operation with a per-task `lgf_` token
narrowed by `api_scopes` (draft, [Factory API
Access](../../contracts/factory-api/)) — and the MCP endpoint an agent uses
with an agent key ([Agents and MCP](../agents-and-mcp/)). The API reaches
everything the web app does, bar what the web app works out in the browser
alone; MCP reaches most of it too, and the table says what each area still
keeps from an agent.

✓ all of it, ~ part of it (what, beside it), – nothing.

| Area | Web app | API (GraphQL, REST) | MCP |
|---|---|---|---|
| Operations, members | ✓ | ✓ | ~ list, counts of findings, tasks, pages and sessions (`list_operations`, `get_operation_summary`) |
| Hosts | ✓ | ✓ with bulk create and delete, `updatedSince`, `hostChanged` | ~ find, read, create, update |
| Host import from command output | ✓ (Magic import) | ✓ `parseHostImport` | – |
| Host topology | ✓ (worked out in the browser) | ~ the hosts it is worked out from | ~ the hosts |
| Credentials | ✓ | ✓ with bulk create and delete, comments, where each is used, CSV export | ~ find (`updated_since` too), read (secrets included, where it is used and each login's result, the hash it was cracked from, tasks and pages linking it), create (200 at once too), update, comment, tags in use |
| Hashes | ✓ | ✓ with bulk import, CSV export | ~ find, read, create, import, update, mark cracked |
| Task board | ✓ | ✓ with bulk create and delete, the trash | ~ find, read, create, update, stage, assign, link |
| Timeline | ✓ | ✓ buckets, events, custom events | ~ a day's events, custom events |
| Wiki pages | ✓ | ✓ the tree, search, the body (`setWikiDocumentContent`, `editWikiDocumentContent`), templates, backups, trash, history | ~ read, search, write the body, move, tags, templates, checklists, blocks, trash |
| Wiki drawings | ✓ | ~ read the scene; edits go through the live room | ✓ read as Mermaid, draw, edit |
| Wiki attachments, images | ✓ | ✓ upload, download, the Markdown to place them | ✓ list, read, attach |
| Wiki import, export | ✓ | ✓ transfer jobs | – |
| Wiki PDF, drawing PNG and SVG | ✓ (the browser's) | – | – |
| Minion sessions | ✓ | ✓ list, folders, layout, archive, feedback, identities, `minionSessionChanged` | ~ list (status, os, folder, seen and opened since), read with the latest feedback and identity changes, the description |
| Minion commands and their results | ✓ | ✓ queue (one session or many), cancel, output, tables, process lists, event sequences, file listings, important marks | ~ list, read (output windows, process lists, tables, event sequences, data; a wait), the commands a minion takes, the star; with commands allowed, queue and cancel |
| Files from minions, streams | ✓ | ✓ list, strings, download, upload, streams, delete screenshots | ~ read (text, strings, hex, a picture as an image), list screenshots and task files, onto a wiki page; with commands allowed, task files. Not streams or screenshot deletion |
| File browser | ✓ (with `.zip` export of kept downloads) | ✓ a folder, search, `.zip` export, read-only WebDAV (`/api/v1/operations/{operation_id}/machines/{machine_id}/dav/`, `/api/v1/operations/{id}/dav/`) | ~ a folder, search; with commands allowed, list, walk, volumes, download, upload with its `max_rate` (not delete) |
| Terminals, desktops, live media | ✓ | ✓ WebSockets (terminal frames, Guacamole, media frames) | ~ a live terminal followed through its recording, read only |
| Recordings | ✓ a task's and a machine's, with a session filter | ✓ a task's, machine's and operation's, files, keys, audio map, cut | ~ list; a terminal as text (screen, typed); a desktop's typed keys; onto a wiki page. Not media |
| Tunnels, VPN, ports, listeners | ✓ | ✓ | ~ list (ports, reverse forwards, VPNs), their streams; with tunnels allowed, open a proxy or a forward. Not VPN keys, routes, caps |
| Builds | ✓ | ✓ make (minions and bundles with `inputs`, build or file sources, per-input `filename`), cancel, describe, `allowNewSessions`, log, artifacts (with descriptor and `metadata`), lineage (`inputs`, `bundledInto`), send artifacts to distribution (`sendBuildArtifactsToDistribution`), delete (one or in bulk), `buildChanged` | ~ find (filter by `kind`, `format`, `traits`), read (stages, log, artifact descriptor and `metadata`, lineage; the request on request), the factory kinds' schemas, build files, download artifacts over HTTP; with writes allowed, make (the parameters and `inputs` given, or an earlier single-step build's), cancel, describe, turn new sessions on or off, upload and delete unused build files, delete (one, many, by a filter; the artifact alone). Not `minions`, `buildChanged`, `sendBuildArtifactsToDistribution` |
| Build recipes | ✓ (with JSON export and import) | ✓ `buildRecipes`, `buildRecipe`, `createBuildRecipe`, `updateBuildRecipe`, `deleteBuildRecipe`, `runBuildRecipe` | – (agents chain single-step `create_build` calls with `inputs`) |
| Targets (agentless channels) | ✓ | ✓ | ~ find, read (the state, why, whether its values still fit); with writes allowed, disconnect, remove; with commands allowed without asking too, add (a session's taken over), edit, check, connect; `get_build` says which connections take one, `get_session` a called session's target. Not `minionTargetChanged` |
| Channel endpoints | ✓ | ✓ with export | ~ find, read, the channel kinds' fields; with writes allowed, create, update. Not delete, export |
| Distributions | ✓ | ✓ upload, download, groups, strategies, records | ~ find (the groups, a group's files, the channels that distribute, a group's strategies, every fetch with facets to filter by), read (a file with its group and the strategies holding it; its bytes as text, hex or an image, or downloaded over HTTP); with writes allowed, upload (text in the call, other bytes over HTTP), rename, move, delete a file, rename, delete a group, and the five strategy changes. Not `operationFileChanged`, `distributionChannelChanged` |
| Modules, their management and logs | ✓ (admins, module developers) | ✓ | – |
| Storage | ✓ (admins) | ✓ | – |
| Users, sessions | ✓ | ✓; an API key may not change its owner's password or username, nor end sessions | – |
| API keys, agent keys | ✓ | ~ read; made and changed from a signed-in session alone | – |
| Skills | ✓ | ✓ | ~ find, read, publish, download |
| Where the person is (focus) | ✓ (publishes it: the page, the record, the session, the console's task and the file browser's folder open) | ✓ | ✓ `get_user_focus` |

## Keeping it in step

A change that adds to or takes from what an area offers in one of the
three changes its row here, in the same change ([Writing the
Docs](../../contributing/writing-the-docs/#keep-in-step) lists the tables
kept in step).
