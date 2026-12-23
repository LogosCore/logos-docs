---
title: "Minion Build"
---

Factories build minions — and, with [bundle targets](#bundles-and-artifact-inputs)
*(draft)*, package or transform existing build artifacts into new ones (an
archive, a browser extension, an executable loader around position-independent
shellcode). What a factory can produce, and what each build needs,
depends on the factory: one builds Windows services and Linux binaries, another
only scripts, a third only bundles. So **each factory declares it**, as a **build schema** sent at
[registration](../module-lifecycle/#moduleregister), the same way a channel
declares its [connection schema](../minion-connection/). The app builds its
forms from the schema. Core validates what operators enter, adds the minion's
identity, connection settings and payload crypto keys (or, for a bundle, links
to its input artifacts and their descriptors), and asks
the factory to build.

```mermaid
flowchart LR
    F[Factory instance] -- "module.register: build schema" --> CORE[Core]
    OP[Operator] -- "target, commands, values, files, connections" --> CORE
    CORE -- "factory.build: + build id, keys, connections" --> F
    F -- "progress, result" --> CORE
    F -- "build files, artifact: core's links" --> CORE
    CORE -- "stores them" --> S3[(SeaweedFS)]
```

How to write one with the Go SDK is [Writing a
Factory](../../guides/writing-a-factory/).

Builds are **asynchronous**: the factory accepts a build at once, reports
progress while it works, and sends the result when it is done. A build can take
minutes, longer than a management action is allowed to run.

## The build schema

Declared in `module.register` under `build`:

```json
{
  "schema_version": "3",
  "version": 1,
  "channels": [
    {
      "module_name": "http", "num": 1, "versions": [3],
      "kinds": [
        {
          "kind": "reverse-call",
          "fields": [
            {
              "key": "method", "num": 1, "type": "enum", "label": "Method", "default": "POST",
              "options": [{ "value": "GET" }, { "value": "POST" }, { "value": "PUT" }]
            },
            {
              "key": "path_prefix", "num": 2, "type": "string", "label": "Path prefix", "default": "/",
              "description": "Every request path starts with it, e.g. /cdn/assets/ when the front forwards only that path.",
              "pattern": "^/[A-Za-z0-9._~!$&'()*+,;=:@%/-]*$", "max_length": 256
            }
          ]
        },
        {
          "kind": "reverse-persistent",
          "fields": [
            {
              "key": "path_prefix", "num": 2, "type": "string", "label": "Path prefix", "default": "/",
              "description": "The WebSocket's path starts with it.",
              "pattern": "^/[A-Za-z0-9._~!$&'()*+,;=:@%/-]*$", "max_length": 256
            }
          ]
        }
      ]
    },
    { "module_name": "dns", "num": 2, "versions": [1], "kinds": [{ "kind": "reverse-call" }] }
  ],
  "crypto": "aes-256-cbc-hmac-sha256",
  "fields": [
    { "key": "kill_date", "num": 1, "type": "datetime", "label": "Kill date", "group": "Limits", "order": 1 },
    {
      "key": "guardrails", "num": 2, "type": "enum_list", "label": "Run only if", "group": "Limits", "order": 2,
      "options": [
        { "value": "domain_joined", "label": "Domain-joined" },
        { "value": "no_debugger", "label": "No debugger attached" }
      ]
    },
    { "key": "debug", "num": 3, "type": "bool", "label": "Debug build", "default": false, "group": "Build", "order": 3 }
  ],
  "targets": [
    {
      "id": "windows-exe", "label": "Windows executable", "format": "exe",
      "platforms": ["windows/amd64", "windows/386", "windows/arm64"],
      "fields": [
        { "key": "icon", "num": 4, "type": "file", "label": "Icon", "accept": [".ico"], "max_size": 262144, "group": "Appearance", "order": 4 }
      ]
    },
    {
      "id": "windows-service", "label": "Windows service", "format": "exe",
      "platforms": ["windows/amd64"],
      "fields": [
        {
          "key": "service_name", "num": 5, "type": "string", "label": "Service name", "required": true,
          "pattern": "^[A-Za-z0-9_-]{1,64}$", "group": "Service", "order": 4
        }
      ]
    },
    {
      "id": "linux-elf", "label": "Linux binary", "format": "elf", "platforms": ["linux/amd64", "linux/arm64", "linux/arm"],
      "fields": [
        {
          "key": "goarm", "num": 8, "type": "enum", "label": "ARM version", "default": "7", "platforms": ["linux/arm"],
          "options": [{ "value": "7", "label": "ARMv7" }, { "value": "6", "label": "ARMv6" }, { "value": "5", "label": "ARMv5" }]
        }
      ]
    },
    {
      "id": "shellcode", "label": "Shellcode", "format": "bin",
      "platforms": ["windows/amd64", "linux/amd64"],
      "channels": [{ "module_name": "http", "versions": [3], "kinds": ["reverse-call"] }]
    }
  ],
  "commands": [
    {
      "id": "sleep", "op": 1, "label": "Sleep", "required": true,
      "description": "Changes how long the minion waits between check-ins.",
      "params": [
        { "key": "interval", "num": 1, "type": "duration", "label": "Interval", "required": true },
        { "key": "jitter", "num": 2, "type": "int", "label": "Jitter", "unit": "%", "min": 0, "max": 100, "default": 0 }
      ]
    },
    { "id": "exit", "op": 2, "label": "Exit", "required": true },
    {
      "id": "shell", "op": 3, "label": "Run a command", "default": true,
      "params": [{ "key": "command", "num": 1, "type": "string", "label": "Command", "required": true }]
    },
    {
      "id": "download", "op": 4, "label": "Download a file", "default": true,
      "params": [{ "key": "path", "num": 1, "type": "string", "label": "Path", "required": true }]
    },
    { "id": "screenshot", "op": 5, "label": "Screenshot", "targets": ["windows-exe"] }
  ],
  "error_codes_per_build": true,
  "error_codes": [
    { "code": 3, "label": "Its config does not read", "description": "The settings built into the minion are damaged: build it again." },
    { "code": 4, "label": "Past its kill date" },
    { "code": 2, "label": "Crashed", "description": "Go's own code for a panic: the minion's output says where.", "fixed": true }
  ]
}
```

| Field | Meaning |
|---|---|
| `schema_version` | Format of this structure: `"3"` (connection kinds, each with its own parameters, per channel; commands and their params numbered). `"1"` and `"2"` are no longer taken. |
| `version` | Version of the factory's parameter set, from 1. Raised when values saved against the previous set would build something else or fail: a field or target removed, renamed or given another meaning. Adding an optional field or a target does not need it. |
| `channels[]` | Required (at least one) when the schema has any `minion` target; omitted and refused on a pure-bundle schema: the channel kinds the minions can speak: `module_name`, the connection schema `versions` they read (1 to 16), and `kinds`; and `num`, the channel's number in a [minion config](#the-minion-config), 1 to 65535, once in the schema. |
| `channels[].kinds[]` | At least one, in the factory's order of preference: the [connection kinds](../channel-core-connections/#kinds-in-the-build-schema-and-in-builds) the minions support through that channel, each `kind` with optional `fields`, the factory's own [connection parameters](#connection-parameters) for a connection of that kind, in full. |
| `crypto` | Optional (refused on a pure-bundle schema). The payload crypto suite the minions implement. Core's, whose keys core generates for each minion: only `aes-256-cbc-hmac-sha256` (AES-256-CBC, then HMAC-SHA256 over the ciphertext) for now, and core refuses a registration with another suite without a dot (`validation_failed`). Or the factory's own, `<module_name>.<name>`, which the factory translates and makes the keys of ([Codecs](../minion-messages/codecs/)). |
| `envelope` | Optional (refused on a pure-bundle schema). How the minions write a message as plaintext: `cbor` (the default) or `json`, core's, or the factory's own, `<module_name>.<name>`, which it translates ([Codecs](../minion-messages/codecs/)). |
| `codec` | Required when the schema or a target names a suite or an envelope of the factory's own, refused otherwise: `growth` (percent, 100 to 400), `overhead` (bytes, 0 to 4096) and `timeout` (a duration, 100 ms to 30 s; 5 s by default), what the factory's [translation](../minion-messages/codecs/#a-builds-codec) may take. |
| `fields[]` | Shared build parameters. Field specs as in a [management manifest](../module-management/#fields), plus the [types below](#field-types-for-builds); one may be for some platforms alone ([Fields for some platforms](#fields-for-some-platforms)). When the schema has any `minion` target, `fields[]` are numbered (`num` required) and apply to `minion` targets alone; on a pure-bundle schema, `fields[]` apply to every `bundle` target and omit `num`. |
| `metadata[]` | Optional. Output metadata fields shared by every target's artifacts ([Artifact descriptor and metadata](#artifact-descriptor-and-metadata)); one may be for some platforms alone (`platforms`). Carry no `num`. |
| `targets[]` | What the factory can produce, at least one. |
| `commands[]` | Optional (refused on a pure-bundle schema). What the minions can do. Operators pick each minion build's [commands](#commands) from its target's. |
| `factory_commands[]` | Optional (refused on a pure-bundle schema). Commands the factory runs itself, never a minion, in every session of its minion builds ([Factory Commands](../factory-commands/)). |
| `error_codes[]` | Optional (refused on a pure-bundle schema). What the minions' exit codes mean: the factory's own [minion error codes](#minion-error-codes), for operators to look up. |
| `error_codes_per_build` | Optional, `false` by default (refused on a pure-bundle schema). Each build's minion exits with codes of its own, which core draws as it queues the build ([Codes per build](#codes-per-build)) and the request carries (`error_codes`), unless the operator turns that off. Needs an error code that is not `fixed`. |
| `failover` | Optional, `false` by default (refused on a pure-bundle schema). The minions honor a build's [failover settings](../channel-core-connections/#failover): they move between their connections on their own as those say. Without it the settings still reach the factory, which may ignore them; the build form says so. |
| `max_tasks` | Optional, `false` by default (refused on a pure-bundle schema). The minions' limit of tasks at once is the operators' to set: a build says how many (`max_tasks` in the request, under Commands in the build form), their `hello` says it, and core changes it live ([Max tasks](../minion-messages/tasks-and-results/#max-tasks)). Without it a build has no limit to set, and a minion runs as many as its factory made it (one at a time, say), which its `hello` may report but nothing changes. |
| `compression` | Optional (refused on a pure-bundle schema). The algorithms the minions inflate: `["deflate"]`, the one the protocol has. A build packs its messages with it unless the operator turns that off (`compression` in the request, Compress messages in the build form): core packs the items it sends the minion where that pays, and the minion may pack its own ([Compression](../minion-messages/wire-format/#compression)). Without it core packs nothing for its minions. |
| `persisted_sessions` | Optional, `false` by default (refused on a pure-bundle schema). The minions can claim a persisted session: built with a `session_id`, they claim it in their `hello` (see [Persisted sessions](../minion-messages/sessions/#persisted-sessions)). Operators can build such a minion from a session only for a factory that says so. |
| `minion_config` | Optional, `false` by default (refused on a pure-bundle schema). The factory wants each minion build's settings numbered, as a minion reads them: core sends a [minion config](#the-minion-config) with each minion build request (`minion_config`), numbered CBOR for the factory to use as it decides. Every minion schema numbers its channels, fields and connection parameters, so core can make one for any minion build. |
| `default_feedback_ignores[]` | Optional (refused on a pure-bundle schema). Feedback codes (e.g. `core.restart`) that new sessions of the factory's minion builds ignore by default. Seeded into each session's ignore rules when the session opens (copy-on-create): ignored entries are still kept and shown dimmed, and operators can remove any seeded rule per session ([Feedback](../minion-messages/sessions/#feedback)). |
| `dynamic_commands` | Optional (draft, refused on a pure-bundle schema; [Dynamic Commands](../dynamic-commands/)). `{ add, remove, remove_prepare }`: whether the factory's minions can load (`add`) and/or unload (`remove`) commands in live sessions by default, and whether `remove` calls `factory.commands.prepare` first (`remove_prepare`). Overridable per target and per command. |
| `hello_hook` | Optional (refused on a pure-bundle schema; [Hello Hook](../hello-hook/)). `{ enabled, required, rehello, timeout, api_scopes }`: runs `factory.hello` when a minion says `hello` so the factory can attach custom `data` bytes to `hello_response` and/or call core's [API](../factory-api/) with an `lgf_…` token. Overridable per `minion` target. |

A target:

| Field | Meaning |
|---|---|
| `id` | Identifier, unique in the schema, `^[a-z][a-z0-9_-]{0,62}$`. |
| `kind` | Optional: `"minion"` (the default when omitted) or `"bundle"` ([Bundles and artifact inputs](#bundles-and-artifact-inputs)). A `"bundle"` target wraps or transforms existing build artifacts and produces no minion of its own: it takes no channels, connections, keys, commands or `num` on its fields. |
| `label`, `description` | Shown in the UI. |
| `format` | What the artifact is: `exe`, `dll`, `elf`, `so`, `macho`, `dylib`, `bin` (raw shellcode), `ps1`, `php`, `js`, `zip`, `7z`, `iso`, `vhd`, `vhdx`, `html`, or another slug of the form `^[a-z0-9][a-z0-9_-]{0,62}$` ([canonical names](#artifact-descriptor-and-metadata)). Checked by form only, so a new format needs no protocol release; shown and filtered on, and the factory names the file. |
| `platforms[]` | Where the artifact runs, as `os/arch` with Go's names (`windows/amd64`, `linux/arm64`, `darwin/arm64`). `any` stands for either half: `any/any` for a script or an archive. Checked by form only, so a new platform needs no protocol release. |
| `platform_from` | Optional. The `key` of a `required: true`, `multiple: false` entry in `inputs[]` whose artifact's `platform` determines this build's `platform` ([Output platform derivation](#output-platform-derivation)). |
| `traits[]` | Optional. Capability and ABI traits guaranteed on every artifact of this target (`pic`, `export`, `service`, `browser`, …: [Artifact descriptor and metadata](#artifact-descriptor-and-metadata)). |
| `optional_traits[]` | Optional. Traits an artifact of this target may add at build time in [`factory.build.result`](#factorybuildresult) (`signed`, `debug`, `gui`, `console`, …), disjoint from `traits[]`. |
| `inputs[]` | Artifact input slots this target consumes ([Bundles and artifact inputs](#bundles-and-artifact-inputs)): 1 to 16 required on a `"bundle"` target, optional (0 to 16) on a `"minion"` target (e.g. a stager embedding another build). |
| `fields[]` | Parameters of this target only (added to `BuildSchema.fields` on `minion` targets, or on `bundle` targets of a pure-bundle schema); one may be for some of its platforms alone ([Fields for some platforms](#fields-for-some-platforms)). Carry `num` on `minion` targets; omit `num` on `bundle` targets. |
| `metadata[]` | Optional. Output metadata fields of this target's artifacts only, added to the schema's `metadata[]` ([Artifact descriptor and metadata](#artifact-descriptor-and-metadata)); one may be for some of its platforms alone (`platforms`). Carry no `num`. |
| `channels[]` | Optional (`minion` targets only; refused on `bundle` targets). Narrows the factory's `channels` for this target, to channel kinds, `versions` and connection `kinds` (names only) the factory lists. The connection parameters stay the factory's. |
| `opens[]` | Optional (`minion` targets only; refused on `bundle` targets). Narrows what this target's tunnel commands open (their `opens[]`), for a platform that has less: a Linux build has no named pipes. Empty: all of them. |
| `crypto`, `envelope` | Optional (`minion` targets only; refused on `bundle` targets). Replace the schema's for this target's builds ([Codecs](../minion-messages/codecs/)): one factory may build a minion in a compiled language and one in a script. A target whose codec is not core's CBOR with core's suite connects through no [agentless](../agentless-channels/) kind: core refuses such a build. |
| `default_feedback_ignores[]` | Optional (`minion` targets only; refused on `bundle` targets). Additional feedback codes ignored by default on new sessions of this target, merged with `BuildSchema.default_feedback_ignores[]`. |
| `dynamic_commands` | Optional (draft, `minion` targets only; refused on `bundle` targets; [Dynamic Commands](../dynamic-commands/)). `{ add, remove, remove_prepare }`: overrides the schema's defaults for commands on this target. |
| `hello_hook` | Optional (`minion` targets only; refused on `bundle` targets; [Hello Hook](../hello-hook/)). `{ enabled, required, rehello, timeout, api_scopes }`: replaces `BuildSchema.hello_hook` for builds of this target (`{ "enabled": false }` opts the target out). |

- Core validates the schema at registration (structure, limits, defaults
  against their own specs) and refuses a registration whose schema is invalid
  (`validation_failed`). Only factories may declare `build`; a registration
  without it clears the stored one. factory-core runs the same check before it
  starts, and does not start with an invalid schema.
- Field keys are unique across a target's effective fields (`BuildSchema.fields`
  plus `target.fields` where shared fields apply, or `target.fields` alone on a
  `bundle` target of a mixed schema).
- Every `minion` target build field (`file` ones included) and every connection
  parameter has a `num`, its key in a [minion config](#the-minion-config), 1 to
  65535, and every `channels` entry its own, unique in the schema: core refuses
  a minion schema missing one, whether the factory's minions read numbers yet or
  not. A number names one key across the shared fields and every `minion`
  target's own, and across a channel's kinds' parameters, and a key numbered in
  two places has the same number in both. Like a command's `op`, a number once
  given stays its field's. On a `bundle` target's `fields` (and on
  `BuildSchema.fields` of a pure-bundle schema), `num` is omitted and refused.
- Target and command ids are unique (`^[a-z][a-z0-9_-]{0,62}$`); a target's `format` takes `^[a-z0-9][a-z0-9_-]{0,62}$`. Platforms are `os/arch` in lowercase letters and digits, each half
  up to 31 characters, unique in their target.
- A field's `platforms` take the same form, up to 16, once each, and each one
  matches a platform its builds can be for: a target field's, one of its
  target's; a shared field's, one of any target's. Only a build's fields have
  them: a connection parameter or a command's param with `platforms` is
  refused.
- Channel kinds are unique, each with its `versions` unique and from 1. A
  target's `channels` name only kinds and versions the factory lists.
- Suites and envelopes are slugs (`^[a-z0-9][a-z0-9._-]{0,62}$`): one without a
  dot core implements, one with a dot the factory's own, its `module_name`
  first (another module's is refused).
- A command's `targets` name only `minion` targets of the schema, once each
  (naming a `bundle` target is refused, and an empty `targets` list
  means every `minion` target).
- `default_feedback_ignores` entries are non-empty feedback codes
  (`^[a-z0-9_.-]+$`, up to 64 bytes), unique in each list and up to 32 per
  effective target (schema and target merged). They match by code only (no
  free-text messages) and are snapshotted onto each build when queued, so
  updating a factory's schema never changes rules on existing sessions.
- `hello_hook` takes `timeout` between `100ms` and `30s` (`5s` by
  default) and `api_scopes` from the known [permission scopes](../factory-api/#permission-scopes)
  without duplicates; when `enabled` is `false`, setting `required`, `rehello`,
  `timeout` or `api_scopes` is refused.
- Labels are up to 120 characters and descriptions up to 1,000, as in a
  management manifest.
- The build schema belongs to the **factory kind** (`module_name`), and each
  instance declares its own: two releases of a factory can declare
  different schemas under one `version`. The kind's **latest** schema, the
  one the build form and core's checks of a new build follow, is a
  registered instance's (a stopped one's only when none is registered), one
  that is not a [development instance](../module-lifecycle/#moduleregister)
  (only when none other is), the highest `version`, then the newest
  factory version (semver; one that is not, such as `dev`, last), then the
  first instance id. A build keeps
  the schema of the instance that took it
  ([Build records](#build-records-and-minions)).

Limits: 32 targets, 64 fields per target (shared ones included where they apply), 64 metadata
fields per target (shared ones included), 32 traits per target
(`traits` and `optional_traits` together), 16 input slots per target (up
to 32 items in a `multiple` slot and 32 distinct input builds or files per build), 1 to
16 platforms per target, 1 to 16 channel kinds with 1 to 16 versions each (0 on
a pure-bundle schema), 32 connection parameters per connection kind
(`channels[].kinds[].fields`), 256 commands, 256 factory commands, 32 params
per command or factory command, 32 `default_feedback_ignores` per effective target.

### Connection parameters

A channel's [connection schema](../minion-connection/) says how to **reach**
the channel. It says nothing about how a minion family **uses** it: a
channel over HTTP may accept any method on any path, so which method a minion
sends, and under which path, is the minion's choice. An operator may need to set that per
connection, for example when a CDN forwards only `/cdn/assets/*` to the channel.

A factory declares such parameters as the `fields` of a connection kind of a
`channels` entry: each kind its own, in full (a WebSocket has one handshake,
so a `reverse-persistent` kind over one needs no `method`). They are field specs like any
other, set **per connection**: the build holds one set of values for each
[connection](#connections) the minion is given, by its kind.
In the build request, each connection's settings come as an endpoint export,
next to these values with defaults filled in (see [`factory.build`](#factorybuild)).

A parameter may reuse a key of the channel's schema: the two never mix, since
the minion reads each from its own place. In a [minion config](#the-minion-config)
a parameter goes by its `num`, the channel's settings by the channel's own.

### Field types for builds

A build schema's fields, connection parameters, command params and factory
command params use the shared [field types](../field-types/), including
`credential` and `credential_list` (the operation's credentials, of the types
`accept` names; the factory gets them in the request's `credentials`, a
command's minion in the task's arg: [Credentials](../credentials/)), plus three
a build schema alone takes ([which types
where](../field-types/#which-types-where)): `file` (a build field's [build
file](#build-files), or a command's or factory command's task file), and, for
command params only, `stream` and `structured` (`structured` on factory
commands too). In the UI, `datetime` is a date and time picker, `enum_list`
a set of checkboxes, and `file` an upload or a choice from the operation's
build files.

In a command's `params`, a `file` value is not a build file: it is a file the
operator uploads to core for the task (a [task
file](../task-results-and-actions/#task-files)), and the minion gets it in a [transfer from
core](../minion-messages/file-transfers/#core-sending-a-file). Task file
uploads are capped by core's `MINION_FILE_MAX_SIZE` (2 GiB by default), and a
param's `max_size` narrows that further when set. In the command form, the param is a file picker:
the file goes to core as soon as it is picked, with its progress, and Run
queues the task with its id. A command line for a command with a file
param, typed without it, opens the form.

A command's `params` may instead take a `stream`: the file's name, a
`string`. The minion gets the file [streamed from
core](../minion-messages/file-transfers/#streaming-a-file-to-a-minion) as its uploader
sends it, of any size, nothing kept (see
[`upload_stream`](../task-results-and-actions/#upload_stream)). A command
takes one `file` or `stream` param at most, with no default. A stream may be
optional: given no name (a file uploaded with curl, which says none), core
names it by the last part of the task's `path` arg, and refuses a task whose
path names no file. In the command form it is a file picker: a file picked
there goes from the browser once the task is queued; none picked, it goes
with curl from the task's view.

#### Structured values

A command's (or a factory command's) `params` may take a `structured` value:
a value the flat types cannot hold, such as a list of objects or a nested
configuration. It is taken as JSON and goes to the minion as its CBOR form,
inside the task
([Arguments](../minion-messages/tasks-and-results/#tasks)): a minion reads it
with the CBOR it reads every message with.

| Type | JSON value | Rules |
|---|---|---|
| `structured` | any JSON value but `null`: object, array, number, string, boolean | `format`: what the value is, checked (below); `max_size`: the largest value, in bytes of its CBOR form, 1 to 64 KiB (64 KiB without one). |

- **Command params only.** A build's fields, connection parameters,
  management properties and action params refuse it: a value for a minion's
  task is what it is for.
- **`required`** means a value must be given. A **`default`** is a JSON
  value that passes the param's own rules; core puts it in, as any default.
- **JSON to CBOR.** An object becomes a map with text keys (key order is not
  kept), an array an array, a string text, a boolean `true` or `false`. A
  number written without a fraction or an exponent that fits in 64 bits
  becomes an integer, any other a float (64-bit). `null` is refused, inside a
  value too: absent is how a value says nothing. Nested at most 12 deep,
  its top level counted: a minion's decoder takes 16 levels
  ([Limits](../minion-messages/wire-format/#limits)), and the message, its
  items, the task and its args take 4.
- **In the app.** The command form edits it in a JSON editor, which shows
  core's problem at its place; a format may bring an editor of its own. A
  command line takes it as JSON after `key=`, quoted as any value with
  spaces; one typed without it opens the form. The task's view shows the
  value as JSON.

`format` names what a `structured` value is. Unlike a string's
[format](../module-management/#fields), a UI hint never checked, core checks
a structured value against its format, and refuses a schema whose
`structured` param names a format it does not know: a factory can declare
only what core can check, and a minion gets only values its format allows.
Each format is one row here, its JSON value and its rules. The CBOR form is
the value's own, except where a format says otherwise.

| `format` | Value | Checked |
|---|---|---|
| none | any JSON value | size and depth alone |
| `connection` | one connection, as a build's (without `name` or credentials): `{"channel", "kind", "version"?, "params"?, "values"?, "failover"?, "max_message"?}`, `params` the channel's fields for the kind and `values` the factory's connection parameters for the channel and kind, both by key; `failover` `{"auto"?, "fail_after"?}` | a channel core knows and a kind it carries; `params` against the channel's fields (credential fields take no value), `values` against the factory's connection parameters (no credentials), `version` filled with the channel's current connection schema version when omitted; `max_message` at most 768 KiB; `"name"` refused; on `edit_connection`, an edit that changes nothing refused |
| `reg_value` *(draft)* | a Windows registry value: `{"type", "data"?}`, where `type` is `"sz"`, `"expand_sz"`, `"multi_sz"`, `"dword"`, `"dword_be"`, `"qword"`, `"binary"` or `"none"` | no other keys; for `"sz"` and `"expand_sz"`, `data` is a string without NUL (`\u0000`, default `""` when omitted); for `"multi_sz"`, `data` is an array of strings without NUL; for `"dword"` and `"dword_be"`, `data` is an integer `0` to `4294967295` or a decimal / `0x…` hex string in that range; for `"qword"`, `data` is an integer `0` to `18446744073709551615` or a decimal / `0x…` hex string in that range; for `"binary"` and `"none"`, `data` (optional when empty) is an even-length hex string or `{"$bytes": "<base64>"}`; CBOR form within `max_size` |

**The `connection` format** hands a minion a connection to take on (a
command that adds one, or changes one, say). Core checks it as a build's
connection (save that a connection handed to a minion has no `name` and
carries no credentials) and sends the minion its numbered form, the one a
hello's [`connections`](../minion-messages/sessions/#hello) and a
`connection_update` carry: `{1: channel, 2: kind, 4: version, 5: params, 6:
values, 7: failover, 8: max_message}` (key 3 is unused), params and values by
their fields' numbers, defaults filled in
([`edit_connection`](../task-results-and-actions/#edit_connection)'s goes as a
patch: what changed of the connection it replaces). Names are for operators,
numbers for the minion, as everywhere a minion reads settings. Command params
only, as any `structured`. In a session's command form it is a connection's
form, as a build's connection has: its channel and kind, every setting of the
channel for the kind and every connection parameter of the factory, set or
not, and its failover. One of the session's connections (the one a
`connection` int param of the same command picks, as it is picked) or **From
saved endpoint…** fills it, and **Edit as JSON** shows its value as text.

**The `reg_value` format** *(draft)* hands a minion a typed Windows registry
value for [`set_reg_value`](../task-results-and-actions/#set_reg_value). Core
checks `type` and `data`, parses integer and hex/base64 forms so the minion
needs no text parser, and sends the minion its numbered CBOR form
(`protocol.RegValueArg`, `protocol.ArgRegValue`):

```cddl
reg-value-arg = {
  1: uint,              ; type: Win32 REG_* (none 0, sz 1, expand_sz 2,
                        ;   binary 3, dword 4, dword_be 5, multi_sz 7,
                        ;   qword 11)
  ? 2: tstr / [* tstr] / uint / bstr,  ; data: tstr for sz and expand_sz,
                        ;   [* tstr] for multi_sz, uint for dword, dword_be
                        ;   and qword, bstr for binary and none
}
```

In a session's command form and in the [registry
browser](../registry-browser/), it renders as a registry value editor: a type
picker (`REG_SZ`, `REG_EXPAND_SZ`, `REG_MULTI_SZ`, `REG_DWORD`, `REG_QWORD`,
`REG_BINARY`, `REG_DWORD_BIG_ENDIAN`, `REG_NONE`), a matching value input
(text, one-per-line list, decimal/hex integer, or hex bytes), and **Edit as
JSON**.

More formats come as rows of this table, each with core's checks and, when
it needs one, the app's editor.

### Fields for some platforms

A build field, shared or a target's, may apply to builds for some platforms
alone: `platforms`, `os/arch` as a target's, where `any` stands for either
half (`any/arm`: every 32-bit ARM). Empty, it applies to every platform. An
`any` in a build's own platform is matched by `any` alone: a field for
`linux/arm` does not apply to a build for `linux/any`.

```json
{
  "key": "goarm", "num": 8, "type": "enum", "label": "ARM version", "default": "7", "platforms": ["linux/arm"],
  "options": [{ "value": "7", "label": "ARMv7" }, { "value": "6", "label": "ARMv6" }, { "value": "5", "label": "ARMv5" }]
}
```

For a build on another platform the field does not exist: the build form
shows it once one of its platforms is picked, core refuses a value given for
it elsewhere (`values.goarm: only for linux/arm`) and fills in no default, and
neither the request nor the [minion config](#the-minion-config) carries it.
A `required` one is required only where it applies. Its `num` is its own all
the same, as every field's. Commands can differ by platform the same way
([Commands for some platforms](#commands-for-some-platforms)); when
the platforms differ in their channels, a target per platform says it.

The protocol's `BuildSchema.PlatformFields(target, platform)` gives the
fields a build takes, the ones core checks and fills in; `FieldSpec.OnPlatform`
says whether one applies.

### Commands

A minion can do only what was built into it. The factory declares what its
minions **can** do as `commands`, and the operator picks what **this** minion
does when they build it: a minion built for one job carries nothing more.

| Field | Meaning |
|---|---|
| `id` | Identifier, unique in the schema, `^[a-z][a-z0-9_-]{0,62}$`, and not `help`, `connect`, `disconnect`, `max_tasks`, `load` or `unload`. Builds, core and operators name the command by it. |
| `op` | The command's number, unique in the schema, 1 to 65 535: what a [task](../minion-messages/tasks-and-results/#tasks) names it by on the wire. Optional (`0`) on a `composite` command with no op of its own ([Task Outsourcing](../task-outsourcing/)). |
| `label`, `description` | Shown in the UI. |
| `targets[]` | Optional. Narrows the command to these `minion` targets; empty means every `minion` target (`bundle` targets refused). |
| `platforms[]` | Optional. Narrows the command to builds for these platforms (`os/arch`, either half `any`), as a build field's `platforms` ([Commands for some platforms](#commands-for-some-platforms)); empty means every platform of its targets. |
| `default` | Picked in a new build until the operator unpicks it, and what a build that names no commands gets. |
| `required` | In every build of its targets: the minion cannot run without it (`sleep`, `exit`), so the operator cannot leave it out. |
| `legacy` | Optional. A command the factory's minions no longer get, kept for the builds that have it ([Legacy commands](#legacy-commands)): never `default` or `required`, and no new build picks it. |
| `params[]` | What a task of the command takes: field specs as in a management action, plus `credential`, `credential_list`, `structured`, and `file` or `stream` (a [task file](../task-results-and-actions/#task-files) or streamed file, sent to the minion with the task: one `file` or `stream` at most, with no default). Each param going to the minion has a `num`, unique in the command, 1 to 65 535: what a task names the arg by on the wire. `num` is omitted (and refused) on a param core adds to every command of its [action](../task-results-and-actions/) (e.g. a tunnel's `front`, `port`, `host`, `to`, `stop_idle`, `cap`, …), on a `composite` command with no `op` of its own (which also takes no `stream`), and on `params` paired with `wire_params`. A param may apply only by another's value ([`when`](../module-management/#fields), one of core's included: a tunnel command's `timeout`, say, with any front but `terminal`) and be `advanced` (under the form's More options). |
| `result` | Optional. What its task's `data` is: one of core's [results](../task-results-and-actions/) (`dir_listing`), its shape and view. Without one, the `data` shows as raw JSON. A name core does not know refuses the schema. |
| `action` | Optional. What core can ask the command to do itself: one of core's [actions](../task-results-and-actions/) (`list_dir`). The command takes the action's params, gives every other param a default, and has the result the action needs. A name core does not know refuses the schema. |
| `opens[]` | Optional, a [tunnel](../minion-messages/tunnels/#the-tunnel-commands) command's alone: what its minion opens, and how, each once: `tcp`, `udp` (UDP associations, a UDP listener), `icmp` (a [VPN front](../vpn-front/)'s pings); a `tunnel`'s `unix`, `pipe` (a forward to a path), `source` (from an address of its host), `tls` (TLS to the destination), `process` (a terminal's process) and `accept` (SOCKS5 `BIND`); none said, `tcp` alone. A target narrows it (its `opens[]`). Core opens nothing else through it, and offers only the params it opens. |
| `serves[]` | A [delegate](../minion-messages/delegation/#the-delegates-tasks) command's alone, required there (action `delegate` or `reverse_delegate`): the channel kinds its minions serve for other minions, each `{module_name, versions, kinds}` as `channels` names them, 16 at most, each channel kind once. `delegate` serves bind kinds, `reverse_delegate` reverse ones; never an agentless kind. Such a command names its own `kinds`, never `bind-call`. A factory that serves other kinds on another target declares another command (`targets`). |
| `kinds[]` | Optional. The [connection kinds](../../module-types/#connection-kinds) the command works over, each one the factory's minions use with some channel; empty means every kind. For a command that does not work, or not well, over the others (an interactive shell needs both sides speaking at once): core refuses its task on a session whose minion uses another kind, saying which. The build form's command list, the factory's page and `help` say where it works; the console's command line marks one the session's minion cannot take where it is ("switch first"). |
| `composite` | Optional ([Task Outsourcing](../task-outsourcing/)). `true`: the factory's code (`factory.compose`) runs the session's other commands as subtasks before and after the command's own `op`, or in its place when `op` is omitted. Not with `opens`, `serves`, `preprocess` or `postprocess`. |
| `uses[]` | Required with `composite`, refused without ([Task Outsourcing](../task-outsourcing/#a-composite-command)): the commands its subtasks may run, by `id`, each with an `op` and on every target and platform the composite is on. |
| `preprocess`, `postprocess` | Optional ([Task Processing](../task-processing/)). `true`: the factory's code runs before the task goes to the minion (`factory.preprocess`), preparing its wire args and files, and/or after the minion's `done` part arrives (`factory.postprocess`), turning what the minion returned into the task's output, data and files. Not with `composite`, `opens` or `serves`. |
| `wire_params[]` | Optional, with `preprocess` alone ([Task Processing](../task-processing/#declaring-preprocess-and-postprocess)). When what the operator fills in (`params`, which then carry no `num`) differs from what the minion reads on the wire: field specs numbered 1 to 65 535, one `file` at most, no `stream`. |
| `api_scopes[]` | Optional, with `preprocess`, `postprocess` or `composite` alone (draft, [Factory API Access](../factory-api/#permission-scopes)). Permission tags (`session:read`, `build:read`, `hosts:write`, `credentials:write`, `hashes:write`, `wiki:write`, …) granting the factory's task calls a short-lived `api_token` (`lgf_…`) for core's API in the session's operation. |
| `dynamic_commands` | Optional (draft, [Dynamic Commands](../dynamic-commands/)). `{ add, remove, remove_prepare }`: overrides the target's and schema's dynamic command policy for this command alone. Refused on an op-less `composite`; `remove: true` is refused on a `required` command, and `add: true` on a `legacy` command. |
| `row_actions[]` | Optional, when `result` is `table` alone ([`table`](../task-results-and-actions/#table)). Up to 16 follow-up actions `{ id, label, command, mode, params: [{ param, column \| columns }] }` offered on each row of the table, prefilling (`"prefill"`, default) or immediately queuing (`"run"`) `command` with values from the row's cells; hidden when the session does not have `command`. |

- A build's commands are the ones picked, the required ones of its target
  and platform and everything any picked `composite` command `uses`
  (transitively) among them, in the schema's order, omitting any `composite`
  with no `op` of its own (`BuildSchema.PickCommands`). Among commands with one
  [action](../task-results-and-actions/#running-an-action), that order is
  the factory's preference: core runs the first when it starts one itself
  and the operator picked none. A build that leaves `commands` out (or sends
  `null`) gets the `default` and `required` ones of its target and
  platform (plus what any default composite uses); one that sends an empty list
  gets the required ones only.
- The factory builds those in and no others: what the minion starts with is its
  build's `commands`. A factory that cannot build one in fails the build. When
  the target supports [dynamic commands](../dynamic-commands/) and the build
  keeps `command_loader` on, commands with `add: true` or `remove: true` can be
  loaded or unloaded later in a live session.
- `help` is core's own command, in every session's console: it lists the
  session's commands with how each is typed, or (`help <command>`) one
  command's params. Core answers it when it is queued and keeps it as a
  finished task (its answer as text); it never goes to a minion. The web
  app shows its task as the session's commands, searched by any of their
  words, each opened to its description, usage and params (type, default,
  range, values, when it applies), and put on the command line from there. `connect` and `disconnect` are
  core's too, in the console of a session whose connection is
  `bind-persistent`: they open and close its target's connection
  ([Connections](../channel-core-connections/#bind-persistent-connections-opening-and-closing)),
  kept as tasks. `max_tasks` is core's too, in the console of a session
  whose build's factory declares `max_tasks` and whose minion said its
  limit: `max_tasks <max>` sets how many tasks the minion runs at once, as
  the session's Tasks do ([Max tasks](../minion-messages/tasks-and-results/#max-tasks)).
  `load` and `unload` are core's too (draft, [Dynamic Commands](../dynamic-commands/)),
  in the console of a session whose build includes the command loader: they
  add and remove commands in the live session. A schema that declares any of
  core's own commands is refused (`protocol.IsCoreCommand`), and factories do
  not implement them.
- A console line that starts with `/` (`/fx`, the prompt's effect) is
  **the console's own**, run in the browser for the operator typing it:
  never a task, so no minion and no session's history sees it, and no
  command can be one, since a command's `id` starts with a letter.
- **A task names its command by `op` and its args by their params' `num`**
  ([Tasks](../minion-messages/tasks-and-results/#tasks)), so a minion needs
  no command or param names: it dispatches on numbers the factory compiled
  in. Operators, core and the API keep using `id` and `key`; core puts the
  numbers in when it sends the task.
- An `op` or `num`, once given, belongs to that command or param: minions
  already built read it. Never move one or give it to another; a command or
  param that goes leaves its number unused.
- A command may declare **`preprocess` and `postprocess`** (with optional
  `wire_params`): the factory's code prepares what goes to the minion before
  the task is queued for it, and shapes what comes back into the task's
  output, data and files, without running subtasks ([Task
  Processing](../task-processing/)).
- A command may be composite (`composite`, `uses`): the factory's code
  runs the session's other commands as subtasks before and after the
  command's own op, or in its place for a command with no `op`, which never
  reaches the minion ([Task Outsourcing](../task-outsourcing/)).
- A factory may also declare **factory commands** (`factory_commands`),
  which it runs itself: every session of its
  builds has them, and no build picks one or carries it ([Factory
  Commands](../factory-commands/)).
- A command removed or renamed needs a new `version`, like a field. Adding
  one does not, a required one included: core adds it to every build of its
  targets. Nor does marking one `legacy`, the way to retire or rename a
  command without one.

#### Commands for some platforms

A factory may build a command into its minions for some platforms alone: a
command its code has for Windows and not for Linux, say, in a target that
builds for both. The command says so with `platforms`, by the rules of a
build field's ([Fields for some platforms](#fields-for-some-platforms)):
`os/arch`, either half `any` (`windows/any`: every Windows build), and an
`any` in a build's own platform matched by `any` alone.

```json
{ "id": "keylog", "op": 9, "label": "Keylogger", "platforms": ["windows/any"] }
```

- **Each platform is one its builds can be for**: it matches a platform of
  one of the command's targets (of every target, when it names none). Core
  refuses anything else at registration.
- **For a build on another platform the command does not exist.** The build
  form offers it once one of its platforms is picked, and a pick the
  platform no longer has goes when the platform changes. Core refuses it in
  a build for another platform (`commands[2]: "keylog" is only for
  windows/any`), and the factory's own check does too.
- **`default` and `required` hold where it applies.** A build that names no
  commands gets the default and required ones of its target and platform,
  and a required command is required only on its platforms.
- **A composite command's `uses`** are each on every target and platform the
  composite is on ([Task Outsourcing](../task-outsourcing/#a-composite-command)):
  one whose subtask could run a command its build lacks is refused at
  registration.
- **Nothing after the build changes.** The request, the minion config and a
  session carry the build's commands, whichever they are: a console, `help`
  and core's actions see what the build has.
- **`version`.** Taking platforms from a command takes it from those
  builds, as removing it does: it needs a new version. Giving a command
  more platforms does not, as adding a command does not.

A platform still differs from another in its channels only by a target of
its own: commands and fields can differ by platform, channels and a
target's `opens` by target.

#### Legacy commands

A factory that retires a command, or renames it, keeps the old one in its
schema marked `legacy`, with its `id`, `op` and params as they were, and
declares the new one with an `id` and an `op` of its own: minions already
built run the old op, and new ones the new.

- **No new build picks it.** The build form does not offer it, and a build
  request that names it is refused ("`switch` is legacy: only the builds
  that have it keep it"). A build made again from one that has it leaves it
  out and takes the commands of its action that are not legacy (with an
  action) in its place. A composite command does not use one.
- **The builds that have it keep it.** Their sessions' consoles, `help`
  and command forms list it, marked legacy, and its tasks run as before.
- **It serves no action.** Core and the web app never run it for one: no
  view's item, navigation or session button (Browse files, Switch to,
  Edit) picks it, nor does core when it starts an action itself. Its
  `action` stays declared, and a task of it, typed in the console, does
  what it always did.

### Minion error codes

A minion that stops on an error (a config it cannot read, no connection it
can use) has nobody to tell but its exit code. `error_codes` (optional) says
what the factory's minions mean by theirs, so an operator who sees a minion
exit with 3 looks up what 3 is. Each one:

| Field | Meaning |
|---|---|
| `code` | 1 to 255, once in the schema: an exit code every OS keeps whole (a Unix process's is a byte). 0 is success and never one. With `error_codes_per_build`, the default: what a build that draws none exits with. |
| `label` | Required: what it means, in a few words (120 characters at most). |
| `description` | Optional: more, such as when it happens and what to do (1000 characters at most). |
| `fixed` | Optional, with `error_codes_per_build` only: the code is the same in every build. |

A factory may declare a runtime's own codes too, to say what they mean for
its minions: Go exits with 2 on a panic, and shells report a process a
signal killed as 128 and the signal's number (137 for `SIGKILL`). A code,
once given, keeps its meaning: minions already built exit with it.

#### Codes per build

With `error_codes_per_build`, each build's minion exits with codes of its
own: two builds of the factory exit with different codes for the same
error, and an exit code says nothing of the factory that made the minion.
As it queues a build, core draws an exit code for every declared code that
is not `fixed`, at random from 3 to 255, none twice and none a fixed code. 0
is success, 1 every runtime's generic failure and 2 Go's panic: a factory
whose minions use them declares them fixed. The pool takes every code from 3
to 255, those shells also report among them (126 and 127, and 128 and a
signal's number). The request carries the drawn codes (`error_codes`,
[below](#factorybuild)), and the factory builds them into the minion. An
operator can turn that off for a build (Unique error codes in the build
form, `unique_error_codes` in its JSON): the request then carries none, and
the minion exits with the declared codes.

- `fixed` is for a code the minions cannot change: a runtime's own, or one a
  library exits with. Core draws none for it, and never draws its number for
  another code.
- The schema needs a code that is not fixed, and room in the pool for every
  one: 253 codes, less the fixed ones among them. Core refuses a schema
  otherwise (`validation_failed`).
- A factory that starts declaring `error_codes_per_build` raises its
  `version`: an instance of the previous version would ignore the codes, and
  is never offered a build that carries them.
- The codes are no part of the [minion config](#the-minion-config): the error
  they most often report is a config the minion cannot read.

Core keeps each build's codes with the build, as the factory's were when it
was queued: the Minion error codes card on the build's Overview lists what
its minion exits with, and says when they were drawn for it. The factory's
page under Modules shows the declared codes, the fixed ones marked. Core does
nothing else with them for now. They are not the [error codes](#error-codes)
a failed build carries, which say why the build failed.

A factory of Go minions might declare these five, each build drawing its
own but for the fixed 1 and 2:

| Code | Label |
|---|---|
| 1 | Could not start: for a reason without a code of its own (the minion's log says which). Fixed. |
| 2 | Crashed: Go's own code for a panic no task recovered, or a fatal error of the Go runtime. Fixed. |
| 3 | Its config does not read |
| 4 | Built without core's keys |
| 5 | No connection it can use |

### Artifact descriptor and metadata

Every build artifact carries a **self-describing descriptor** — its `format`,
`platform` and `traits` — and optional typed **`metadata`** values produced by
the factory when it compiled or rendered the artifact (for example exported DLL
symbols, a per-build mutex or named-pipe identifier, a PE import hash, an entry
offset, a code-signing subject, or a generated stager secret). Both live on the
`artifact` object itself, from `factory.build.result` through core's stored
record, GraphQL and [`GET /api/factory/tasks/:task/build`](../factory-api/#reading-the-session-and-its-build).

```json
{
  "id": "windows-dll",
  "label": "Windows DLL",
  "format": "dll",
  "platforms": ["windows/amd64", "windows/386"],
  "traits": ["export"],
  "optional_traits": ["signed", "debug"],
  "metadata": [
    { "key": "exports", "type": "string_list", "label": "Exports", "required": true },
    { "key": "mutex", "type": "string", "label": "Mutex", "group": "Indicators", "order": 1 },
    { "key": "signer", "type": "string", "label": "Signer", "group": "Signature", "order": 2 },
    { "key": "invocation", "type": "string", "format": "multiline", "label": "Invocation", "order": 3 }
  ]
}
```

And in [`factory.build.result`](#factorybuildresult) when the build succeeds:

```json
{
  "filename": "WinTelemetry.dll",
  "size": 184320,
  "sha256": "28afe4a10a4a7d593623dcd1eee11f519b056d2bfdda4c7b0bd7a57fc3a5fc8b",
  "media_type": "application/vnd.microsoft.portable-executable",
  "format": "dll",
  "platform": "windows/amd64",
  "traits": ["export", "signed"],
  "metadata": {
    "exports": ["StartTelemetry"],
    "mutex": "Global\\mtx_42b9c1",
    "signer": "CN=Example Corp",
    "invocation": "rundll32.exe WinTelemetry.dll,StartTelemetry"
  }
}
```

#### Canonical `format` names

`format` is checked by slug form (`^[a-z0-9][a-z0-9_-]{0,62}$`) so a custom format
needs no protocol release. Modules use these canonical names (`protocol.Format*`)
wherever one fits so that filters, API callers and downstream tooling agree on
what an artifact is:

| Group | Canonical `format` slugs |
|---|---|
| Native binaries and code | `exe`, `dll`, `elf`, `so`, `macho`, `dylib`, `bin` (raw position-independent shellcode) |
| Scripts and web containers | `ps1`, `php`, `js`, `py`, `sh`, `bat`, `html` (each concrete language rather than a generic `script`) |
| Packages, disk images, installers and archives | `zip`, `tar-gz`, `7z`, `rar`, `msi`, `iso`, `vhd`, `vhdx`, `crx`, `xpi`, `dmg`, `deb`, `rpm` |

#### `platform` and `traits`

- **`platform`** on `artifact` is the build's `platform` (`windows/amd64`,
  `windows/any`, `any/any`). `factory-core` fills `format` (from `target.format`)
  and `platform` (from `request.platform`) automatically; core checks them when
  given and fills them in when absent. For builds recorded before artifacts
  carried them, core synthesizes `format` from the build's stored schema and
  `platform` from `Build.platform`.
- **`traits` and `optional_traits`** are slugs (`^[a-z][a-z0-9_-]{0,62}$`),
  unique within each list and disjoint from each other, up to 32 per target in
  all:
  - `traits` hold on **every** build of the target (known from the schema
    before building).
  - `optional_traits` are traits a build of the target **may** report at build
    time (`factory.Result.Traits` → `artifact.traits`), depending on the
    build's values (for example `signed` only when a signing credential was
    given, or `debug` on a debug build).
  - Any trait reported in `factory.build.result` outside
    `target.traits ∪ target.optional_traits` fails validation (`invalid_result`
    in `factory-core`, `validation_failed` in core). Core stores
    `artifact.traits` as the deduplicated union `target.traits ∪ result.traits`
    in target-declaration order (`traits` first, then `optional_traits`).

#### Declaring and validating `metadata`

A factory declares output metadata fields with [`FieldSpec`](../field-types/)
in `BuildSchema.metadata` (shared by all targets) and `BuildTarget.metadata`
(target-specific):

- **Keys and platforms.** Keys are unique across `BuildSchema.metadata` and
  each target's `metadata` (a separate namespace from input `fields`, so a
  target with an optional `mutex` input may also report the effective `mutex`
  in `metadata`). `platforms` narrows a metadata field to builds for matching
  platforms, by the same rules as [input fields](#fields-for-some-platforms)
  (`BuildSchema.PlatformMetadata(target, platform)`).
- **No `num`.** Minions never read build results, so `num` is omitted and
  refused on metadata field specs, as on `factory_commands` params and
  management `status` fields.
- **Types and constraints.** Metadata fields take `string` (including `format`:
  `multiline`, `path`, `user_agent`, `media_type`, `timezone`), `int`,
  `number`, `bool`, `enum`, `duration`, `bytes`, `url`, `datetime`, `secret`,
  `string_list`, `string_map` and `enum_list`. `file`, `stream`, `credential`,
  `credential_list` and `structured` are refused, and so are `default`, `when`
  and `advanced`: a factory reports what it actually built, or leaves an
  optional field out.
- **`required` guarantees output.** A `required: true` metadata field (among
  those applying to the build's target and platform) must be present and
  non-empty in `artifact.metadata` on every succeeded build. Undeclared keys,
  off-platform keys, missing required keys or values breaking their `FieldSpec`
  constraints fail the build (`invalid_result` in `factory-core`,
  `validation_failed` in core). Total JSON size of `artifact.metadata` is
  capped at 64 KiB (`protocol.MaxArtifactMetadataBytes`).
- **`secret` metadata.** Like a `secret` build input field, a `secret` metadata
  value (such as a per-build stager key or password) is operation data kept on
  the build's artifact record and masked in the UI with a reveal/copy control.
  Factories must never write it to logs, progress messages or the build log
  ([Architecture Rules](../../contributing/architecture-rules/), 9), and
  `secret` metadata values are excluded from build search.

#### Well-known traits and metadata contracts

Any valid slug may be used as a trait. For cross-module traits in the protocol's
vocabulary (`protocol.Trait*`), `ValidateBuildSchema` enforces standard
metadata keys and types so independent factories never diverge on field names:

| Trait | Meaning | Metadata contract |
|---|---|---|
| `pic` | Position-independent raw machine code executable directly in memory | Reserves `entry_offset` (`int`, `min: 0`; byte offset of the entry point, `0` when omitted) |
| `export` | Shared library invoked through one or more exported symbols (e.g. `rundll32`) | **Requires** `exports` (`string_list`; `required: true` when `export` is in `target.traits`, and required in `artifact.metadata` whenever `artifact.traits` carries `export`) |
| `dllmain` | Shared library whose entrypoint runs automatically on load (`DllMain` / constructor) | None |
| `service` | Service binary speaking the OS service control protocol (e.g. Windows SCM) | Reserves `service_name` (`string`) |
| `signed` | Code-signed artifact | Reserves `signer` (`string`, certificate subject or thumbprint) |
| `static` | Statically linked native binary with no dynamic runtime dependencies | None |
| `console`, `gui` | Console or graphical subsystem binary | None |
| `browser`, `node`, `esm` | JavaScript runtime environment and module format | None |
| `debug` | Built with debug symbols, assertions or diagnostic output enabled | None |

"Reserves `<key>` (`<type>`)" means declaring `<key>` is optional, but if the
target's effective metadata declares `<key>`, it must have that `FieldType`.

### Build sidecars

While `artifact.metadata` carries small typed fields (up to 64 KiB JSON in all)
for operator cards, search, and bundle matching, a build may also produce larger
or binary **companion files** that belong alongside the build rather than inside
the deployed artifact — for example a linker `.map`, `.pdb` or DWARF symbols, a
per-build string/symbol obfuscation table, or relocation data used later when
enriching [`hello_response`](../hello-hook/), linking runtime modules in
[`factory.commands.prepare`](../dynamic-commands/#factorycommandsprepare), or
decoding crash and command output in
[`factory.postprocess`](../task-processing/#factorypostprocess).

A factory emits these as **build sidecars** (`0` to `16` per build,
`protocol.MaxBuildSidecars`), without declaring them in `BuildSchema`:

- **Keys and descriptors.** Each sidecar has a key matching
  `^[a-z][a-z0-9_.-]{0,62}$` (for example `link.map`, `symbols`, `obf_table`),
  unique within the build, and a descriptor `{ filename, size, sha256, media_type }`
  following the same filename (`1..255` UTF-8 bytes, no path separators) and
  lowercase hex `sha256` rules as `artifact`.
- **Upload during `factory.build`.** Every `factory.build` request carries
  `sidecars: { upload_url, max_size }`. Before sending `factory.build.result`,
  the factory `PUT`s each sidecar to `sidecars.upload_url` with
  `Logos-Sidecar-Key: <key>` and `Content-Length` (capped per file by
  `sidecars.max_size`, core's `BUILD_ARTIFACT_MAX_SIZE`; a second `PUT` under
  the same key replaces the first), then lists the final `sidecars` map in
  [`factory.build.result`](#factorybuildresult). Any uploaded key omitted from
  `result.sidecars`, or uploaded to a build that fails, is cancelled, or times
  out, is discarded.
- **Delivered by link to runtime hooks — no `api_scopes` required.** Whenever
  core calls the factory for a session of the build — [`factory.hello`](../hello-hook/#factoryhello)
  and [`factory.commands.prepare`](../dynamic-commands/#factorycommandsprepare)
  (under `build.sidecars`), or [`factory.preprocess`, `factory.postprocess`,
  `factory.compose` and `factory.command`](../factory-api/#unified-task-call-header)
  (under `sidecars`) — core includes each sidecar's descriptor with a signed
  download `url` (`GET /api/factory/builds/{build}/sidecars/{key}?expires=…&sig=…`,
  valid until a minute past the call's `deadline`, or refreshed via
  [`build:read`](../factory-api/#reading-the-session-and-its-build)). Zero
  sidecar bytes travel over RabbitMQ.
- **Visible to operators.** When a succeeded build has sidecars, Build Details
  shows a **Sidecars** tab listing each sidecar's `key`, `filename`,
  `media_type`, `size` and `sha256`, and operators can download any sidecar as
  an attachment (`GET /api/v1/builds/{id}/sidecars/{key}`).
- **Independent of artifact byte deletion.** Deleting a build's main artifact
  bytes (**Delete artifact**) leaves its sidecars intact for both operators and
  runtime hooks. Deleting the build record (**Delete build**) removes the build
  from the UI; if open or persisted sessions of that build still exist, core
  keeps the sidecars available to those sessions' runtime hooks until the last
  session of the build (or the operation) is deleted.

### Bundles and artifact inputs

A **bundle target** (`kind: "bundle"`) packages or transforms one or more
existing Logos build artifacts into a new artifact — for example packing builds
into a `.zip` or `.iso` archive, wrapping a `js` minion build into a browser
extension (`.crx` / `.xpi` / unpacked `.zip`), or compiling an `.exe` / `.dll`
loader around a `bin` artifact with the `pic` trait. Bundles live inside
ordinary `factory` modules: a factory may declare only `minion` targets, only
`bundle` targets (a pure bundler factory), or both side by side.

Because a bundle wraps an artifact whose inner minion already carries its own
`build_id`, payload crypto keys, commands and connections, a bundle build
creates **no minion of its own**:

- **Pure-bundle factories.** When every target in `BuildSchema.targets` has
  `kind: "bundle"`, `channels` is omitted (and refused if non-empty), as are
  `crypto`, `envelope`, `codec`, `commands`, `factory_commands`, `error_codes`,
  `error_codes_per_build`, `failover`, `max_tasks`, `compression`,
  `persisted_sessions`, `minion_config`, `default_feedback_ignores`,
  `dynamic_commands` and `hello_hook`. Shared `BuildSchema.fields` apply to
  every `bundle` target and carry no `num`.
- **Mixed factories.** When a factory declares both `minion` and `bundle`
  targets, `BuildSchema.fields` (which carry `num` for `minion_config`) and
  `BuildSchema.commands` apply to `minion` targets alone: minion runtime fields
  (`sleep`, `kill_date`, `guardrails`) never leak onto a `bundle` target's form,
  and naming a `bundle` target in `BuildCommand.targets` is refused. A `bundle`
  target declares its own parameters in `target.fields` (without `num`) and
  refuses target-level `channels`, `opens`, `crypto` and `envelope`.
- **Sessions open under the inner minion build.** Executing a bundled artifact
  ultimately runs the inner minion, which stages or checks in under its own
  `build_id` and keys; core attributes the resulting session to that inner
  minion build. A bundle build holds no keys and never opens a session under
  its own `build_id`.

#### Declaring `inputs` and `accepts`

A `bundle` target declares 1 to 16 artifact input slots in `target.inputs`
(`protocol.MaxBuildInputs`; a `minion` target may also declare 0 to 16 `inputs`
when a stager or dropper minion embeds another build artifact):

```json
{
  "targets": [
    {
      "id": "pic-to-exe",
      "kind": "bundle",
      "label": "PIC to Windows executable",
      "format": "exe",
      "platforms": ["windows/amd64", "windows/386"],
      "platform_from": "payload",
      "optional_traits": ["signed", "gui", "console"],
      "inputs": [
        {
          "key": "payload",
          "label": "Shellcode payload",
          "required": true,
          "accepts": {
            "formats": ["bin"],
            "platforms": ["windows/amd64", "windows/386"],
            "traits": ["pic"]
          }
        }
      ],
      "fields": [
        {
          "key": "subsystem", "type": "enum", "label": "Subsystem", "default": "gui",
          "options": [{ "value": "gui", "label": "Windows GUI" }, { "value": "console", "label": "Console" }]
        }
      ]
    },
    {
      "id": "browser-extension",
      "kind": "bundle",
      "label": "Browser extension (MV3)",
      "format": "zip",
      "platforms": ["any/any"],
      "inputs": [
        {
          "key": "background",
          "label": "Background script build",
          "required": true,
          "accepts": {
            "formats": ["js"],
            "traits": ["browser"]
          }
        }
      ],
      "fields": [
        { "key": "extension_name", "type": "string", "label": "Extension name", "required": true, "max_length": 64 },
        { "key": "version", "type": "string", "label": "Extension version", "default": "1.0.0", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$" }
      ]
    },
    {
      "id": "zip-archive",
      "kind": "bundle",
      "label": "ZIP archive",
      "format": "zip",
      "platforms": ["any/any"],
      "inputs": [
        {
          "key": "items",
          "label": "Artifacts to pack",
          "required": true,
          "multiple": true,
          "max_items": 16
        }
      ],
      "fields": [
        { "key": "password", "type": "secret", "label": "Archive password", "max_length": 128 }
      ]
    }
  ]
}
```

Each entry in `inputs[]`:

| Field | Meaning |
|---|---|
| `key` | Identifier, `^[a-z][a-z0-9_]{0,62}$`, unique within `target.inputs` (separate namespace from `fields` and `metadata`). |
| `label`, `description` | Shown in the UI (up to 120 and 1,000 characters). |
| `required` | Optional, `false` by default. When `true`, a build of the target must supply a build for this slot (at least one when `multiple` is `true`). Every build of a `bundle` target must supply at least one input build in all, even when every slot is optional. |
| `multiple` | Optional, `false` by default. `false`: the slot takes one build id; `true`: an ordered list of distinct build ids (at least one when supplied). |
| `max_items` | Optional, with `multiple: true` alone (refused when `multiple` is `false`): 1 to 32 (`protocol.MaxBuildInputItems`, 16 by default). Across all slots, one build references at most 32 distinct source builds (`protocol.MaxBuildTotalInputs`). |
| `accepts` | Optional. Predicate filtering which succeeded builds of the operation qualify for this slot; omitted (or all fields empty) accepts any succeeded build with intact artifact bytes. Also shown in the UI when `allow_files` is `true` so operators know what kind of raw file the bundler expects. |
| `allow_files` | Optional, `false` by default. When `true`, the slot also accepts user-provided build files (`BuildFile`) alongside or instead of Logos builds. |
| `require_build_filename` | Optional, `false` by default. When `true`, operators (and recipe edges) must supply an explicit `"filename"` override whenever binding a Logos build to this slot, preventing default upstream `<factory>-<id>` filenames from leaking inside a bundle container. User-provided build files (`BuildFile`) may still keep their uploaded filename. |
| `accept_files[]` | Optional, with `allow_files: true` alone: file extensions (`.bin`, `.zip`) and/or MIME types (`application/octet-stream`, `image/*`), validated by the same rules as `file` fields (`FieldSpec.Accept`). |
| `max_file_size` | Optional, with `allow_files: true` alone: maximum bytes per uploaded file (0 uses core's upload limit). |
| `file_metadata[]` | Optional, with `allow_files: true` alone: unnumbered `FieldSpec` definitions rendered as inline form inputs when an operator supplies a raw file instead of a build. Every key listed in `accepts.metadata` must be declared here with `required: true`. Core validates user-supplied values and delivers them in `BuildInputArtifact.metadata`. |

#### User-provided file inputs and per-input filename overrides

Any input binding — whether a succeeded Logos build or an uploaded build file — may specify an optional `"filename"` override (**Name inside bundle** in the UI) that renames the entry inside the bundle's `BuildInputArtifact.filename` without altering the upstream build or uploaded file record:

- **Logos build input:** `"<build-uuid>"` or `{"build_id": "<build-uuid>", "filename": "Updater.exe"}`.
- **User-provided file input** (when the slot declares `allow_files: true`): `{"file_id": "<file-uuid>", "filename": "Decoy.pdf", "platform": "windows/amd64", "metadata": {"entry_offset": 64}}`, or mixed alongside Logos builds in a `multiple: true` slot.
- **Filename rules:** `"filename"` must be a plain UTF-8 file name of 1 to 255 bytes with no path separators (`/` or `\`), no control characters, and not `.` or `..`. Within a single slot, duplicate resolved filenames are refused.
- **Metadata:** core validates `metadata` against `file_metadata[]` (filling defaults) and passes the resolved map in `BuildInputArtifact.metadata`, so the factory reads `in.Metadata` identically for builds and raw files.
- **Platform:** raw files carry no core-verified platform; responsibility for declaring the platform rests with the operator. When `platform_from` names the slot and a raw file is bound, the build's `platform` dropdown unlocks (filtered to `target.platforms` ∩ `accepts.platforms`) and core copies that platform onto `BuildInputArtifact.platform`. On any other slot with `accepts.platforms` set, the operator picks a per-file `platform` matching `accepts.platforms`; when `accepts.platforms` is empty, `platform` defaults to `"any/any"`.
- **Wire delivery:** referenced files are kept for as long as the build refers to them, and core delivers `BuildInputArtifact` with `source: "file"`, `file_id`, `filename`, `size`, `sha256`, `media_type`, `platform`, `metadata`, and a signed `/api/factory/builds/{build}/files/{file}` download URL. `factory.Job.Inputs`, `ReadInput` and `DownloadInput` handle both sources transparently.

`accepts` matches against the candidate build's self-describing artifact
([Artifact descriptor and metadata](#artifact-descriptor-and-metadata)):

| Field | Rule when non-empty |
|---|---|
| `formats[]` | **OR** match (1 to 32 format slugs, unique): `artifact.format` must be one of `formats`. |
| `platforms[]` | **OR** match (1 to 16 `os/arch` patterns, unique, either half `any`): `artifact.platform` must match at least one pattern (`windows/any` matches `windows/amd64` and `windows/386`; an `any` in `artifact.platform` itself is matched by `any` alone, as in [Fields for some platforms](#fields-for-some-platforms)). |
| `traits[]` | **AND** match (1 to 32 trait slugs, unique): `artifact.traits` must contain **every** listed trait. |
| `exclude_traits[]` | **NONE** match (1 to 32 trait slugs, unique, disjoint from `traits[]`): `artifact.traits` must contain **none** of these (for example `exclude_traits: ["signed"]` on a code-signing bundler). |
| `metadata[]` | **AND** match (1 to 32 metadata keys `^[a-z][a-z0-9_]{0,62}$`, unique): `artifact.metadata` must carry a present value for **every** listed key (for example `["exports"]` when a loader requires exported symbol names). |

#### Output platform derivation

A bundle's output `platform` works in one of two ways:

- **Explicit (`platform_from` omitted):** the target lists its output
  `platforms` (`["any/any"]` for a `.zip` archive or browser extension, or a
  list of architectures when the bundler cross-builds a wrapper independent of
  its inputs), and the build's `platform` is chosen from `target.platforms` as
  usual (auto-selected when `target.platforms` has one entry).
- **Derived from an input (`platform_from: "<key>"`):** names a `required: true`,
  `multiple: false` slot in `target.inputs` (refused otherwise, and every
  concrete platform that slot's `accepts.platforms` allows — when set — must be
  covered by `target.platforms`). The build's `platform` **must equal** that
  input artifact's `platform` and be one of `target.platforms`. Callers of
  `createBuild` (and MCP) may omit `platform` when `platform_from` is set — core
  fills it from the chosen input build (and rejects a mismatched `platform` if
  one was passed); the build form locks `platform` to the picked input.

#### Chaining bundles

Every bundle produces an ordinary `Build` record whose `artifact` carries its
own `format`, `platform`, `traits` and `metadata`. Because `accepts` inspects
only the artifact descriptor and `metadata` (never whether the upstream build's
`kind` was `minion` or `bundle`), bundles chain arbitrarily without special
cases — for example:

`alpha` (`shellcode`: `format: "bin"`, `windows/amd64`, `traits: ["pic"]`)
→ `loader` (`pic-to-exe`: `format: "exe"`, `windows/amd64`, `traits: ["gui"]`)
→ `signer` (`authenticode`: `format: "exe"`, `windows/amd64`, `traits: ["gui", "signed"]`)
→ `archiver` (`zip-archive`: `format: "zip"`, `any/any`).

Each step receives only its direct inputs in `factory.build` (never transitive
ancestors' keys or requests) and emits its own output descriptor and `metadata`.

## Build files

Files for `file` fields (an icon, a signing certificate, a template binary) are
uploaded in the app before building. A build file belongs to an **operation**.
It has an id, a name, a size, a SHA-256 and a media type; its bytes live in
SeaweedFS and never change after upload. `accept` and `max_size` are checked
when the file is used in a value, not at upload, so one file can serve several
fields. Uploads are capped by a core setting (default 64 MiB).

A file is kept while a build refers to it; unused uploads are cleaned up
automatically. Deleting an operation deletes its files.

In a build request, a file value stays the file's id, and the request's
`files` holds each file the values name, under its id, with what the factory
needs to fetch it:

```json
{
  "id": "0f9a2c1e-6f1b-4a43-9d4e-2b9b3c1d7e55", "name": "app.ico", "size": 4286,
  "sha256": "9f2c…", "media_type": "image/x-icon",
  "url": "/api/factory/builds/5b0c4f6e-…/files/0f9a2c1e-…?expires=1793025060&sig=…"
}
```

`url` is a **link**: a path on core's address, which the factory `GET`s
from wherever it reaches core (its `LOGOS_CORE_BASE_URL`, core itself or its
front, with the same [TLS settings](../../core-infrastructure/#how-modules-reach-core)
as its other calls). Core signs it for the build and the file until a minute
past the build's deadline, and streams the file from its storage, which a
factory never reaches. The factory checks the size and SHA-256 after
downloading. A link that is not core's, another build's or expired is
refused (403), and so is any once the build has ended (409). The app
uploads build files with `POST /api/v1/build-files`.

## Connections

A build gives the minion one or more **connections**, in the order the minion
tries them. Each one is:

| Property | Meaning |
|---|---|
| `module_name` | The channel kind, one the target speaks. |
| `kind` | Optional. The connection kind, one the channel and the target both support ([Channel ↔ Core: Connections](../channel-core-connections/#kinds-in-the-build-schema-and-in-builds)); left out, the first of those in the factory's order. |
| `name` | Optional. What the minion calls the connection, a slug like an endpoint name, unique among the build's connections. Without one, it is `<channel>-<position>`, e.g. `http-1`. |
| `description` | Optional. The operators' note on what the connection is for, at most 500 characters. Core keeps it with the build record; it is never part of a build request. |
| `settings` | By the field key of the kind in the channel's [connection schema](../minion-connection/), validated like an endpoint's values. A field without a value takes its default, but one that does not apply ([`when`](../minion-connection/#fields-that-depend-on-another)) takes none. |
| `values` | The factory's [connection parameters](#connection-parameters) for that channel kind and connection kind. |
| `failover` | Optional. The connection's own [failover](../channel-core-connections/#failover) settings: `auto` (failover may move the minion here; `true` by default, `false` for `bind-persistent`) and `fail_after` (failures in a row before it moves off this one; the build's by default). |
| `max_message` | Set by core, never by the operator: the largest message the connection carries, its channel's [`max_message`](../channel-core-connections/#the-connection-schema-by-kind) for the kind (left out: 768 KiB). The build request carries it; the factory builds it in, and the minion keeps its messages within it. |

A build also has a **failover policy**, `failover`: how its minion moves
between those connections on its own ([Failover](../channel-core-connections/#failover)).
Keys left out take the defaults.

The build form fills a connection in from scratch or from one of the operation's
[endpoints](../minion-connection/#channel-endpoints), picked from a searchable
list of endpoints of kinds the connection can use: that copies the endpoint's
kind and values, its name (made unique among the connections) and its
description, unless the operator wrote their own, for the
operator to change as needed. The other way, **Save as endpoint** keeps a
connection's kind, settings, name and description as a new endpoint of the
operation, for later builds; the factory's parameters stay with the build.
Either way it is a copy: nothing refers back afterwards.

## The minion config

A factory that wants a build's settings the way a minion reads them,
numbered rather than named, declares `minion_config`. With each build request
core then also sends the **minion config**: the request's settings as CBOR
with numbered keys, base64 in the request's JSON (`minion_config`), beside the
same settings in JSON. It is a convenience, not a say in the artifact: what
goes into a minion, and in what form, is the factory's to decide. A factory
may bake the bytes in whole, take parts of them, or build its own from the
JSON; core never looks at what it builds. A minion handed the bytes reads them
with the decoder it reads core's messages with (`protocol.ReadMinionConfig`),
by numbers alone, so it carries no names of its settings, as it carries none
of its messages' ([Wire format](../minion-messages/wire-format/)).

**Why core makes it.** The numbers come from schemas: the factory's for its
channels, fields and connection parameters, and each channel's for that
channel's fields, which a factory does not have (an endpoint's settings come
to it by name). Core holds them all, at the versions the build's connections
follow, so it numbers the settings once, the same way for every factory, in
the forms a minion already reads in a task's arguments. A factory gets them
without knowing a channel's numbering or writing a translation, in any
language. The request itself stays JSON: servers read it, and the build's
JSON tab shows it as it went.

| Key | Value |
|---|---|
| 1 | The build id, 16 bytes. |
| 2 | The payload crypto suite and the minion's keys: `{1: suite, 2: enc key, 3: mac key}` for `aes-256-cbc-hmac-sha256`, 32 bytes each; `{1: suite, 4: material}` for a suite of the factory's own. Absent when the target's builds have no suite. |
| 3 | The envelope: `json`, or the factory's own; absent for `cbor`. |
| 4 | The connections, in the order the minion tries them (below). |
| 5 | The failover policy: `{1: enabled, 2: fail after, 3: fail for, 4: wrap, 5: cycle pause, 6: failback after}`, durations in milliseconds, a key that is 0 or false left out. |
| 6 | The commands the minion has, by `op`, in the schema's order. |
| 7 | Max tasks, as in the request; absent for a factory without `max_tasks`. |
| 8 | The compression the minion packs with, a packed item's `alg` (1, deflate); absent when off. |
| 9 | The persisted session it claims, 16 bytes; absent for none. |
| 10 | The build's values, by their fields' `num`. |
| 11 | Command loader enabled (`true`, draft: [Dynamic Commands](../dynamic-commands/)); absent when off or unsupported. |

A connection is `{1: channel, 2: version, 3: kind, 4: params, 5: values,
6: failover, 7: max message}`: the channel's `num` in the factory's schema,
the version of the channel's connection schema it follows, the kind's
number (1 `reverse-call`, 2 `reverse-persistent`, 3 `bind-call`, 4
`bind-persistent`), the endpoint's settings by the channel's own [field
numbers](../minion-connection/#field-numbers), the factory's connection
parameters by theirs, the connection's `{1: auto, 2: fail after}`, and its
largest message (absent: 768 KiB). The endpoint's name is not in it.

A value takes the CBOR form a task's arguments take
([Tasks](../minion-messages/tasks-and-results/#tasks)): a duration in
milliseconds, a datetime in unix seconds, a list or a map as it is, and a
`credential` field's value the [credential](../credentials/#what-a-module-gets)
itself (a `credential_list`'s, the list), in place of the id; the minion
reads them with the same functions (`protocol.ArgString`, `ArgDuration`,
`ArgCredential`). A field with no value (one that does not apply has none:
[`when`](../minion-connection/#fields-that-depend-on-another)) and every
`file` field are left out:
a file's bytes are the factory's to handle. The request's links, deadline and actor are
not in it either: they are about the build, not its settings. Maps are
written in a deterministic order, so the same request gives the same bytes; a
config is 64 KiB at most.

Core makes it as it makes the request: when the build is created (one that
cannot be made refuses the build, `minion_config` among the problems), and
each time it offers it (one that cannot be made then fails the build,
`minion_config`). It cannot be made through a channel whose registered
connection schema is not the version the build's connections follow, or
was stored before numbers were required. factory-core checks it with the rest
of the request: present exactly when the schema declares it, readable, and
this build's (its id, and as many connections as the request).

## Building

```mermaid
sequenceDiagram
    autonumber
    participant OP as Operator
    participant CORE as Core
    participant F as Factory instance
    participant S3 as SeaweedFS
    OP->>CORE: build (description, factory kind, target, platform, commands, values, connections)
    CORE->>CORE: validate, fill in defaults, new build id → QUEUED
    CORE->>F: factory.build (links, deadline)
    F-->>CORE: accepted, with its plan (steps) → BUILDING
    F->>CORE: download files (the links)
    CORE->>S3: stream them from the store
    loop each step
        F->>CORE: factory.build.progress (the step it is on)
        F->>CORE: factory.build.log (its output, each line with the step)
    end
    F->>CORE: upload artifact (its link)
    CORE->>S3: stream it into the store
    F->>CORE: factory.build.result
    CORE->>S3: check size and SHA-256
    CORE->>CORE: SUCCEEDED: minion and build record stored
```

### What core checks

Before anything is sent, core checks the request against the factory kind's
latest schema:

- the build has a `description`: what it is for, 1 to 500 characters, the
  operators' note (core keeps it, see [Build records](#build-records-and-minions));
- the target exists, and the platform (derived from the named input when
  `platform_from` is declared and `platform` was omitted) is one of its
  `platforms` (and equals that input's `platform` when `platform_from` is set);
- for every declared slot in `target.inputs`, required slots (and, on
  a `bundle` target, at least one input in all) are supplied, undeclared input
  keys are refused, `multiple` and `max_items` bounds hold (no duplicate source
  id within one slot, at most 32 distinct inputs in all), optional per-input
  `filename` overrides are plain filenames without duplicates in the same slot,
  and every named source build or build file belongs to the same operation, has
  intact bytes, and matches the slot's `accepts` (`formats`, `platforms`,
  `traits`, `exclude_traits`, `metadata`) and file rules (`allow_files`,
  `accept_files`, `max_file_size`, `file_metadata`);
- the values follow the field rules (type, bounds, pattern, required, and **no
  undeclared keys**) for the target's effective fields on the build's platform:
  a value for a field of other platforms is refused
  ([Fields for some platforms](#fields-for-some-platforms));
- on a `minion` target (refused on a `bundle` target):
  - each command picked is one of the target's, on the build's platform
    ([Commands for some platforms](#commands-for-some-platforms)), picked
    once; core adds the required ones of the target and platform (see
    [Commands](#commands) for a build that leaves `commands` out);
  - at least one connection is given (there is no upper limit), each through a
    channel kind the target supports, whose current connection schema `version`
    is one the factory lists, with a `name`, when it has one, that is a slug no
    other connection is called (see [Connections](#connections));
  - each connection's kind is one the target and the channel both support, its
    settings follow that kind's fields in the connection schema, and its values
    the connection parameters the factory declares for that channel kind and
    connection kind, by the same rules;
  - when `persistedSession` (an open or reserved session of the operation) or
    `newPersistedSession` (a new session id reserved with the build, removed if
    the build is deleted unclaimed) is given — never both — the schema declares
    `persisted_sessions`;
- a live instance of the kind declares that latest `version`, and one of
  them can build it by its own schema: the request passes that
  instance's check too (an older release lacks a command the build has).

A value of `null`, `""` or `[]` leaves its field unset. Defaults are then
filled in, as in an endpoint export: the factory and the build record get
concrete values, never a schema to interpret. Last, core runs the factory's
own check (`ValidateBuildRequest`, the one factory-core runs) on the request it
would send, so a build it queues is one the factory takes.

### Choosing an instance

Core offers a queued build to the registered instances of its kind that
declare the build's schema version (the latest when the build was made), one
after another, starting at a different instance each time so builds spread
out. Each gets the request its own schema makes (with its minion config,
for one that reads one), and only a request its own schema takes, by the
factory's check (`ValidateBuildRequest`):

- an instance whose schema does not take the request (it lacks a command
  the build has, say) is passed over, and core tries the next one;
- an instance that replies `busy`, does not answer within 10 seconds, or
  replies without accepting (`accepted` false, or another `build_id`) is
  passed over too;
- an instance that replies with any other error (`validation_failed`,
  `unsupported_version`, …) refused the build, and core tries the next one.
  When every instance offered it refused it and none was busy or silent,
  core fails it (`refused`), each one's reason in the error, on the last
  that refused it, with the request it refused;
- when no instance takes it, the build stays `QUEUED`, and core offers it again
  until an instance accepts it or it times out (saying why the instances passed
  it over);
- when no instance's schema makes its minion config, core fails it
  (`minion_config`);
- a build **pinned** to an instance (the operator picked it; Auto is the
  default) follows that instance's own schema, whatever the kind's (a
  development instance's new commands), and is offered there alone. Core
  refuses it as it is made unless that instance runs; queued, it waits
  while the instance does not run (a timeout says so), and fails
  (`schema_changed`) once the instance declares another schema version;
- a **development instance** (it registered with `dev`) takes only the
  builds pinned to it: an Auto build is never offered there. With
  development instances alone running, core refuses an Auto build as it
  is made, and one queued waits;
- when no registered instance declares the build's schema version any more,
  and the kind's latest schema is another version, core fails the build
  (`schema_changed`): build it again against the current schema. Under the
  same version it waits, since the instances may be restarting.

How many builds an instance runs at once is the factory's own setting, which
operators change live, and a drained instance replies `busy` to every new build
(see [Managing a factory](#managing-a-factory)).

### Operations

| `type` | Direction | Summary |
|---|---|---|
| `factory.build` | core → factory | Start a build. |
| `factory.build.cancel` | core → factory | Stop a build. |
| `factory.build.progress` | factory → core | Report the step of its plan a running build is on. |
| `factory.build.log` | factory → core | Send a running build's output, line by line, by step (optional). |
| `factory.build.result` | factory → core | Report how a build ended. |

Core calls the factory on its `rpc_queue` (`logos.factory.rpc.<instance>`), as
for [management](../module-management/#transport). The factory calls core on
`logos.core.rpc`, as for [lifecycle](../module-lifecycle/#transport). All five
are request/reply.

---

### `factory.build`

Request `payload`:

```json
{
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "target": "windows-exe",
  "platform": "windows/amd64",
  "schema_version": 1,
  "values": {
    "kill_date": "2027-01-31T00:00:00Z",
    "guardrails": ["domain_joined"],
    "debug": false,
    "icon": "0f9a2c1e-6f1b-4a43-9d4e-2b9b3c1d7e55"
  },
  "commands": ["sleep", "exit", "shell", "download", "screenshot"],
  "connections": [
    {
      "endpoint": {
        "format": "logos.channel-endpoint.v2",
        "name": "edge-eu",
        "channel": { "module_name": "http", "schema_version": 3 },
        "kind": "reverse-call",
        "params": { "base_url": "https://edge-eu.example.com", "tls_verify": false, "request_timeout": "40s" }
      },
      "values": { "method": "POST", "path_prefix": "/cdn/assets/" }
    }
  ],
  "files": {
    "0f9a2c1e-6f1b-4a43-9d4e-2b9b3c1d7e55": {
      "id": "0f9a2c1e-6f1b-4a43-9d4e-2b9b3c1d7e55", "name": "app.ico", "size": 4286,
      "sha256": "9f2c41d0e5a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2",
      "media_type": "image/x-icon",
      "url": "/api/factory/builds/5b0c4f6e-…/files/0f9a2c1e-…?expires=1793025060&sig=…"
    }
  },
  "crypto": { "suite": "aes-256-cbc-hmac-sha256", "material": { "enc_key": "<base64, 32 bytes>", "mac_key": "<base64, 32 bytes>" } },
  "error_codes": [{ "code": 3, "exit_code": 87 }, { "code": 4, "exit_code": 201 }],
  "artifact": { "upload_url": "/api/factory/builds/5b0c4f6e-…/artifact?expires=1793025060&sig=…", "max_size": 268435456 },
  "sidecars": { "upload_url": "/api/factory/builds/5b0c4f6e-…/sidecars?expires=1793025060&sig=…", "max_size": 268435456 },
  "deadline": "2026-10-26T14:30:00Z",
  "actor": { "type": "user", "id": "f140266c-…", "name": "admin" }
}
```

| Field | Meaning |
|---|---|
| `build_id` | UUIDv4, the identity of the build (and, for a `minion` target, of the minion it makes: the minion sends it on the [data plane](../channel-core-sync/), where the channel passes it to core as `Logos-Build-Id`). Every build operation names the build by it; a repeated `build_id` is the same build. |
| `target`, `platform`, `schema_version` | What to build, against which version of the factory's schema. |
| `values` | Every effective field of the target that has a value or a default. A `file` field holds the file's id. |
| `inputs` | Present when the build supplies [artifact inputs](#bundles-and-artifact-inputs): map of input slot `key` to an ordered array of source `build_id` / `file_id` strings (length 1 when `multiple` is `false`, 1 to `max_items` when `multiple` is `true`). |
| `input_artifacts` | Present with `inputs`: every source build or build file named in `inputs`, keyed by its `build_id` or `file_id`. Each entry holds `source` (`"build"` or `"file"`), `build_id` or `file_id`, `factory` and `target` (on build inputs), `filename` (with any per-input override applied), `size`, `sha256`, optional `media_type`, `format`, `platform`, optional `traits`, optional `metadata` (`secret` values included, for the build only), and `url`, a signed link on core valid until a minute past `deadline` from which the factory streams the bytes and verifies `size` and `sha256`. |
| `commands` | `minion` targets only (omitted on `bundle` targets). The ids of the [commands](#commands) the minion is built with: those picked, the required ones of its target and platform among them, in the schema's order. The minion starts with these and no others. |
| `command_loader` | `minion` targets only, when the target supports [dynamic commands](../dynamic-commands/) and the operator kept **Command loader** on (draft): `true` to build the runtime command loader into the minion; omitted when turned off or unsupported. |
| `files` | The files the values name (connection parameter values included), by id, as in [Build files](#build-files). |
| `credentials` | The [credentials](../credentials/#what-a-module-gets) the values (and, on `minion` targets, the connections' `values` and their endpoints' `params`) name, by id: each its `id`, `name`, `type` and the fields of its type that hold a value. Secret, as the values: for the build only. |
| `connections` | `minion` targets only (omitted on `bundle` targets). The [connections](#connections), in the order the minion tries them: each one's settings as an endpoint [export](../minion-connection/#the-export) under `endpoint` (its `name`, channel kind, schema version, connection `kind`, and `params` with defaults filled in), its [connection parameter](#connection-parameters) `values`, defaults filled in, its own `failover` settings when it has any, and `max_message` when the connection kind caps it. |
| `failover` | `minion` targets only (omitted on `bundle` targets). The build's [failover policy](../channel-core-connections/#failover), defaults filled in: `enabled`, `fail_after`, `fail_for`, `wrap`, `cycle_pause`, `failback_after`. Sent whatever the factory declares; one that does not declare `failover` may ignore it. |
| `crypto` | `minion` targets only, when the target's builds have a suite (omitted on `bundle` targets): its `suite` and the minion's key `material`, fresh for every build. For `aes-256-cbc-hmac-sha256`: `enc_key`, the AES-256 key, and `mac_key`, the HMAC-SHA256 key, 32 random bytes each in base64. For a suite of the factory's own: the material the factory made for the build over its [factory link](../minion-messages/codecs/#the-factory-link), base64 (the build waits in the queue until it has it). The factory puts them in the artifact and keeps them nowhere else. |
| `envelope` | `minion` targets only, when the target's envelope is not `cbor`: `json`, or the factory's own. |
| `max_tasks` | `minion` targets only, for a factory that declares `max_tasks`: how many tasks the minion runs at once as it starts, 0 (none until a session sets more) to 64; 5 unless the operator set another. The factory builds it in. |
| `compression` | `minion` targets only, for a factory that declares `compression`, unless the operator turned it off: the algorithm the minion packs and inflates (`"deflate"`). The factory builds it in. |
| `error_codes` | `minion` targets only, for a factory that declares `error_codes_per_build`, unless the operator turned that off: the build's exit codes, one `{ "code", "exit_code" }` for every declared code that is not fixed ([Codes per build](#codes-per-build)). The factory builds them into the minion; protocol's `BuildRequest.ExitCode` reads one. |
| `minion_config` | `minion` targets only, for a factory that declares `minion_config`, and only then: the [minion config](#the-minion-config), this request's settings numbered, base64. What of it goes into the minion is the factory's to decide. |
| `session_id` | `minion` targets only, for a build with a persisted session (only to a factory that declares `persisted_sessions`): the session the minion claims in its `hello`, a lowercase UUID; an existing session, or one core reserved with the build. The factory builds it in. |
| `artifact` | Where to upload the artifact: `upload_url`, a link (as a file's [`url`](#build-files)) to `PUT` it to, with its length (`Content-Length`; none: 411), valid until a minute past the deadline, and `max_size`, the largest artifact the factory may upload (a core setting, default 256 MiB). factory-core refuses to upload a larger one (`artifact_too_large`); core refuses one over the build's limit before reading a byte (413), and holds the factory to it by its result too: see [`factory.build.result`](#factorybuildresult). A second upload replaces the first. |
| `sidecars` | Where to upload optional [build sidecars](#build-sidecars): `upload_url`, a signed link on core valid until a minute past the deadline (`PUT` with `Logos-Sidecar-Key: <key>` and `Content-Length`), and `max_size`, the per-sidecar byte limit (core's `BUILD_ARTIFACT_MAX_SIZE`, default 256 MiB). Up to 16 sidecars per build; a second upload for the same key replaces the first. |
| `deadline` | When core stops waiting: the build timeout after the offer. |
| `actor` | Who started the build, for the factory's own logs. |

For a `bundle` target (for example `pic-to-exe` wrapping a `bob`
`shellcode` build), the request carries only the build's own values, files,
credentials and inputs — no connections, commands, keys or minion config:

```json
{
  "build_id": "9d4e2b9b-3c1d-4e55-8a1d-4c2b9e7f3d2a",
  "target": "pic-to-exe",
  "platform": "windows/amd64",
  "schema_version": 1,
  "values": { "subsystem": "gui" },
  "inputs": {
    "payload": ["3a7d1e20-9c4b-4f8a-b1e2-7c6d5e4f3a2b"]
  },
  "input_artifacts": {
    "3a7d1e20-9c4b-4f8a-b1e2-7c6d5e4f3a2b": {
      "build_id": "3a7d1e20-9c4b-4f8a-b1e2-7c6d5e4f3a2b",
      "factory": "bob",
      "target": "shellcode",
      "filename": "minion-3a7d1e20.bin",
      "size": 98304,
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "media_type": "application/octet-stream",
      "format": "bin",
      "platform": "windows/amd64",
      "traits": ["pic"],
      "metadata": { "entry_offset": 0 },
      "url": "/api/factory/builds/9d4e2b9b-…/inputs/3a7d1e20-…?expires=1793025060&sig=…"
    }
  },
  "artifact": { "upload_url": "/api/factory/builds/9d4e2b9b-…/artifact?expires=1793025060&sig=…", "max_size": 268435456 },
  "sidecars": { "upload_url": "/api/factory/builds/9d4e2b9b-…/sidecars?expires=1793025060&sig=…", "max_size": 268435456 },
  "deadline": "2026-10-26T14:30:00Z",
  "actor": { "type": "user", "id": "f140266c-…", "name": "admin" }
}
```

The factory validates the request again, as a module validates configuration,
since only it knows its build-time constraints. It replies at once, before
building, with its **plan** for the build:

```json
{
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "accepted": true,
  "steps": [
    { "id": "fetch", "label": "Fetch files" },
    { "id": "compile", "label": "Compile" },
    { "id": "sign", "label": "Sign" },
    { "id": "upload", "label": "Upload" }
  ]
}
```

`steps` are what the factory will do for this request, in order: 1 to 32, each
an `id` (`^[a-z0-9][a-z0-9_-]{0,62}$`, unique in the plan) and a `label` for
the operator (1 to 64 characters, one line). The plan is the build's, not the
target's: a step that will not run for these values is left out. Core shows it
as the build's [pipeline](#the-pipeline). A plan core cannot take (none, or an
invalid one) does not stop the build; it shows as a single step, "Build".

Or the factory replies with an error: `validation_failed` (also for a deadline
already past), `busy`, or `unsupported_version` (the request's `schema_version`
is not the one this instance declares). After any of them core tries
another instance; a build every instance refused fails (see
[Choosing an instance](#choosing-an-instance)).
A repeated request for a build it already accepted is accepted again, with the
same plan, and never builds twice; for one that finished, the factory sends its
result again. factory-core remembers a build for an hour past its deadline.

Key material, secret values and files are only for the build. The factory must
not log them, keep them after the build, or put them in progress messages or
the build log.

### `factory.build.progress`

Request `payload`:

```json
{ "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f", "step": "compile", "message": "Compiling windows/amd64" }
```

`step` is the `id` of the step of the plan the factory is now on; reporting
it again changes its optional `message` ("compiling 3 of 10"), and one without
a message clears it. Core keeps when each step was first reported and its
latest message. A step outside the plan is ignored. Progress is best effort: a
lost report is not sent again, and core takes the steps before the one
reported as done, so a lost one only costs a step its times.

`message` is at most 1,000 bytes. Reply `payload`:
`{ "build_id": "…", "ack": true }`. A `not_found` error means core no longer
waits for the build from this instance (it was cancelled, ran out of time, or
is another instance's), and the factory should stop it.

### `factory.build.log`

A factory may send its output while it builds, so that operators read it as it
comes, step by step. Request `payload`:

```json
{
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "seq": 3,
  "lines": [
    { "step": "compile", "at": "2026-11-12T15:04:05.25Z", "text": "$ GOOS=windows GOARCH=amd64 go build -o .bin/minion.exe ." },
    { "step": "compile", "at": "2026-11-12T15:04:09.8Z", "text": "github.com/coder/websocket" }
  ],
  "dropped": 0
}
```

- `lines` are the output written since the last chunk, in order: each with
  the `id` of the plan's step it was written in (none: in no step), when it
  was written, and its `text`, one line without its line break.
- `seq` numbers the chunks from 1, one more each. They go one at a time, in
  order: a chunk whose call was lost is sent again with the same `seq`, and
  core keeps the first and answers the same. A `seq` that skips one is a chunk
  that never arrived, and `dropped` counts the lines the factory dropped itself
  before this chunk (it fell behind, or gave up on a chunk): core shows both as
  lines missing there.
- The factory sends what is left before the result, so core has the whole log
  when the build ends.
- Limits: 1 to 500 lines (none only with `dropped`), 64 KiB of text in all, a
  line at most 4 KiB of valid UTF-8 (`protocol.MaxBuildLogChunkLines`,
  `MaxBuildLogChunkBytes`, `MaxBuildLogLineBytes`). Core refuses a chunk outside
  them (`validation_failed`).

Reply `payload`: `{ "build_id": "…", "seq": 3, "ack": true }`. `not_found`
means core no longer waits for the build from this instance, and the factory
stops it, as for progress. Any other error means core does not take the live
log (a core from before it answers `validation_failed`, an unknown
operation): the factory stops sending it for that build, and its log goes
with the result.

The live log is optional. A factory that does not send it sends its output
with the result (`log`, below), as before; core shows that without steps. A
factory that sends it may still put the log's end in its result: core keeps
the live log when it got one, and the result's otherwise. Core keeps a build's
last 8 MiB of live log, dropping its oldest chunks past that.

### `factory.build.result`

Request `payload` when the build succeeded:

```json
{
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "status": "succeeded",
  "artifact": {
    "filename": "WinTelemetry.exe", "size": 2412544,
    "sha256": "28afe4a10a4a7d593623dcd1eee11f519b056d2bfdda4c7b0bd7a57fc3a5fc8b",
    "media_type": "application/vnd.microsoft.portable-executable"
  },
  "sidecars": {
    "link.map": {
      "filename": "WinTelemetry.map", "size": 418920,
      "sha256": "9f2c41d0e5a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2",
      "media_type": "text/plain"
    }
  },
  "warnings": ["debug build: strings are not obfuscated"],
  "log": "…"
}
```

and when it failed:

```json
{
  "build_id": "5b0c4f6e-8a1d-4c2b-9e7f-3d2a1b0c9e8f",
  "status": "failed",
  "error": { "code": "compile_failed", "message": "go build exited with status 1" },
  "log": "…"
}
```

- The artifact is uploaded to `artifact.upload_url` before the result is sent,
  and any [build sidecars](#build-sidecars) to `sidecars.upload_url`
  with `Logos-Sidecar-Key`.
- `artifact` may also carry `format`, `platform`, `traits` and
  `metadata` ([Artifact descriptor and metadata](#artifact-descriptor-and-metadata),
  `metadata` up to 64 KiB), checked against the build's target and platform.
- `sidecars` (optional) maps up to 16 sidecar keys
  (`^[a-z][a-z0-9_.-]{0,62}$`) to `{ filename, size, sha256, media_type }`
  descriptors for companion files uploaded during the build.
- What the minion can do is no part of the result: it is the request's
  `commands`, which the factory built in, or it failed the build.
- `warnings` and `log` (the build output, its last 64 KiB) are shown with the
  build; the log matters most when it fails. Core keeps `log` only for a build
  that sent no [live log](#factorybuildlog): factory-core sends both, so a
  core that does not take the live log still has the output.
- `error.code` is the factory's own, e.g. `compile_failed`: a slug,
  `^[a-z0-9][a-z0-9_.-]{0,62}$`. factory-core reports some
  [codes of its own](../../guides/writing-a-factory/#results-and-failures).
- Limits: up to 32 warnings, each, like `error.message`, at most 1,000 bytes;
  the log at most 64 KiB; `artifact`'s and each sidecar's `filename` a plain
  file name (no path) of 1 to 255 bytes; `sha256` 64 lowercase hex digits; up
  to 16 sidecars. Core refuses a result outside them (`validation_failed`).

A failed result finishes the build at once, and so does a succeeded one whose
artifact is larger than the `max_size` the instance was given
(`artifact_too_large`) or that reports a sidecar over `sidecars.max_size`
(`sidecar_too_large`): core deletes the uploads unread. For any other
succeeded result, core checks the uploaded artifact's (and every reported
sidecar's) size and SHA-256 against
the result before it marks the build `SUCCEEDED`, reading no more of each than the
size reported. An artifact that is missing or differs fails the build with
`artifact_mismatch` (a missing or differing sidecar, with `sidecar_mismatch`),
and any differing or unreported uploads are deleted.

Reply `payload`: `{ "build_id": "…", "recorded": true }`. The factory sends the
result again until it gets a reply or the deadline passes, and a repeated result
is answered the same way. A `not_found` error means core no longer waits for the
build: the factory drops the result.

### `factory.build.cancel`

Request `payload`: `{ "build_id": "…" }`. Reply `payload`:
`{ "build_id": "…", "cancelled": true }`, also for a build the factory does not
know, which it remembers: a `factory.build` for it that arrives later is
accepted and never built. The factory stops the build, throws away what it
produced and sends no result. Core marks the build `CANCELLED` first, whatever
the reply, also when the instance cannot be reached, and answers a result that
still arrives with `not_found`.

---

## Build states

| State | When |
|---|---|
| `QUEUED` | Core accepted the build and waits for a factory instance to take it. |
| `BUILDING` | Offered to an instance, and taken by it. An instance that does not take it leaves it `QUEUED`. |
| `SUCCEEDED` | The result arrived and the artifact checked out. The minion exists from now on. |
| `FAILED` | The factory reported a failure, or core gave up on the build for one of [its own reasons](#error-codes). |
| `CANCELLED` | An operator cancelled it, or its operation was deleted. |

The build timeout is a core setting (default 30 minutes) and applies to the
time a build spends queued and to the time it spends building; `deadline` in
the request is when the latter runs out. An offer an instance turns down
leaves the build's time in the queue as it was.

A factory instance that stops cleanly cancels its running builds and reports
them failed (`shutdown`) before it deregisters, waiting up to 10 seconds for
the reports to go out. Core fails a build still running on an instance that is
no longer registered (deregistered, declared dead or blocked) with
`factory_lost`. A factory that crashes and is back under the
same instance id before core declares it dead has lost its builds without core
noticing: they fail at their deadline (`timeout`).

### The pipeline

The app shows a build as a pipeline of stages: core's **Queued** (until an
instance takes the build), then the factory's plan, then core's **Check
artifact** (from the result to the size and SHA-256 check). Core works the
stages out from the build record whenever it is read:

| State | A stage that |
|---|---|
| `PENDING` | the build has not reached yet. |
| `RUNNING` | the build is in: the step last reported, or the plan's first step once the build is taken and nothing is reported yet. |
| `SUCCEEDED` | is behind the build: every step before the one reported, and every step once a succeeded result arrived. |
| `FAILED`, `CANCELLED` | the build ended in: the step it was on when the factory reported a failure, core gave up on it or an operator cancelled it; Check artifact when the artifact did not check out. |
| `SKIPPED` | the build ended before. |

Queued runs from when the build was made until an instance took it. A step's
times are known when it was reported: it starts at its first report and ends
when the next reported step starts, or with the factory's result (or the end of
the build). A step done without a report has no times, except the plan's first
step, which starts when the instance took the build while nothing is reported
yet. Check artifact runs from the result to the end of the check.

## Build records and minions

Core keeps a **build record** for every build: who started it, when and what
for (its description), the factory kind, instance and version,
`schema_version` and the schema that instance declared, target, target `kind` (`minion` or `bundle`),
platform, values (`file` values as build file ids), any snapshotted
[artifact `inputs`](#bundles-and-artifact-inputs),
its commands and connection settings as copied with the operators'
descriptions of them (on `minion` builds), the factory's plan and step reports,
the state, who cancelled it, and the result: artifact, warnings and log, or the
error. On a `minion` build it also keeps the minion's payload crypto suite and
keys: sent to the factory building it, and shown to operators under `crypto` in
the build's JSON. A new build pasted from that JSON ignores them and gets keys
of its own.

A successful `minion` build creates the **minion**: identified by `build_id`, with its
factory kind, target, platform, who built it, and its build's commands as what
it can do, and core holds its keys. A `bundle` build, or a failed or
cancelled build, creates no minion (`minions` lists `minion` builds alone), and
its build id is never used again.

**A build keeps its instance's schema.** Its sessions follow it: their
commands and each one's params, `help`, and the names of the factory's
connection values. A later release of the factory that changes a
command's params, or drops it, does not reach the minions built before.
What the factory's instances run themselves follows the kind's latest
schema: its [factory commands](../factory-commands/), and its composite
commands without an `op` ([Task Outsourcing](../task-outsourcing/)); for a
build pinned to a development instance, that instance's, which runs them
alone, while no other instance runs a development instance's builds' work
or it the work of any other build. A build kept from before builds named
their schema follows the latest.

**Every build is a new minion.** Building again from a record opens the build
form filled in from it, so every earlier build is the template for the next:
its description, target, platform, commands, values and connections with theirs, values
equal to today's defaults left out so they read as defaults. The new build gets
a new build id and new keys: two artifacts never share
an identity.

An artifact is kept until an operator deletes it (the build record stays,
keeping the artifact's `filename`, `size`, `sha256`, `media_type`, `format`,
`platform`, `traits` and `metadata`, with `deleted: true` in place
of the bytes, while any [build sidecars](#build-sidecars) stay intact) or the
operation is deleted, which deletes its builds, artifacts, sidecars,
build files and minions, and cancels its unfinished builds. A succeeded build's
artifact `filename`, `format`, `traits` and non-`secret` `metadata` values are
also searchable in the builds list.

**Input lineage and deletion.** When a build with `inputs` is queued,
it keeps an immutable snapshot of each referenced source build (`source: "build"`,
`build_id`, `description`, `factory`, `target`, `filename`, `size`, `sha256`,
`format`, `platform`, `traits`, `metadata`) or user-uploaded build file
(`source: "file"`, `file_id`, `filename`, `size`, `sha256`, `media_type`,
`platform`, `metadata`) alongside its slot `key`. Both directions of the chain
are exposed on a build: **Built from** (`inputs`, ordered by slot) and
**Bundled into** (`bundledInto`, builds in the operation whose `inputs` name
this build). Deleting an upstream build or its artifact bytes **never breaks or
deletes downstream bundles** already built from it: each bundle owns its own
artifact, and its `inputs` snapshot keeps the upstream descriptor intact
(`buildDeleted: true` once the upstream build is gone). **Build again** on a bundle pre-fills
its `inputs` with the same sources, flagging any whose record or artifact
bytes were deleted so the operator picks a replacement.

An operator can also **turn off new sessions** on a `minion` build (refused on
a `bundle` build, whose sessions belong to its inner `minion` build),
whatever its state,
without deleting the build record, its artifact, or its logs. While turned off,
core refuses new sessions from that build: `stage` and `hello` requests that
would open a new session are unanswered as unopened, and bind targets without
an open session are refused without dialing. Sessions that are already open
keep running (including an already-open persisted session re-claimed on host
restart) and keep their factory commands. Turning new sessions back on lets
waiting minions open sessions on their next retry.

An operator can also **delete a build**, whatever its state. An unfinished
build is cancelled first, on its factory too. The build record, its artifact
and the minion it made are removed for good; the operation's build files stay,
and become deletable once no build refers to them. A minion of a deleted build
that is already out can no longer open a new session: core no longer has its
keys. Sessions that are already open keep running — minion commands, composite
commands, delegation, and connections keep working with the build settings the
session opened with; only [factory commands](../factory-commands/) (which pass the
build's request to the factory) are no longer offered once the build is gone.
An artifact holds the minion's keys, so only operators download it,
always as an attachment.

## Who can do what

| Who | Can |
|---|---|
| Viewer of the operation | see its builds, build records (sidecar descriptors included), minions and build files |
| Operator or admin of the operation | also upload build files and delete ones no build refers to, build, cancel builds, edit descriptions, turn new sessions on or off, download artifacts and sidecars, delete artifacts, delete builds (one or in bulk) |
| Agent key | through [MCP](../../guides/agents-and-mcp/) alone, never GraphQL: as a viewer, read (and, with an operator's role, download artifacts); with a key that allows writes, as an operator, the rest: upload and delete unused build files, build (from an earlier build too), cancel, describe, turn new sessions on or off, delete builds and their artifacts |

App admins can do everything in every regular operation. Builds, build files,
and build recipes are not permitted in the shared Public operation.

Every signed-in user also sees the factory kinds: each one's current build
schema, its `icon` and `iconLight`, and its registered `instances` (each
instance's version, whether it is `dev`, its schema version, whether it is
current, and its commands; a build needs one). The forms are built from it.

## Managing a factory

A factory is [managed](../module-management/) like any module: it declares
properties, actions and status values in its manifest and can serve the
[live log tail](../module-logs/). Its builds, though, run inside the SDK, so
**factory-core adds a builds section** to every factory's management, next to
what the factory declares itself (or as all of it, when the factory declares
nothing). Core sees an ordinary manifest:

| | Key | |
|---|---|---|
| Property | `max_concurrent_builds` | `int`, `live`, group "Builds", 1 to 64 (or to the factory's own setting, when higher). How many builds the instance runs at once; a `factory.build` beyond it gets `busy`. Starts at the factory's own setting (1 unless it sets one). Lowering it lets running builds finish. |
| Action | `drain` | Risk `high`. Take no new builds or [factory command](../factory-commands/) tasks (`busy`) until resumed; running builds and tasks finish, and [composite](../task-outsourcing/) decisions still answer. A repeated `factory.build` for a build already accepted is still accepted. Available while not draining. |
| Action | `resume` | Take builds again. Available while draining. |
| Status | `builds_running` | Builds running now. |
| Status | `builds_accepted_total`, `builds_succeeded_total`, `builds_failed_total`, `builds_cancelled_total` | Since the process started. Cancelled: core cancelled the build or no longer waited for it. |
| Status | `builds_refused_total` | `busy` replies: at the limit, drained or stopping. |
| Status | `last_build_failure`, `last_build_failure_at` | The last failed build's `code: message`, and when (`datetime`). |
| Status | `draining` | `bool`, alert on `true`. |

These keys are taken: a factory's own manifest cannot use them. The Go SDK adds
the section with module-core's `mgmt.Server.Extend`, which runs the factory's
own `ApplyFunc` first, so a change the factory refuses never reaches the
section.

## Error codes

Why a build failed: the factory's answers and core's own reasons. What a
minion's exit code means is another table, the factory's
[minion error codes](#minion-error-codes).

| Code | Used in | Meaning |
|---|---|---|
| `validation_failed` | all | Malformed payload, or a request the factory cannot build. |
| `busy` | `factory.build` | The instance runs as many builds as it may, is drained, or is stopping. |
| `unsupported_version` | `factory.build` | The request's `schema_version` is not the one this instance declares, or the envelope's major version is unknown. |
| `not_found` | `factory.build.progress`, `factory.build.log`, `factory.build.result` | Core no longer waits for this build. |
| `internal_error` | all | Unexpected failure. |

Core's own reasons for a failed build, kept in its record next to the
factory's codes:

| Code | When |
|---|---|
| `timeout` | No instance took the build within the build timeout (the error says why they passed it over), or its result had not arrived by the deadline. |
| `factory_lost` | The instance building it is no longer registered: it deregistered, was declared dead, or was blocked. |
| `refused` | Every instance offered the build answered with an error other than `busy`, and none was busy or silent: each one's reason is in the error. |
| `schema_changed` | No registered instance declares the build's schema version any more, and the factory kind's latest schema is another version. |
| `artifact_too_large` | The result reports an artifact larger than the `max_size` the instance was given. The upload is deleted. |
| `artifact_mismatch` | The artifact the result reports is not in the store, differs in size or SHA-256, or could not be read to check it until an hour past the deadline. |
| `sidecar_too_large` | The result reports a [build sidecar](#build-sidecars) larger than `sidecars.max_size`. The uploads are deleted. |
| `sidecar_mismatch` | A [build sidecar](#build-sidecars) the result reports is not in the store, differs in size or SHA-256, or could not be read to check it until an hour past the deadline. |
| `minion_config` | The [minion config](#the-minion-config) the factory reads cannot be made as core offers the build: a channel of the build follows another connection schema version now, or its stored schema predates required numbers. |
| `credentials` | A credential the build names was deleted or is no longer valid when core offers the build ([Credentials](../credentials/#what-core-checks)). |
| `inputs` | An input build or build file the build names was deleted, its artifact bytes were deleted, or an upstream recipe step failed runtime `accepts` validation before an instance took the build. |

## Settings

Core's settings for builds:

| Setting | Default | |
|---|---|---|
| `BUILD_TIMEOUT` | `30m` | The [build timeout](#build-states), queued and again building. |
| `BUILD_FILE_MAX_SIZE` | 64 MiB | The largest [build file](#build-files) upload, at most 1 GiB. |
| `BUILD_ARTIFACT_MAX_SIZE` | 256 MiB | The artifact's and each [sidecar](#build-sidecars)'s `max_size` in a build request, at most 1 GiB. A build keeps the one it was offered with. |
| `BUILD_BUCKET` | `logos-builds` | The SeaweedFS bucket for build files, artifacts and sidecars. |

## In the app and the API

**Builds** lists an operation's builds, newest first and live while they run,
with search and filters by state and factory. **New build** opens the build
form, made from the factory's schema: what to build (description, target,
platform), the instance to build it (Auto, or a running instance, each with
its version, whether it is a development instance, its schema version where
it is another, and the picked commands it lacks; picking one whose schema
differs makes the form its schema's, carrying over what it has, and a build
made again keeps its pin while that instance runs), the commands as two lists, available and selected, with the
required ones fixed in place, the build parameters in the factory's groups,
and the connections; a JSON tab edits the same build as JSON. A build opens on
its **Pipeline** while it is queued or running, or when it failed or was
cancelled, and on its **Overview** once it succeeded; its **Connections**,
**Commands**, **Sidecars** (when the build produced [sidecars](#build-sidecars)),
**Targets** (for a build with a `bind` connection) and **JSON**
are beside them. The JSON tab has two views: **Build**, what it takes to build
it again, which pastes into a new build's JSON tab, and **Sent to factory**,
the `factory.build` request core sent, exactly as it went, with Download to save
those bytes and test a factory away from core. Operators cancel a build there while it runs, edit its description,
disable or allow new sessions from it, download or delete its artifact, **Build
again**, and delete the build (or select rows in the table to delete builds in
bulk). A factory's page under Modules shows what it builds: its targets,
build parameters and commands, each with its number (a field's `num`, a
channel's in its connection rows, a command's `op` and its params' `num`s),
for whoever writes a minion that reads them. The GraphQL types carry them too
(`ModuleField.num`, `BuildChannel.num`, `BuildCommand.op`). Its
[minion error codes](#minion-error-codes) are there as well, and on each of
its builds' Overview (`BuildSchema.errorCodes`). A succeeded build's
Overview also shows the artifact's `format`, `platform`, `traits` and grouped
`metadata` (`secret` values masked), rendered from `BuildArtifact.metadataFields`
(resolved from the schema the build was made with, so historical builds keep their
types and labels even when the factory upgrades or stops). On any
succeeded build with intact artifact bytes, **Bundle** offers compatible
`bundle` targets across registered factories (pre-filling the matching `inputs`
slot and locking `platform` when `platform_from` names it), **Bundle with
recipe** offers saved [build recipes](../build-recipes/) with a compatible
`input` root slot, and **Send to distribution** copies one or more build
artifacts directly into a new or existing distribution group
(`sendBuildArtifactsToDistribution`) without re-uploading. `bundle` builds omit
the **Connections**, **Commands** and **Targets** tabs and `allowNewSessions`
toggle, show **Built from** and **Bundled into** lineage links on **Overview**,
and can be filtered in **Builds** by `kind` (`MINION` or `BUNDLE`), `format` and
`traits`. For chaining multiple build and bundle steps into a single reusable
pipeline without storing intermediate bundle records, see
[Build Recipes](../build-recipes/).

The API is GraphQL: the queries `factoryKinds`, `buildFiles`, `builds` (paged,
with the same search and filters), `build` (its `request` is the
`factory.build` request as sent, JSON text), `buildLog` (paged by cursor) and
`minions`; the mutations `createBuild` (problems by place in the error's
`extensions.problems`; its `instance` pins the build, `FactoryKind.instances`
lists what it may name), `cancelBuild`, `updateBuildDescription`,
`setBuildAllowNewSessions`, `deleteBuild`, `deleteBuilds` (by ids or filter),
`deleteBuildArtifact` and `deleteBuildFile`; and the subscription
`buildChanged`. Bytes go over REST:
`POST /api/v1/build-files` uploads a build file (multipart: `operationId` and
`file`; 413 when it is too large), `GET /api/v1/builds/{id}/artifact`
downloads an artifact, and `GET /api/v1/builds/{id}/sidecars/{key}`
downloads a [build sidecar](#build-sidecars).

## Design notes

- **A build keeps the schema it was built with.** Instances of one kind can
  run different releases at once, during a rolling upgrade or for good,
  and declare different schemas under one `version` when a release adds
  commands or fixes params. The kind's latest schema for every session gave
  a minion params its code does not read, and took away commands it has;
  the most recent registration's for the latest swapped it with every
  restart. Keeping the schema the build was made with isolates running sessions
  from later releases.
- **An instance is offered what it can build.** An offer to an instance
  without a command the build has was refused, and the refusal failed the
  build while another instance could have built it. Core runs each
  instance's own check first, and a refusal passes the build on.
- **Legacy, not an alias.** A renamed command could have been an alias, its
  old `id` read as the new one, or a migration, rewriting the builds that
  name it. Either makes one number mean two things or rewrites what a
  minion was built with. A legacy command is the old one as it was: the
  minions built with it keep the op they know, new ones get a new op, and
  the schema says which builds can still be made.
- **Structured values are CBOR, not bytes.** Minions read CBOR already: a
  structured param's value goes as CBOR maps and arrays inside the task, not
  as an opaque byte string in an encoding each minion would have to read too.
  Formats differ by shape (what core checks, how the app edits it), never by
  encoding, so one minion decoder serves every format.
- **A structured value's format is checked.** A string's `format` is a hint:
  a wrong one costs a helper in the UI. A structured value's shapes what the
  minion parses, so core checks it, and a format core does not know is
  refused at registration rather than passed through unchecked.
- **Targets, not conditional fields.** What differs between a service
  executable and shellcode is mostly which parameters apply. A closed list of
  targets with their own fields is easy to validate and to render. Fields that
  show or hide depending on other values would need every consumer to evaluate
  conditions.
- **The factory states what its minions speak, and core checks it before
  building.** A minion reads one version of a channel's parameters. When a
  channel releases a new connection schema version, a factory that does not
  list it cannot build for that channel until it is updated, and the app says so
  instead of producing a minion that cannot read its own settings.
- **Connection parameters belong to the factory.** How a minion uses a channel
  (which method, which path) is the minion family's behaviour, not the
  channel's: a channel may accept whatever arrives. Keeping them out of the
  channel schema also keeps endpoints shareable by every factory. They travel
  next to the endpoint export rather than inside it, so a channel that later
  adds a field with the same key changes nothing for minions already built.
- **Core numbers the settings; the factory decides what to bake.** Numbering
  needs schemas only core holds together (each channel numbers its own
  fields), so core makes the numbered form once, alike for every factory, and
  sends it beside the JSON. Its part ends there: core neither knows nor
  checks what a factory builds into its minion, and a factory may use the
  config whole, in part, or not at all. Sending the whole request in CBOR
  instead would still leave the channels' fields for each factory to number,
  and would put the build's links, deadline and actor in the same blob as
  the settings, so baking it whole would no longer be safe.
- **Every module numbers its fields.** Channels and factories number every
  field (target fields and files too) whether anything reads them by number
  yet or not: numbers cost a schema nothing, a config can be made for any
  build through any channel, and a later reader by number (a target's values,
  a file) needs no new rule.
- **The SDK manages what it runs.** A factory's builds run inside
  factory-core, so only the SDK can count them, refuse new ones or change how
  many run at once. It serves that management itself, with the same keys on
  every factory, rather than leaving each factory to expose its internals.
- **Core owns identity and keys.** Core generates the build id and, for its
  own suite, the minion's keys; for a suite of the factory's own, the
  factory makes them over its link, and core keeps them. The keys pass
  through the factory into the artifact, and the factory keeps them nowhere
  else; core holds them for the minion's sessions. No form takes them: a
  build pasted from its JSON gets keys of its own.
- **Files and artifacts through core.** A build's links are core's own, paths
  on the address the factory already reaches core at, signed for that build:
  a factory needs no storage credentials and reaches only the objects of the
  build at hand, and works wherever it reaches core. Presigned URLs of the
  store itself would not: a factory on another host cannot resolve it
  (`seaweedfs-s3` is a name on core's network), and they would send a
  minion, its keys inside, to the store unencrypted. Core streams the bytes
  and caps an upload by its length. SHA-256 checks on
  both sides catch a damaged transfer, and core still holds a factory to
  `max_size` by the size its result reports, never reading more of an
  artifact than that.
- **Asynchronous, with progress and results as calls to core.** A build takes
  minutes, while management actions are synchronous and capped at 60 s. A result
  must be acknowledged, and a factory must learn when core gave up on a build,
  so progress and results are calls to `logos.core.rpc` rather than events on
  `logos.events`, as the [routing conventions](../amqp-conventions/#events-publishsubscribe)
  sketched.
- **Connections hold their own settings.** Endpoints spare retyping, but a
  build often needs a variation of one (another front, a different timeout) or
  a one-off address, and making an endpoint first meant leaving the build form.
  So a build's connection is filled in on the spot, from scratch or from an
  endpoint, and keeps its own copy: changing an endpoint changes nothing
  already built.
- **Notes stay in core.** Whatever a factory gets may end up inside the
  artifact, readable by anyone who captures the minion. A build's description
  and its connections' are the operators' notes ("dry run for the EU front"),
  so core keeps them in the build record and leaves them out of the request,
  the same way an endpoint's description is not part of its export.
- **Every build is a new minion.** Rebuilding the same identity would leave two
  artifacts answering as one minion.
- **Steps declared up front.** A percentage is a guess each factory makes its
  own way, and says neither what is happening nor where a build failed. A plan
  shows the whole build before it runs, and the step it fails in. It comes
  with the acceptance, an answer core always gets, rather than with progress,
  which may be lost: core then works out each stage from what did arrive.
- **Earlier builds are the templates.** Named presets of build settings were
  dropped before release: every build record already holds a complete set of
  settings that built, and Build again starts from it. A second kind of saved
  settings needed its own list, its own checks against changing schemas and its
  own hold on build files, for what a build record already gives.
- **Commands picked per build.** A minion that can do more than its job needs
  is more to find and more to lose when it is caught. So the factory declares
  what its minions can do, and the operator picks what each one does, the way
  they pick its target and values. What a minion can do is then known before
  it is built, from the build record, rather than reported by the factory
  afterwards. How tasks reach a command and what comes back is in [Tasks
  and Results](../minion-messages/tasks-and-results/).
- **`file` only in build schemas.** Only a build hands files to a module,
  and a command hands them to its minion. A property or an endpoint holding
  a file would need its own way to deliver it.
- **Minion error codes are only shown.** An exit code is all a minion that
  cannot start leaves behind, and only its factory knows what its own mean.
  So the factory declares them, and core shows them where an operator looks
  up a minion: nothing in core acts on a code yet. A code is a byte so that
  it means the same on every OS a target runs on.
- **Self-describing artifacts, with `metadata` on `artifact`.**
  Putting `format`, `platform`, `traits` and `metadata` together on `artifact`
  rather than splitting `metadata` onto the build record guarantees by
  construction that output metadata exists if and only if an artifact was
  produced, keeps traits (`export`, `signed`) next to their values (`exports`,
  `signer`), survives byte deletion (`deleted: true` keeps the artifact record
  while dropping the SeaweedFS object), and makes every artifact a portable,
  self-contained descriptor for task hooks and downstream tooling.
- **Static and optional traits.** Separating `traits` (true of every
  build of the target) from `optional_traits` (decided per build from its
  values, such as `signed` or `debug`) lets schemas advertise upfront both what
  a target guarantees and what it can emit, while catching misspelled traits at
  build end rather than passing arbitrary unvalidated strings.
- **Trait contracts on metadata, not a closed metadata schema.**
  Factories need freedom to report module-specific indicators (`mutex`,
  `pipe_name`, `imphash`, `invocation`) without a protocol release, while
  shared properties such as exported symbols (`export` → `exports`) or PIC
  offsets (`pic` → `entry_offset`) must use one key and type across factories.
  Binding standard keys to opt-in protocol traits, the way command `action`s
  bind standard params, gives both.
- **`metadataFields` from the build's schema.** Resolving
  `BuildArtifact.metadataFields` from the schema the build was made with
  rather than `factoryKinds` keeps `secret` masking, units, groups and formats
  intact for historical builds after a factory upgrades or deregisters.
- **Explicit `kind: "bundle"` on targets, not a separate module type.**
  Bundling needs the exact same async build pipeline, plan steps, live logs,
  SeaweedFS artifact storage, RBAC and management section that factories already
  have. Putting `kind: "minion" | "bundle"` per target lets a pure bundler
  register with zero channels, keys or commands while also letting a minion
  factory ship a companion loader or packer target without leaking minion fields
  or commands onto it — and keeps "does it produce a minion?" orthogonal to
  "does it consume build inputs?" (a stager `minion` target can still declare
  `inputs`).
- **First-class `target.inputs`, not a `build` `FieldSpec` type.**
  `FieldSpec` is shared across module management, channels, commands and status
  values, none of which take build artifacts. Declaring `inputs` with `accepts`
  directly on `BuildTarget` keeps `FieldSpec` free of artifact-matching rules,
  gives core and the UI direct knowledge of which targets can bundle a given
  build (**Bundle**) and which builds went into which slot (lineage), and
  delivers full artifact descriptors and `metadata` in `input_artifacts` rather
  than plain file bytes alone.
- **`platform_from` rather than free platform selection on native wrappers.**
  An archive outputs `any/any`, whereas a native PIC-to-EXE loader must output
  the exact architecture of its PIC input. Declaring `platform_from: "payload"`
  lets core derive and enforce the output platform automatically instead of
  asking the operator to pick it twice and failing mid-build on a mismatch.
- **Immutable input snapshots on the build record.** Copying each
  input build's or file's descriptor onto the bundle when queued lets operators delete or
  prune intermediate build artifacts without orphaning downstream bundles'
  provenance, following the same snapshot pattern open sessions use when their
  build record is deleted.
- **Sidecars by link, separate from `artifact.metadata`.** Small typed build
  outputs (`entry_offset`, `exports`, `mutex`) belong in `artifact.metadata` so
  forms, search and bundle `accepts` can inspect them directly. Linker maps,
  debug symbol files and obfuscation dictionaries can be megabytes of text or
  binary and have no input-form meaning: storing them as named sidecars keeps
  the 64 KiB `metadata` budget and RabbitMQ messages lean ([Architecture
  Rules](../../contributing/architecture-rules/), 10), lets operators inspect
  and download them in their own tab, and keeps them available by signed HTTP
  link to `factory.hello`, `factory.commands.prepare` and task hooks even after
  an operator deletes the deployable artifact bytes.
