---
title: "Using the API"
---

Everything the web app does goes through core's API, and a script can do
the same with a personal API key (bar what the web app works out in the
browser alone: [API and MCP Coverage](../api-coverage/)): GraphQL for records, plain HTTP for
bytes (uploads, downloads, files), WebSockets for what streams (terminals,
desktops, live media, subscriptions). This guide says how a script
authenticates, what it may do, and the rules every list, error and write
follows.

## Keys

A person makes their key in the web app (their menu, API key), or with
`createMyAPIKey`. It is shown once and cannot be read back later. A script
sends it on every request:

```http
POST /api/v1/graphql
Authorization: Bearer lgs_0123456789ab_<secret>
Content-Type: application/json

{"query": "{ me { id username } }"}
```

The key acts as its owner, with the owner's roles as they are at each
request: remove the person from an operation and the key loses it at
once. Its settings, chosen when it is made or regenerated:

- **Read-only.** Queries, subscriptions and downloads alone: no mutation
  (on any transport), no upload or other write over HTTP, no terminal or
  desktop socket.
- **Expires after.** A time from which the key answers 401.

What a key never does, whatever its owner may: change the password or
username, make or change keys (its own or an agent's), end sessions. Those
operations require an interactive browser login session and answer `FORBIDDEN`
to an API key: a key that leaked cannot keep or widen its hold on the account. An
admin sees each user's key on the users list, and can turn it off or
delete it. A person changing their own password gives the one they have
now; a new password is 12 characters at least, 72 bytes at most.

An *agent key* (`lga_`) is another thing: it reaches the MCP endpoint
alone, narrowed to the operations and role it was given ([Agents and
MCP](../agents-and-mcp/)). A *factory task token* (`lgf_`, draft: [Factory API
Access](../../contracts/factory-api/)) is a short-lived bearer token core hands
a factory for one task, narrowed to that task's operation and the command's
declared `api_scopes`. [API and MCP Coverage](../api-coverage/) says
what each area offers through each.

## Endpoints

| What | Where |
|---|---|
| Queries and mutations | `POST /api/v1/graphql` |
| Subscriptions | `GET /api/v1/graphql/ws` (graphql-transport-ws; the key in the upgrade's `Authorization` header) |
| Uploads, downloads, files, streams, sockets | the REST routes, listed with their parameters at `/swagger/index.html` |
| Collected files over WebDAV ([File Browser](../../contracts/file-browser/#exporting-and-syncing-downloaded-files)) | `/api/v1/operations/{operation_id}/machines/{machine_id}/dav/` and `/api/v1/operations/{id}/dav/` (read-only; also accept HTTP `Basic` with a personal `lgs_` key as password or a local username and password) |
| The schema | GraphQL introspection: every type, field and argument, with what it does |

## Errors

Every error carries one code: a GraphQL error in `extensions.code`, a REST
error in its body's `code` (`{"error": "...", "code": "..."}`). A script
branches on the code and shows the message.

| Code | Means |
|---|---|
| `BAD_USER_INPUT` | the request is not valid: the message says what |
| `NOT_FOUND` | what it names does not exist, or is not the caller's to see |
| `FORBIDDEN` | the caller may not do it (insufficient role, browser-session-only action, or read-only key) |
| `CONFLICT` | it does not fit the state it met: a stale `expectedRev`, an `Idempotency-Key` used for another request |
| `UNAUTHENTICATED` | no valid credential (a key expired, disabled or wrong) |
| `RATE_LIMITED` | too many requests: wait the `Retry-After` seconds |
| `TOO_LARGE` | a body, file or page past its limit |
| `INTERNAL` | a failure inside core: the message carries an id core logged it under |

GraphQL's own refusals keep theirs (`GRAPHQL_VALIDATION_FAILED`,
`COMPLEXITY_LIMIT_EXCEEDED`).

## Limits

| Limit | Value |
|---|---|
| Requests a key makes | 600 a minute (the deployment's `API_KEY_REQUESTS_PER_MINUTE`; 0: none), then 429 |
| A page of a list | 500 rows at most (`first` or `last`): more is an error, never a shorter page |
| An operation's cost | 200,000: a field costs one plus what is under it, times the page size where it takes one |
| Nesting | 15 fields deep |
| A GraphQL request's body | 32 MiB |
| A bulk call | 500 items (queueing tasks: 200) |
| Failed password logins | 10 a username, 30 an address, in 15 minutes, then 429 |

## Lists

Every list reads the same way: `nodes` and `pageInfo`, paged forward with
`first` and `after` (`pageInfo.hasNextPage`, `endCursor`), or, where a list
is newest first, back with `last` and `before` (`hasPreviousPage`,
`startCursor`). A connection also has `edges` (each node with its cursor)
and `totalCount`. Request `totalCount` only when you need the total, leaving it
out when simply paging through a list.

A sortable list takes `sortBy` and `sortDirection` (`ASC`, `DESC`). A time
is a `DateTime`: RFC 3339, written in UTC, any offset taken as input. A
state is an enum, its values listed in the schema.

## Keeping up

- **Changes since.** `hosts`, `credentials`, `hashes` and `tasks` take
  `updatedSince`: the rows made or changed at or after it. Read with the
  newest `updatedAt` seen. A deletion is not a row: the subscriptions say
  it.
- **Subscriptions.** Each family has one (`hostChanged`, `taskChanged`,
  `buildChanged`, ...): an event a change, with the record as it is now.
  The timeline records what happened, for reading later.

## Writing

- **Retries.** A `POST /api/v1/graphql` with an `Idempotency-Key` header
  runs once for its caller: a retry with the same key and body gets the
  first answer (`Idempotent-Replayed: true`) without running again, for a
  day. The same key with another body is a `CONFLICT`, and so is one sent
  while the first still runs. A failure inside core (500) is not kept: the
  retry runs. Use one when a request that ran twice would do harm: a task
  queued twice runs twice on its host.
- **Edits that race.** Hosts, credentials, hashes and tasks carry `rev`,
  counted at every write. An update that gives `expectedRev` (the `rev` it
  read) changes only a record still at it; another write in between makes
  it a `CONFLICT`, to read again. Without it the last write wins.
- **Many at once.** `createHosts`, `createCredentials`, `createTasks`,
  `deleteHosts`, `deleteCredentials`, `deleteTasks` and `queueMinionTasks`
  (one command on many sessions) do each item as its single form would,
  in order: the answer lists what was made and, for each item that failed,
  its index and code.

## Wiki pages

A page's body is Markdown. `createWikiDocument` takes it; after that,
`setWikiDocumentContent` writes it whole (`REPLACE`) or adds to its end or
start (`APPEND`, `PREPEND`), and `editWikiDocumentContent` replaces an exact
snippet of it. Both go through the page's live room, as an edit by the
key's owner: open editors see it at once, and `wikiDocumentMarkdown` reads
it back once the room saved it, a few seconds later. An image or a file
goes in two steps: upload it (`POST /api/v1/wiki/images` or
`/api/v1/wiki/files`, with the page's `documentId`), then put the `markdown`
the upload answered with in the body. A reference is a link,
`[text](logos://doc/<id>)` for a page (`host`, `hash` likewise), and a
credential a block:

````markdown
```logos-credential
{"id": "<credential-id>"}
```
````

A body with any other `logos://` link, or such a block that does not read,
is refused rather than written as dead text.

## Exports and imports

- `GET /api/v1/exports/credentials.csv` and `/api/v1/exports/hashes.csv`:
  the lists as CSV, with the same filters (`operationId` repeated for
  several, none for every operation of the caller's; `search`, `tag`, ...).
  The rows are counted in `X-Export-Rows`.
- `parseHostImport(text)`: the output of `ip a`, `ip ro`, `last` or
  Windows's `ipconfig /all` read into what `createHost` takes (interfaces,
  routes, logins, the host's name), each line marked with what was taken.

## Design notes

- **Why a key cannot manage credentials.** A script needs its owner's
  operations, not their account. A key that could set the password or mint
  agent keys would make a leaked script key a takeover that outlives the
  key; refusing those fields keeps a leak to what the key could already
  read and write, until it is deleted.
- **Why idempotency is a header.** Every create and queue goes through one
  endpoint: one rule there covers all of them, and the ones to come,
  without a request id on each mutation.
- **Why more than 500 rows is an error.** A shorter page than asked for
  reads as the whole list to a script that does not look at
  `hasNextPage`; an error is noticed.
