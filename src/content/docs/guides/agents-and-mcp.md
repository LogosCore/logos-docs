---
title: "Agents and MCP"
---

An AI agent works in core through its MCP endpoint, with an *agent key* a
person makes for it: it reads and records findings, reads the minion
sessions and their results (and, when its key allows, gives minions
commands), keeps the task board, the wiki and the operation's files, sets how
they are handed out, builds minions, and writes up what happened,
as a delegate of that person and never more than they may do. This guide says how a key is made and
narrowed, what the endpoint offers and the rules it keeps.
[API and MCP Coverage](../api-coverage/) maps what an agent can reach
against the web app and the API; a script uses the API instead
([Using the API](../using-the-api/)).

## Agent keys

A person makes a key on the Agents page (or with `createAgentKey`, from a
session in the web app; a personal API key cannot make one). It is shown
once (`lga_<key id>_<secret>`); core keeps only a hash of it. A person may
have several: a narrow one that runs for weeks, a broader one for an
afternoon, each turned off or deleted alone. A key has:

| Setting | What it does |
|---|---|
| **Name** | what the timeline and the activity rail call it: "Claude (via alice)" |
| **Operations** | *Every operation I'm in* (the default: those its owner is a member of, now and later), or *Only these*, picked from its owner's operations. A filter, never a grant: an app admin's key reaches only the operations its owner is a member of. The Public wiki is never filtered out. |
| **Max role** | `VIEWER` or `OPERATOR` (never `ADMIN`): in each operation the key has the lower of this and its owner's role |
| **Allow writes** | off: every tool that changes something is refused |
| **Commands** | *No commands* (the default): giving a minion a command or stopping one is refused, whatever writes allow; the results are read either way. *Commands, ask first*: each command waits in the session's console until an operator approves it, 30 minutes at most ([Tasks awaiting approval](../../contracts/minion-messages/tasks-and-results/#tasks-awaiting-approval)). *Commands, without asking*: each goes to the minion at its next check-in. With either, *Any command* or *Only these*, picked from the factories' commands (and core's own); a key keeps their ids (`shell`, `screenshot`). A key stops only what it could give (a tunnel or a delegate only with *Allow tunnels*), and a stop never waits for approval. An operator's role is still needed. Adding, editing, checking or connecting a target needs *Commands, without asking* and *Allow writes* together: each makes core call the target, and a call cannot wait for an approval. |
| **Allow tunnels** | off (the default): a command that opens a tunnel (a proxy, a forward, a VPN, a desktop) or a delegate is refused. On with *Commands, without asking*: both, and the agent opens proxies and forwards for its own tools (`open_proxy`). On with *Commands, ask first* (the form calls it *Allow delegates*): a delegate waits for approval as any command does; a tunnel is refused, as it opens its port as it is queued and cannot wait. |

The key's authority is worked out at every call, from its owner as they are
then: remove the person from an operation, or their roles, and the key
loses it at once. An app admin's agent is not an app admin.

## The endpoint

| Path | What |
|---|---|
| `POST /api/v1/mcp` | MCP over Streamable HTTP: the tools, resources and prompts (`GET` and `DELETE` answer 405) |
| `POST /api/v1/mcp/upload` | a file's raw bytes, for `attach_file_to_wiki_document` |
| `POST /api/v1/mcp/minion-files` | a binary file's raw bytes (multipart: `operationId`, `file`), kept for a command's file param as `create_task_file` keeps text; with commands allowed; `MINION_FILE_MAX_SIZE` at most (2 GiB by default) |
| `POST /api/v1/mcp/stage` | text staged in parts (`stage_text`'s raw form), so a shell can hand over a file without it passing through the model |
| `POST /api/v1/mcp/skills/upload`, `GET /api/v1/mcp/skills/download` | the community skill registry |
| `POST /api/v1/mcp/build-files` | a build file's raw bytes (multipart: `operationId`, `file`), for a build's file fields; with writes allowed, an operator's role |
| `GET /api/v1/mcp/builds/{id}/artifact` | a succeeded build's artifact, as a file; an operator's role |
| `POST /api/v1/mcp/operation-files` | a file kept in the operation, raw bytes (multipart: `operationId`, `groupId` or `groupName`, `file`), as `upload_operation_file` keeps text; with writes allowed, an operator's role; `OPERATION_FILE_MAX_SIZE` at most (2 GiB by default) |
| `GET /api/v1/mcp/operation-files/{id}` | a file kept in the operation, as it was uploaded, any size; anyone who may see the operation |

An upload's body over its route's cap, or from a key not allowed the call,
is refused (413, 422) before core reads it.

An agent key reaches these and nothing else: every other route answers 403
to it. A person installs the agent skills (`GET /api/v1/mcp/skill`, one
download generated from the tools this core has) into their client: `logos`
(the records, the wiki and the house rules), `logos-minions` (sessions,
commands, files, recordings, tunnels) and `logos-builds` (endpoints, builds,
targets, distributions), each loaded when its kind of work comes up. An agent
fetches one alone with `GET /api/v1/mcp/skills/download?name=<skill>`;
`name=logos` is all three.

### Tools

By area (each tool's description is in its schema, the guides in the
`logos://guide` resources):

| Area | Read | Write |
|---|---|---|
| Operations, focus | `list_operations`, `get_operation_summary`, `get_user_focus` | – |
| Hosts | `find_hosts`, `get_host` | `create_host`, `update_host` |
| Minion sessions | `find_sessions`, `get_session` | `set_session_description` |
| Minion commands | `find_session_tasks`, `get_minion_task`, `list_session_commands` | `set_task_important`; with commands allowed: `queue_minion_task`, `cancel_minion_task` |
| Files from minions | `read_minion_file` (text, strings, hex, a picture as an image), `find_minion_files` | `attach_minion_file_to_wiki_document`; with commands allowed: `create_task_file` |
| File browser | `browse_files`, `search_files` (what the team's minions have seen; nothing runs) | with commands allowed: `run_file_action` (list, walk, volumes, download, upload with its `max_rate`; not delete) |
| Tunnels | `find_tunnels` (proxies, forwards, reverse forwards, VPNs), `get_tunnel_streams` (what went through one) | with tunnels allowed: `open_proxy` (a SOCKS or HTTP proxy, a forward) |
| Channel endpoints | `find_endpoints`, `get_endpoint`, `list_channel_kinds` (the fields an endpoint's values follow) | `create_endpoint`, `update_endpoint` |
| Builds | `get_build_schema` (the factory kinds: targets, fields, commands, connection parameters), `find_builds`, `get_build` (stages, a page of the log; the request the factory got, when asked), `list_build_files`; `GET /api/v1/mcp/builds/{id}/artifact` (operator role) | `create_build` (the parameters given, or `from_build`: Build again), `cancel_build`, `update_build` (description, `allow_new_sessions`), `delete_build`, `delete_build_file`; `POST /api/v1/mcp/build-files` |
| Targets | `find_minion_targets`, `get_minion_target` (`get_build` says which of a build's connections take one, `get_session` shows a called session's target, `find_sessions` takes `delegates_for`) | with writes allowed, `disconnect_minion_target`, `remove_minion_target`; with commands allowed without asking too, `add_minion_target`, `update_minion_target`, `check_minion_target`, `connect_minion_target` |
| Kept files, distributions | `find_file_groups`, `find_operation_files`, `get_operation_file` (its group, the strategies holding it), `read_operation_file` (text, hex, a picture as an image), `find_distribution_channels` (the instances that distribute, and the params each takes), `find_distribution_strategies`, `find_distribution_records` (every fetch, with facets to filter by); `GET /api/v1/mcp/operation-files/{id}` | `upload_operation_file` (text; other bytes over `POST /api/v1/mcp/operation-files`), `rename_operation_file`, `move_operation_file`, `delete_operation_file`, `rename_file_group`, `delete_file_group`, `create_distribution_strategy`, `update_distribution_strategy`, `add_distribution_strategy_files`, `remove_distribution_strategy_files`, `delete_distribution_strategy` |
| Recordings | `find_recordings`, `read_terminal_recording` (a terminal's screen, or what was typed; live ones as far as they came), `read_desktop_keys` (what was typed in a desktop) | `attach_recording_to_wiki_document` (a terminal's text, a desktop's video) |
| Credentials | `find_credentials`, `get_credential`, `list_credential_tags` | `create_credential`, `create_credentials`, `update_credential`, `add_credential_comment` |
| Hashes | `find_hashes`, `get_hash` | `create_hash`, `import_hashes`, `update_hash`, `mark_hash_cracked` |
| Task board | `find_tasks`, `get_task` | `create_task`, `update_task`, `change_task_stage`, `set_task_assignment`, `link_task` |
| Timeline | `get_timeline` | `create_timeline_event` |
| Wiki pages | `search_wiki`, `list_wiki_tree`, `get_wiki_document`, `list_wiki_templates`, `list_wiki_tags`, `list_wiki_page_types`, `get_checklist_status`, `get_block_status` | `create_wiki_document`, `edit_wiki_document`, `update_wiki_document`, `add_wiki_section`, `move_wiki_document`, `delete_wiki_document`, `set_wiki_tags`, `set_wiki_template`, `set_checklist_answer`, `set_block_content` |
| Wiki drawings | `get_wiki_drawing` | `draw_wiki_diagram`, `edit_wiki_drawing` |
| Wiki attachments | `list_wiki_attachments`, `read_wiki_attachment`, `stage_text` (text handed over in parts, for a write) | `attach_text_to_wiki_document`, `attach_file_to_wiki_document` |
| Skills | `find_skills`, `get_skill` | – |

### Resources and prompts

- **Resources:** `logos://guide` (the data model, the rules, a tool index),
  `logos://guide/logos-minions` and `logos://guide/logos-builds` (the other
  skills' rules and tools), and the parts `logos://guide/<name>`; `logos://session/focus` (where the
  person is in the web app); `logos://op/{operation}/wiki/{page}` (a page as
  Markdown) and `logos://op/{operation}/host/{host}`.
- **Prompts:** `triage_findings`, `engagement_notes` (a host written up),
  `whats_changed`.

## Rules

- **Limits.** Per key, 120 calls and 30 writes a minute (the deployment's
  `MCP_CALLS_PER_MINUTE`, `MCP_WRITES_PER_MINUTE`); past them a refusal
  says how long to wait. A tool's answer is 60 KB at most, a list's page 25
  rows by default and 50 at most; what is cut is said, never silently
  dropped (a task's output is read 16 KB at a time, from its end, a place,
  or the lines holding a text; a kept file's text the same way; a build's
  log a page at a time, from its end; a group's strategies one at a time by
  `strategy_id` when its list is cut). Giving or stopping a command counts as a
  write. A wait for a task to end, or for a target's call, is a minute at most. An attachment, or text staged for one, is 25 MiB at most; staged
  text waits an hour.
- **Retries.** Every write tool takes an `idempotency_key`: the same key
  within a day gets the first call's answer again, not a second write. A
  retry sent while the first call still runs is told so and runs nothing;
  a call that failed holds its key for nothing, so its retry runs.
- **Focus.** Tools that name no operation work in the one the person has
  open (`get_user_focus`); `get_session` with no session, and
  `get_minion_task` with no task, read the session and the console's task
  they have open; `get_minion_target` with no target, and a change naming
  none, the target of the session they have open; `browse_files` with no
  session, the folder open in their file browser.
- **Attribution.** Every call is kept as an agent action (its tool, whether
  it wrote, how it ended) and shows on the activity rail and the Agents
  page; what the agent changes is recorded as its owner's, via the key. A
  task it gives a minion shows as the agent's, via its owner, in every
  console ("Claude (via alice)").
- **Secrets.** Credentials come with their secret material, a build's
  values and the request its factory got as the app's tabs show them, and a
  target's values as its form shows them, a secret field included: an agent
  works with what the operation holds. A file kept in the operation is read
  and downloaded whole, as a person uploads it.
- **Refusals** are written for the model: what was wrong and what to do
  instead (a read-only key, a role, a body the wiki could not show), so it
  corrects itself rather than retries.

## Design notes

- **Why a separate key, not the API key.** Attribution ("Claude (via
  alice)"), revocation (turning the agent off leaves the person's scripts),
  and narrowing (a key can only ever be less than its owner): none of it
  works when the agent signs in as the person.
- **Why commands apart from writes.** Recording a finding changes the
  team's notes; giving a minion a command runs code on a target. A person
  who lets an agent keep the wiki has not let it act on the network, so
  the two are separate switches, and commands are off until turned on.
- **Why tunnels apart from commands.** A command runs once and its line
  can be read; a tunnel stays open and gives whatever runs on the agent's
  machine a path into the target's network. Letting an agent run commands
  does not let it pivot.
- **Why builds follow writes.** A build is a record until its artifact
  leaves: it asks a factory for a minion, and nothing runs anywhere. So
  builds, and the endpoints a minion is built with, sit behind *Allow writes* and an operator's role, as hosts and credentials do, and not
  behind *Commands*, which is what acts on a target. What leaves is an
  operator's, as it is for a person: an artifact's bytes, which hold the
  minion's keys. Every build, and every artifact taken, is on the activity
  rail.
- **Why a target's call follows commands.** A build is a record until its
  artifact leaves; a target is where core reaches a machine, and adding,
  editing, checking or connecting one has core call it at once. Those
  four changes ask for *Commands, without asking* as well as
  *Allow writes*: a call acts toward a machine, and it has no console to wait in
  for an approval. Disconnecting and removing a target only stop its
  calls, so *Allow writes* alone, as builds.
- **Why distributions follow writes.** A strategy is a record: which files
  a channel hands out, to whom, how many times. Changing it tells Logos's
  own channel module what to serve, the way a build tells a factory, and
  nothing acts on a target. So the operation's kept files and their
  strategies sit behind *Allow writes* and an operator's role, as builds
  do, and not behind *Commands*. What an agent uploads, downloads or hands
  out is on the activity rail.
- **Why asking first.** A list of commands narrows which commands, not
  which uses of them: `shell whoami` and a destructive shell line are the
  same command. Asking first puts a person between the agent's decision
  and the target, line by line; any operator may answer, so an agent's
  work does not wait for its owner alone.
- **Why MCP alone.** Agent keys are scoped to selected operations and roles,
  with optional command confirmation and no account-management surface; exposing
  a dedicated MCP surface keeps the tool contract explicit and isolated from
  full user sessions.
