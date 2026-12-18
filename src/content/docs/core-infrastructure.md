---
title: "Core Infrastructure"
---

This page maps the infrastructure services that support the Logos platform: what each one does, why it was chosen, and what connects to it.

For architectural rationale see the [Architecture](../architecture/). For core server responsibilities see [Core Responsibilities](../core-responsibilities/).

## Infrastructure Topology

```mermaid
graph TD
    OP[Operators' browsers and API clients]

    subgraph compose["logos-core Compose stack"]
        NGX[nginx]
        CS[Core Server]
        WEB[Web app]
        HP[hocuspocus]
        GD[guacd]
        GE[guacenc, optional]
        RMQ[(RabbitMQ)]
        DB[(MongoDB)]
        RDS[(Redis)]
        SFS[(SeaweedFS)]
        KC[Keycloak, sso profile]
    end

    subgraph modules["Modules: Compose projects of their own, on core's network"]
        CH[Channel Modules]
        IP[Factory Modules]
    end

    OP -- "HTTPS" --> NGX
    NGX -- "/api/" --> CS
    NGX -- "/api/v1/ws/wiki/" --> HP
    NGX -- "/" --> WEB
    CS -. "OIDC" .-> KC
    CS -- "desktop sessions, Guacamole protocol" --> GD
    GD -- "a desktop's server, through its task's port" --> CS
    CS -. "a recording in, its video out, HTTP" .-> GE

    CH -- "sync call, control link, connection sockets" --> CS
    CH -- "AMQP" --> RMQ
    IP -- "AMQP" --> RMQ
    CS -- "AMQP" --> RMQ

    CS -- "read/write" --> DB
    HP -- "wiki documents" --> DB
    CS -- "sessions, caches" --> RDS
    CS -- "objects (S3 API)" --> SFS
    IP -- "build files, artifacts, factory link" --> CS
```

## RabbitMQ — Message Bus

- **Role**: the control plane between core and every module:
  - module lifecycle (register, heartbeat, deregister: module → core);
  - management, configuration, actions and the live log tail (core → module);
  - builds (`factory.build` and `.cancel`: core → factory; `.progress` and
    `.result`: factory → core);
  - live log batches;
  - core's lifecycle events.

  It does **not** carry minion traffic, which takes the data plane's
  [three paths](../contracts/channel-core-connections/#three-paths). Core does
  not start without the broker.
- **Why RabbitMQ**: mature AMQP broker with exchange/queue routing patterns suited to module-type-based message routing.
- **Connections**: Core Server, Channel Modules, Factory Modules, all over AMQP.
  Today they share one broker account. Per-module accounts and queue
  permissions are planned.
- **Reached**: on core's own network, plain AMQP on 5672, which the host
  alone publishes (`127.0.0.1`); from another host, AMQP over TLS on 5671 at
  core's front, which ends the TLS with its own certificate and passes the
  connection on ([How modules reach core](#how-modules-reach-core)). What
  crosses the broker (credentials in build requests, link secrets) never
  crosses a network in clear.

See [AMQP Routing Conventions](../contracts/amqp-conventions/) for the queues and exchanges.

## MongoDB — Persistence Layer

- **Role**: core's durable storage for users, operations and their members, API
  keys, module registrations and desired configurations, channel endpoints,
  builds and minions, sessions, tasks, findings (hosts, credentials, hashes),
  the wiki, and the operators' task board.
- **Why MongoDB**: schema-flexible document model suited to evolving module
  schemas and operational event data.
- **Connections**: Core Server, and hocuspocus for the wiki documents it edits.
  Modules never reach the database.

:::note
MongoDB stores the **desired** configuration of each managed module instance,
its change history and action invocations. The module itself persists nothing:
it applies what core sends at registration and on every change, and reports
what it applied. See [Module Management](../contracts/module-management/).
Module logs are never stored in core.
:::

:::note
MongoDB resolves the database engine decision listed as pending in the
[Architecture](../architecture/#pending-decisions).
:::

## Redis — Sessions and Caches

- **Role**: ephemeral state and caches — active operator login sessions
  (required: core does not start without Redis), short-lived caches, and minion
  message replay windows
  ([Freshness and replay](../contracts/minion-messages/wire-format/#freshness-and-replay)).
- **Connections**: Core Server only.

## SeaweedFS — Blob Storage

- **Role**: object storage behind an S3-compatible API, by bucket:
  - `wiki-images`, `wiki-files`: what operators attach to the wiki;
  - `skills`: AI agent skill bundles operators publish;
  - `logos-builds`: files uploaded for builds, and build artifacts;
  - `minion-files`: the files minions send core (a download, or a stream kept
    as it passed);
  - `desktop-recordings`: the desktops' and the terminals' recordings,
    each in parts as core kept it
    ([Recordings](../contracts/tunnel-fronts/#recordings));
  - `operation-files`: the files operators keep in an operation, in
    groups, on its Distributions page, each as it was uploaded.
- **Volumes**: each bucket keeps its objects in volumes of its own, and a
  volume server has room for about one volume per size limit of a volume
  in its free disk: per GB, as the Compose file's image and the Helm
  chart cap a volume at 1 GB. A bucket grows one volume at a time
  (`WEED_MASTER_VOLUME_GROWTH_COPY_1=1` on the master, in the Compose
  file and the Helm chart's values). SeaweedFS's default of 7 would have
  the seven buckets take 49 volumes before they hold anything: on a small
  disk the bucket written last would fail every write ("no free volumes
  left"). A bucket that cannot grow needs free disk on the volume server.
- **Watched and maintained** on the admins' Storage page: what each
  bucket holds, the slots left, reclaiming deleted files' space, and the
  retention cleanups of recordings (`SEAWEEDFS_MASTER_URL`:
  [Storage](../storage/)).
- **Why SeaweedFS**: lightweight, self-hosted, S3-compatible API. Avoids external cloud dependencies and keeps binary blobs out of the document database.
- **Connections**: Core Server alone reads and writes. A factory never
  reaches it: a build's files and its artifact go through core, which
  streams them from and into `logos-builds` (the links each `factory.build`
  carries: [Minion Build](../contracts/minion-build/#build-files)). Nor does
  a channel: the operation file a fetch is granted comes from core, on the
  link the grant carries ([File Distribution](../contracts/file-distribution/#asking-for-a-file)). Core
  then reads the artifact back to check its size and SHA-256.

## nginx — Core's front

- **Role**: the entrypoint for operators and modules: TLS (and HTTP/2) on
  443, plain HTTP on 80, AMQP over TLS on 5671 (core's RabbitMQ, for modules
  on another host: the TLS ends here, with the HTTPS certificate, and the
  connection goes on in plain AMQP on core's network), and routes:
  - `/api/` (the APIs, and the channels' sync call) → core;
  - the WebSockets, each with its upgrade and a day's timeouts: the wiki
    (`/api/v1/ws/wiki/` → hocuspocus), GraphQL subscriptions, the VPN
    link, a task's terminal, and the modules' own: a channel's control
    link (`/api/channel/link`) and connection sockets
    (`/api/channel/connection`), a factory's factory link
    (`/api/factory/link`);
  - task files, operation files and minion streams, unbuffered and
    without nginx's body limit, and the files of the fetches core grants
    channels (`/api/channel/distribution/`), unbuffered;
  - `/` → the web app.
- **The image**: `ghcr.io/logoscore/logos-nginx` (tags `latest`, `main`,
  `sha-<commit>`), used by both production deployments and the dev stack. Set by
  environment:

  | Variable | Default | |
  |---|---|---|
  | `LOGOS_BACKEND` | `core:8002` | core, `host:port` |
  | `LOGOS_FRONTEND` | `frontend:80` | the web app |
  | `LOGOS_HOCUSPOCUS` | `hocuspocus:1234` | the wiki's collaboration server |
  | `LOGOS_SERVER_NAME` | `_` (any) | the names the servers answer to, and a generated certificate is for |
  | `LOGOS_HTTP` | `serve` | plain HTTP serves the app (`serve`), or redirects to HTTPS (`redirect`); `/healthz` answers either way |
  | `LOGOS_TLS_CERT`, `LOGOS_TLS_KEY` | `/etc/nginx/certs/tls.crt`, `tls.key` | the certificate to serve |
  | `LOGOS_TLS_PIN` | `auto` | whether clients pin the certificate: `auto` when no authority the image knows signs it (a self-signed one), `always`, `never` |
  | `LOGOS_AMQP` | `rabbitmq:5672` | core's RabbitMQ, `host:port`, for AMQP over TLS on 5671 (modules on another host); `off` leaves 5671 closed |

- **Certificates**: the one mounted at `LOGOS_TLS_CERT` and `LOGOS_TLS_KEY`.
  Without one, the image makes a self-signed certificate for
  `LOGOS_SERVER_NAME` and localhost, valid ten years, in
  `/etc/nginx/logos-certs`: mount a volume there to keep it across
  containers. Either way it logs the certificate's SHA-256 fingerprint at
  start, ready for modules' `LOGOS_CORE_CERT_SHA256` ([How modules reach
  core](#how-modules-reach-core)).
- **Pins**: a certificate clients pin (`LOGOS_TLS_PIN`), the HTTPS server
  tells core on every `/api/` request: `X-Logos-Cert-SHA256` (its
  fingerprint) and `X-Logos-Cert-Pin` (its public key's, `sha256//…`, as
  curl's `--pinnedpubkey` takes it), never a client's own. Core's
  `/status` gives them back as `front_cert`, and the VPN's Connect a
  machine lines pin them ([Installing](../contracts/vpn-front/#installing)).
  Plain HTTP says none.
- **More**: `*.conf` files mounted in `/etc/nginx/logos-extra` are included
  in both servers (locations of a deployment's own); `/etc/nginx/conf.d`
  takes whole servers.
- **Kubernetes**: the Helm chart's Ingress instead (ingress-nginx), whose
  WebSocket upgrades need no configuration.

## How modules reach core

A module reaches core two ways: over AMQP, through RabbitMQ (registration,
management, builds), and over HTTP(S), at core's base URL (its environment's
`LOGOS_CORE_BASE_URL`, by convention): the
channels' sync call, control link and connection sockets; a factory's
build files and artifacts (every factory's: the links a build carries are
paths on that URL) and its factory link. That URL is core itself
(`http://logos-core-dev:8002` from a module on the dev stack's network), or
its front over HTTPS. Nothing else
of core's stack is reached: a module on another host needs core's URL and
its RabbitMQ, no store.

**The broker's settings**, the same in every module (module-core's
`module.BrokerURL`):

| Setting | Default | |
|---|---|---|
| `RABBITMQ_HOST`, `RABBITMQ_PORT` | `localhost`, `5672` (`5671` with TLS) | where the broker is: RabbitMQ on core's network (`logos-rabbitmq`), or core's front from another host |
| `RABBITMQ_USER`, `RABBITMQ_PASSWORD` | `logos`, none: required | core's `RABBITMQ_DEFAULT_USER` and `RABBITMQ_DEFAULT_PASS` |
| `RABBITMQ_VHOST` | `/` | |
| `RABBITMQ_TLS` | `false` | `true`: AMQP over TLS (`amqps`), to the front's 5671, trusting its certificate as the settings below say: one certificate serves both HTTPS and AMQP |

A module on core's network keeps plain AMQP; one on another host sets
`RABBITMQ_HOST` to core's front and `RABBITMQ_TLS=true`, and the 5672 and
15672 RabbitMQ publishes stay on the host (`127.0.0.1`), as do MongoDB,
Redis and S3.

When core or its RabbitMQ restarts, a module registers again on its own
(module-core's `module.Run`): it reconnects to the broker with backoff, and
since every call to core has a deadline, a register or
`heartbeat_grace_misses` heartbeats in a row with no answer start a new
session ([A module core does not
answer](../contracts/module-lifecycle/#moduleheartbeat)). Nothing waits on the
data plane: while core is away a channel answers its minions as it answers any
failure, and closes a minion's WebSocket with core's socket, so the minion
reconnects.

A front whose certificate no system trusts (a self-signed one) takes one of
three settings, the same in every module (module-core's `coretls`, used by
channel-core and factory-core for every request to core, and by `module.Run`
for AMQP over TLS):

| Setting | The module trusts |
|---|---|
| `LOGOS_CORE_CA_FILE` | the certificates in this PEM file, beside the system's: core's own self-signed certificate, or the authority that issued it. Still verified, the host name included: the certificate must name the host in the URL. |
| `LOGOS_CORE_CERT_SHA256` | exactly the certificate with this SHA-256 fingerprint (hex, colons allowed, as openssl and the front's log print it), whatever signed it and whatever name it carries. Nothing to copy to each module. |
| `LOGOS_CORE_TLS_INSECURE=true` | any certificate: none is verified, and anyone between the module and core can read and change what passes. Logged as a warning at start. |

One at a time: the first set of insecure, the fingerprint, the CA file
decides. A setting that does not read stops the module at start
(factory-core checks it in `factory.Run`), or fails every request to core,
saying which (channel-core's clients).

## hocuspocus — Wiki Collaboration

- **Role**: the real-time collaboration server behind the wiki editor
  (WebSocket). It reads and writes wiki documents in MongoDB itself.

## guacd — Desktops

- **Role**: Apache Guacamole's proxy daemon, which draws the tunnels'
  [desktop fronts](../contracts/tunnel-fronts/#desktops) (RDP, VNC,
  SSH, Telnet) for the web app. Core opens each desktop's session there and
  relays it to the web app's Guacamole client over the desktop's socket;
  guacd speaks the protocol to the desktop's server through core's
  operational port for its task, which reaches the server through the
  minion.
- **Configuration**: core's `GUACD_ADDRESS` (`guacd:4822`) and
  `GUACD_CORE_HOST`, the name guacd reaches core's operational ports at on
  their network (`core-dev` in the development stack). Without them core
  offers no desktop front; guacd needs no settings of its own.
- **Reach**: core alone: guacd is never published, and holds nothing.
  Credentials go from core to guacd on their network, in its connect.
  Core reaches guacd at guacd's own address (Helm: a headless Service),
  the one guacd connects to the operational ports from, by which a
  tunnel's streams list names each desktop's connections by its
  operator.
  guacd records nothing either: core records each desktop as it relays it
  ([Recordings](../contracts/tunnel-fronts/#recordings)).
- **Image**: `ghcr.io/logoscore/logos-guacd`, guacamole-server built against
  **FreeRDP 3** with `tzdata` and Logos's RDP patches (workstation name, client
  OS, time zone reload, frame-ack suspension, and clean abort when a viewer
  leaves before login). Run the tag pinned in core's Compose file and Helm
  values rather than upstream `guacamole/guacd` (whose FreeRDP 2 build aborts
  RDP sessions resized during a paint, GUACAMOLE-2078).

## guacenc — Recording videos (optional)

- **Role**: converts ended desktop recordings
  ([Recordings](../contracts/tunnel-fronts/#recordings)) and
  [media stream](../contracts/task-results-and-actions/#media_stream) recordings
  into compact H.264/AAC MP4 videos (plus audio peak/loudness timelines for
  media streams), using `guacenc` and `ffmpeg`.
- **Configuration**: core's `GUACENC_URL` (`http://guacenc:4823`): the
  development stack sets it (empty in `.env` turns it off), and the Helm
  chart when `guacenc.enabled` (on by default; `guacenc.tmpSize` the room a
  recording takes while it encodes).
  **Optional**: without it core converts nothing, and every recording
  stays as it was recorded, played by Guacamole's player. With it set but
  the encoder away, recordings wait, playable as they are, and core asks
  again later; once it answers, those left are converted, the oldest
  first.
- **Reach**: core alone, as guacd; it keeps nothing past a conversion.
- **Image**: the `ghcr.io/logoscore/logos-guacd` image (which includes `ffmpeg`)
  run in its own container with the encoder worker entrypoint, keeping encoding
  CPU load isolated from live desktop sessions.

## Keycloak — Single Sign-On (optional)

- **Role**: a development identity provider for OIDC login, under the Compose
  `sso` profile. Core accepts any OIDC provider; without one, operators sign in
  with a local password.

## Deployment

- **Docker Compose** (`logos-core/docker-compose.yml`) publishes RabbitMQ
  (5672, 15672), MongoDB, Redis and S3 on `127.0.0.1` alone, and the front
  on 8080, 8443 and 5671 (AMQP over TLS). It runs the development
  stack: core (`core-dev`, rebuilt as its code changes), the web app,
  hocuspocus, guacd, guacenc and nginx (the `development` profile), RabbitMQ, MongoDB, Redis,
  SeaweedFS (master, volume, filer and S3 gateway), and Keycloak (the `sso`
  profile). [Development Stack](../contributing/development-stack/) runs it.
- **Modules** are not part of it. Each module repository has a Compose project
  of its own, which joins core's network (`logos-core_logos`). Its instance
  registers with core when it starts.
- **Kubernetes**: a Helm chart (`logos-core/deploy/helm/logos`, with a kind
  configuration for local clusters) deploys core, its stores, guacd, guacenc (when enabled) and RabbitMQ.
  Modules are not in it. Its RabbitMQ takes AMQP over TLS on 5671 itself
  (a certificate the chart makes, or the Ingress's: `rabbitmq.auth.tls`),
  which modules outside the cluster reach as the deployment exposes it
  (`rabbitmq.service.type`); plain 5672 stays inside the cluster.

### Built-in process marks

A deployment's own marks on processes by name, which every user sees in
process lists ([Task Results and
Actions](../contracts/task-results-and-actions/#process_list), Marks) until
they clear one or set their own. Core reads them once, at start, from
`/etc/logos/builtin-process-marks.json`, a file the deployment mounts:
without one, or with an empty one, there are none. The file is a JSON array
of marks:

```json
[
  { "name": "lsass.exe", "color": "red-strong", "icon": "ShieldAlert" },
  { "name": "sshd", "color": "blue-soft", "emoji": "🔑" },
  { "name": "explorer.exe", "color": "ghost" }
]
```

| Field | |
|---|---|
| `name` | The processes' name, 1 to 255 bytes, matched whatever its case (`LSASS.EXE` is `lsass.exe`). One mark a name. |
| `color` | A color, `<hue>-<strength>`: a hue of `red`, `orange`, `amber`, `yellow`, `lime`, `green`, `teal`, `cyan`, `blue`, `indigo`, `violet` or `pink`, a strength of `soft`, `medium` or `strong`. Or a style in its place: `haxor`, `rainbow`, `amber-crt`, `synthwave`, `glitch`, `on-fire`, `gold` or `ghost`. |
| `icon` | A [lucide](https://lucide.dev/icons/) icon's name as the web app writes it (`ShieldAlert`), or `si:<slug>` for a brand's (`si:github`). |
| `emoji` | The emoji itself (`"🔑"`), not its code points. |

A mark has a `name` and at least one of the others, and an icon or an
emoji, not both. The web app's mark dialog gives each value in its
tooltips.

- **Docker Compose**: a bind mount on core's service, the file readable by
  core's user (uid 10001: mode `0644` is):

  ```yaml
  services:
    core:
      volumes:
        - ./builtin-process-marks.json:/etc/logos/builtin-process-marks.json:ro
  ```

- **Helm**: the marks as a list in `core.builtinProcessMarks`, the same
  fields in YAML; the chart writes them to a ConfigMap mounted at that path.
- **A change** takes effect when core restarts (the chart rolls its pod).
- **Core logs** how many marks it read, at start. A file that does not read,
  or is not a JSON array of marks, gives none, logged as an error, and core
  starts all the same. A mark that does not check, or a second one for a
  name, is left out and logged as a warning, with its place in the array;
  the others are used.
- **Users' own marks and clearings stay**, whatever the file says: a user who
  cleared a mark the file then drops, and later has again, still sees none.

## Observability

Nothing is collected centrally yet:

- Module logs are relayed live to an operator who watches them, and never
  stored ([Module Logs](../contracts/module-logs/)).
- Core publishes lifecycle events on `logos.events` that nothing consumes.
- The sync reply returns the request's W3C `traceparent` header.

Distributed tracing of the data plane was designed (the OpenTelemetry SDK in
the channel and core, an OpenTelemetry Collector gateway, Grafana Tempo storing
traces in SeaweedFS, Grafana) and is planned. None of it runs.

## Service Communication Summary

| From | To | Protocol | Purpose |
|---|---|---|---|
| Operators, API clients | nginx | HTTPS | Web app, GraphQL, REST, MCP |
| Core Server | RabbitMQ | AMQP | Lifecycle, management, log tail, builds, lifecycle events |
| Channel Modules | RabbitMQ | AMQP | Lifecycle RPC, serving management and the log tail, log batches |
| Factory Modules | RabbitMQ | AMQP | The same, and builds |
| Channel Modules | Core Server (or its front) | HTTP(S) | Minion sync (`POST /api/channel/sync`); WebSockets: the control link, connection sockets; distributed files (`/api/channel/distribution/`) |
| Factory Modules | Core Server (or its front) | HTTP(S) | WebSocket: the factory link, for a factory that translates its minions' codec |
| Core Server | MongoDB | MongoDB wire protocol | Persistence |
| hocuspocus | MongoDB | MongoDB wire protocol | Wiki documents |
| Core Server | guacd | Guacamole protocol (TCP 4822) | Desktop sessions, relayed to the web app |
| guacd | Core Server's operational ports | RDP, VNC, SSH, Telnet | A desktop's server, through its task's port and minion |
| Core Server | guacenc | HTTP (4823) | A desktop's or a media stream's recording in, its video out |
| Core Server | Redis | RESP | Sessions, caches, replay windows |
| Core Server | SeaweedFS | HTTP (S3-compatible) | Object storage |
| Core Server | SeaweedFS master and volume servers | HTTP, gRPC | Storage page status, adding volumes, and reclaiming space |
| Factory Modules | Core Server (or its front) | HTTP(S) | Build files in, artifacts out (`/api/factory/builds/`) |
