---
title: "Tunnel Fronts"
---

A [tunnel](../minion-messages/tunnels/) task's streams are the minion's
sockets; what the operators' tools reach them through is core's, its
**front**. This page is core's side of it: the **operational ports** a
front listens on, the **desktops** core draws through guacd, and the
**recordings** it keeps of desktops and terminals. The streams themselves,
and the fronts whose streams differ (SOCKS, the HTTP proxy, a port
forward, a terminal), are in [Tunnels](../minion-messages/tunnels/); the
VPN front has its [own page](../vpn-front/).

## Operational ports

Core keeps a **range of ports** it may listen on for operators: the
operational ports. Each one in use serves one front for one task (a SOCKS
proxy, an HTTP proxy, a port forward, a terminal), and goes back to the
range when the task ends. A reverse tunnel takes none: the port it serves is the
minion's.

| Setting | Meaning |
|---|---|
| `OPERATIONAL_PORTS` | The ports core may open: ranges and single ports, `41000-41063,42000`. Empty (the default): none, and no tunnel can be opened. |
| `OPERATIONAL_BIND` | The address core listens on: `0.0.0.0` by default; `127.0.0.1` keeps them to the core host (an SSH forward to it, say). |
| `OPERATIONAL_ADDRESS` | The host or address operators connect to, as the web app shows it (`proxychains` lines, the proxy's address): core's public host when unset. |

- **Published by the deployment.** Docker Compose and the Helm chart publish
  the range, TCP and UDP, as they publish core's own ports.
- **Open to whoever reaches them.** Core's SOCKS and HTTP proxies, its
  forwards and a terminal's raw port take no credentials: a port is as
  private as the network in front of it, and a terminal's is a shell on the
  minion's host for whoever reaches it. The deployment's firewall lets the
  operators' addresses through, or `OPERATIONAL_BIND` keeps the ports on the
  core host.
- **Kept across restarts.** Core remembers which port serves which running
  task and its settings, and ensures stream numbers are never reused across a
  restart. A restart reopens the ports of tasks still running; one that
  cannot reopen ends its task, as Stop does. Streams do not outlive a
  restart: their clients' connections close, and the minion's sockets for
  them close when it next says anything of them (core answers `tunnel_close` 3).
- **Which port.** A tunnel whose `port` is 0 gets one its session took
  before: the one it last took for the same use (the same front and, for a
  forward or a desktop, the same destination; for a terminal, the same
  program), then the last for the same front, then the last for any. A
  session with none of those free gets one of the **least heated** ports at
  random: the ports taken the fewest times across all operations, so tunnels
  spread over the range rather than coming back to its first ports. A port
  named explicitly is taken as asked, and counted the same.
- **Who.** An operator of the operation opens and closes them, through the
  task; every member sees which are open, and the operation's **Ports**
  lists them.

## Desktops

A `tunnel` whose front is `rdp`, `vnc`, `ssh` or `telnet` is a desktop: a
[port forward](../minion-messages/tunnels/#port-forward) to a server of the
protocol's (`host:to`, its protocol's port when the task names none), which
core also draws in the web app through **guacd**, Apache Guacamole's proxy
daemon, a service of core's stack ([Core
Infrastructure](../../core-infrastructure/#guacd--desktops)). The minion
sees TCP streams, as a forward's: nothing of the protocol, and no module
changes for it.

- **Two ways in.** The **raw port**: an operator's own client on core's
  port, `mstsc /v:core:41009`, `vncviewer core::41010`, `ssh -p 41011 core`,
  `telnet core 41012`. The **web app**: the task's tab (RDP, VNC, SSH,
  Telnet) opens a desktop, guacd's session with the server **through the
  same port**: guacd connects to `GUACD_CORE_HOST:port`, core's name on
  their network, and each of its connections is a stream of the task, as
  any client's, its client the operator who opened the desktop
  (`web: <user>`, as a web terminal's). Core names them by guacd's
  address, as it reached guacd for the desktop: the first connection from
  there after that, and a later one (an RDP reconnect) while it is the
  task's one desktop from there; one no desktop names (two open at once)
  is `web (guacd <address>)`. That takes core reaching guacd at the
  address guacd connects from: in Kubernetes, a headless Service.
- **Each desktop opened is its own session** with the server: another
  operator's, or another tab's, logs in again. Watching another's session,
  file transfer and audio are not built yet. Closing an RDP desktop only
  disconnects it, Windows keeping the session signed in: the web app
  reminds the operator to sign out first as one connected closes (with
  Ctrl+Alt+Del, whose menu has Sign out), and the browser asks before the
  page is left.
- **Nothing of the operator's own** reaches the server by default: an RDP
  desktop is a monitor's size (not the pane's), in UTC (not the
  browser's time zone), Windows' as its client says, and named as a
  Windows computer is. A desktop closed while it opens is abandoned there:
  the web app opens none until its view has settled, and guacd stops
  connecting as its user leaves. What the server still sees is in [Design
  notes](#design-notes).
- **Each desktop opened is recorded** by core as it relays it, what it
  showed and the operator's mouse and keys, and plays in the task's
  Recordings tab, after the task ends too ([below](#recordings)). A client
  of the operator's own on the raw port is not.
- **The settings, each time one opens**: quality, keyboard layout,
  clipboard, view only and the rest of its front's
  ([below](#a-desktops-settings)), picked in the web app as it opens. The
  task keeps what is the same for every session: its server and its login.
- **The login** is the task's `credential`, which core resolves each time
  a desktop opens and gives guacd alone: RDP its username, realm (the
  domain) and password; VNC its password (and a username, for servers that
  ask one); SSH its username and password, or its key and passphrase;
  Telnet its username and password. The web app never gets it. With none,
  the server asks: Guacamole's `required` instruction, which the web app
  shows as a login form, its answers going to guacd as argument values. A
  credential gone, or of another type, refuses the desktop, saying so; the
  task's tab says it before one opens (GraphQL `MinionTunnel.login`, the
  credential's name, and `loginProblem`, why it would be refused).
- **No credentials on the raw port**, as on a forward's: whoever reaches it
  reaches the server. The web app's desktop is an operator's alone.
- **Only where core has a guacd** (`GUACD_ADDRESS`, and `GUACD_CORE_HOST`):
  without one, core offers no desktop front, and refuses a task naming one.
- **On every connection kind**, as a terminal: over a polling minion each
  screen update waits for its next check-in, slow, and the tab says so.

### A desktop's settings

How a session draws its desktop is picked as it opens, in the web app's
Open desktop form, each time at the defaults: GraphQL
`minionDesktopSettings(front)` serves the settings by front as fields, the
[socket](#the-desktops-socket) takes the values picked (`settings`), and core
checks them and gives guacd their params.
Reconnect opens another session with the settings the last one had;
nothing remembers them past it. A native client on the raw port has its
own.

| Setting | Fronts | What it is | guacd |
|---|---|---|---|
| `quality` | `rdp`, `vnc` | `speed`, `balanced` (the default), `best`: what the picture costs, the tunnel carrying every change of it | RDP: `speed` `disable-gfx` and `color-depth` 16 (the graphics pipeline takes 32-bit color alone), `balanced` `enable-font-smoothing`, `best` that, every effect (`enable-wallpaper`, `enable-theming`, `enable-desktop-composition`, `enable-full-window-drag`, `enable-menu-animations`) and `force-lossless`. VNC: `speed` Tight first in `encodings` (JPEG where the server speaks it), `quality-level` 3, `compress-level` 9; `balanced` guacd's own; `best` `force-lossless` |
| `keyboard` | `rdp` | the server's layout, which guacd presses keys for: one of guacd's 22 keymaps (`en-us-qwerty`, the default, `de-de-qwertz`, `fr-fr-azerty`, ...), or `failsafe`, each character as itself whatever the layout. A character no key of the layout makes goes as itself with any. | `server-layout` |
| `clipboard` | all | `both` (the default); `out`, the desktop's copies reach the operator alone; `in`, the operator's text reaches the desktop alone; `off`. The web app's clipboard panel shows the ways it goes. | `disable-copy`, `disable-paste` |
| `view_only` | all | no key or click reaches the server | `read-only` |
| `screen` | `rdp` | the desktop's size: a monitor's (`1920x1080`, the default, `1366x768`, `1536x864`, `1440x900`, `1280x720`, `1600x900`, `1280x1024`, `1680x1050`, `1920x1200`, `2560x1440`, `3840x2160`) at 96 DPI, the pane scaling it; or the pane's, `pane` changed live as the pane changes (RdpCoreTS 168 logs each), `pane-reconnect` reconnecting at each new size, for a server that cannot change it live. The pane's own size is odd (1320×541) and changes: a monitor's is what a server sees of Windows' own client | `width`, `height`, `dpi` 96; `resize-method` `display-update`, `reconnect` |
| `console` | `rdp` | the server's console (admin) session, as `mstsc /admin` opens it | `console` |
| `suspend_frame_acks` | `rdp` | the graphics pipeline's frames without the server waiting for the client to acknowledge each (MS-RDPEGFX's `SUSPEND_FRAME_ACKNOWLEDGEMENT`): a server that waits sends its next frames only as acks come back, a round trip later, so over a slow link the frames that answer input wait behind a video's. Off by default; nothing with the `speed` quality, which leaves the pipeline out | `suspend-frame-acks`: logos-guacd's own, sent only when on |
| `program`, `remote_app` | `rdp` | a program the session runs instead of the desktop, where the server's policy allows one; one RemoteApp shown alone (`\|\|notepad`) | `initial-program`, `remote-app` |
| `security`, `ignore_cert` | `rdp` | the security negotiated (`any`, the default, `nla`, `nla-ext`, `tls`, `rdp`); whether a certificate guacd cannot check is taken (yes by default: most RDP servers' are self-signed) | `security`, `ignore-cert` |
| `workstation_name` | `rdp` | the computer name NLA's login gives the server, which its logon events show (Security 4624 and 4625, Workstation Name): up to 15 letters, digits and hyphens, not digits alone, sent in capitals as Windows' own client sends it. A login in the session (`tls`, `rdp`) carries none | `workstation-name`: logos-guacd's own ([its patches](#guacd-takes-what-core-sends)) |
| `timezone` | `rdp`, `ssh` | the time zone the server is told the client is in, an IANA name (`Europe/Berlin`, `UTC`) that core checks: RDP's in the session's client info (RdpCoreTS 104 says its offset; the session's clock takes it only where the server allows time zone redirection, a policy Windows leaves off), SSH's as the session's `TZ`, where the server takes it (`AcceptEnv TZ`). None (the default): `UTC`, never the operator's own | `timezone` (logos-guacd reads it in again after setting `TZ`, which FreeRDP 3 read before, and has the time zones it reads it by) |
| `client_os` | `rdp` | the operating system the server is told the client runs (RdpCoreTS 169 logs it): `windows` (the default, 1 and 3, as `mstsc`), `linux` (4 and 7, as `xfreerdp`), `none` (0 and 0, guacd's own, which no other client sends) | `os-major-type`, `os-minor-type`: logos-guacd's own |
| `client_name` | `rdp` | the computer name the server's session shows (its `CLIENTNAME`, and Security 4778 and 4779, Client Name), as the workstation name is checked and sent. One computer has one name: either left out is the other, and with neither (the default) both are the task's own, `DESKTOP-` and seven capitals and digits as Windows names a new computer, drawn from the task's id, so every desktop of a tunnel is one computer to its server | `client-name` |
| `clipboard_encoding`, `cursor` | `vnc` | the server's clipboard text's encoding (`ISO8859-1`, VNC's own and the default; `UTF-8`, `UTF-16`, `CP1252`); the cursor drawn by the browser (`local`, the default) or by the server (`remote`) | `clipboard-encoding`, `cursor` |
| `color_scheme`, `font_size`, `scrollback` | `ssh`, `telnet` | the terminal's colors (`gray-black`, the default, `white-black`, `green-black`, `black-white`), its text (6 to 48 points, 12), the rows it keeps to scroll back to (0 to 10000, 1000) | `color-scheme`, `font-size`, `scrollback` |
| `command` | `ssh` | a command the server runs instead of a shell | `command` |
| `keepalive` | `ssh` | how often an idle session tells the server it is there: a duration, `0s` never (the default), at most `1h` | `server-alive-interval`, in whole seconds |
| `host_key` | `ssh` | the server's public key, as `ssh-keyscan` or a `known_hosts` line gives it (`ssh-ed25519 AAAA…`): the session opens only if the server holds it | `host-key`: a `known_hosts` line core writes for the address guacd connects to, `[GUACD_CORE_HOST]:port`, which libssh2 checks the key under |
| `username_prompt`, `password_prompt`, `login_success`, `login_failure` | `telnet` | regular expressions (POSIX extended, any case) for what the server says: the login's username and password typed after their prompts (guacd's defaults `[Ll]ogin:`, `[Pp]assword:`), the terminal hidden until success, the session ended on failure | `username-regex`, `password-regex`, `login-success-regex`, `login-failure-regex` |

The text settings are bounded (a program 1024 characters, a command and a
host key 2048, a prompt 256, a computer name 15, a time zone 64): the web app sends
them in the socket's URL.

A VNC desktop never resizes the server's screen: core always sends
`disable-display-resize` (`true`). guacd would otherwise ask a server that
can resize (ExtendedDesktopSize: TigerVNC, RealVNC's virtual mode) to take
the web app's pane size, changing the console's resolution under whoever
sits at it; the pane scales the server's screen instead, as the web app
never sends a VNC desktop its size.

#### guacd takes what core sends

A param with a value that guacd does not ask for (its `args`) refuses the
desktop, `0x0100`, naming it: guacd would leave it out, and the session
open as though it were not set. Core's guacd is
[logos-guacd](../../core-infrastructure/#guacd--desktops), guacamole-server
patched to support RDP `workstation-name`, `os-major-type` and
`os-minor-type`, `timezone` reload, `suspend-frame-acks`, and clean abort when
the viewer leaves before login completes. Another guacd opens no RDP desktop,
since every RDP desktop sends a workstation name. A password typed interactively
is no setting: guacd asks for it (`required`), and the answer goes to guacd alone.

### The desktop's socket

`GET /api/v1/minion-tasks/{id}/desktop?width=&height=&dpi=&settings=`, a
WebSocket with the subprotocol `guacamole`, for an operator of the task's
operation; its origin is checked as the GraphQL socket's. Core opens the
session in guacd with the validated [settings](#a-desktops-settings), the
task's operational port and resolved credential, and relays Guacamole
protocol instructions between the browser and guacd while recording the
session ([Recordings](#recordings)).

A desktop core or guacd does not open sends an `error` instruction with a
Guacamole status code (`0x0207` guacd not reached, `0x0204` the task's tunnel
not open, `0x0300` a setting refused, `0x0100` a param guacd does not take,
`0x0303` its login unusable, `0x0200` internal read error) and closes the
socket.

## Recordings

Core records each desktop the web app opens, and each terminal session,
as it relays them, one recording each:

- **A desktop's**, from the moment core asks guacd for the session:
  guacd's instructions as the web app got them, what the desktop showed
  (its layers and images, its cursor, a terminal's text as guacd drew
  it), and the operator's mouse and keys (`mouse` x, y, buttons and `key`
  keysym, pressed, as guacd's own recordings have them, each with a
  timestamp on guacd's clock: its last `sync`'s and the time since), each
  where it came, from guacd's first frame. That is guacd's own recording
  format: Guacamole's player plays it, and `guacenc` makes a video of it.
  A view-only desktop's holds no mouse or keys: its server took none.
  Core's own instructions (the tunnel's id, ping answers) are not in it,
  nor the web app's answers to a login the server asked for (argument
  values, not keys).
- **Not recorded: a desktop's raw port.** A client of the operator's own
  speaks to the server through the port end to end (RDP's and SSH's
  encrypted): core relays bytes it cannot read. Only the web app's
  desktops are recorded.
- **A terminal's**: every session of a
  [terminal](../minion-messages/tunnels/#terminal) task, the web
  terminal's and each client's of its raw port (a terminal's bytes are
  plain: core reads both), from its open to its end. An **asciicast v2**,
  which asciinema plays (`asciinema play file.cast`): a header line (its
  size, when it began, a title: `terminal · <client> · stream <n>`), then
  an event a line, `[seconds, code, data]`: `o` what the process wrote,
  `i` what was typed (a password typed at a prompt too: the terminal does
  not show it, the recording has it), `r` a new size (`COLSxROWS`: a web
  terminal's as it is resized). Each event's data is text: bytes cut
  inside a UTF-8 character go with the next of their direction, and bytes
  that are not UTF-8 are U+FFFD (the format holds text alone). A process
  that does not start fails its recording, why in `msg`, as the terminal
  said it.
- **Kept as it goes**, in core's recordings bucket
  (`DESKTOP_RECORDING_BUCKET`, `desktop-recordings`), flushed every few
  seconds so a restart loses at most the last few seconds.
- **A desktop's becomes a video** once it ended, where core has an
  encoder ([guacenc](../../core-infrastructure/#guacenc--recording-videos-optional)):
  H.264 in MP4, drawn by `guacenc` at the desktop's size (with its keystroke
  timeline preserved alongside it). Without an encoder none is converted. A
  terminal's is not converted: it is small already.
- **Task, session and machine**: each recording keeps the task that produced
  it, that task's session, and the machine key the session had when the
  recording began (the file browser's `FsMachineKey`, or `session:<id>` for a
  missing or ephemeral machine ID). The machine key stays with the recording
  if the session later reports a different one.
- **Metadata and state**: each recording tracks its number in the task (from
  1), `format` (`guac` or `asciicast`), operator and `client` (`web: <user>` or
  client address), terminal `stream`, desktop settings and dimensions,
  duration, state (`RECORDING`, `SAVED`, or `FAILED`), how it ended (`closed`,
  `desktop`, `process`, `task_ended`, `reset`, `core_stopped`, or
  `not_opened`), and video conversion state (`CONVERTING`, `CONVERTED`, or
  `FAILED`). The task counts its recordings (`MinionTask.recordings`), updating
  live as one starts, ends or is deleted.
- **Read** by anyone of the operation, viewers too: GraphQL
  `recordings(taskId, last, before)`, a task's, the latest first;
  `operationRecordings(operationId, machine, sessionId, front, since, last,
  before)`, an operation's, every task's, the latest first; `machine` and
  `sessionId` narrow it, together when both are given;
  `GET /api/v1/recordings/{id}`, one's file, an attachment
  (`desktop-<front>-<task>-<number>.guac`, or
  `terminal-<task>-<number>.cast`, `application/x-asciicast`), its parts
  one after another; a converted one's video
  (`desktop-<front>-<task>-<number>.mp4`, `video/mp4`, in ranges, to seek
  in), and `GET /api/v1/recordings/{id}/keys` its keys. One still
  recording reads as far as core kept it.
- **Kept until the operation is deleted**, after the task ends. An
  operator deletes one that ended (`deleteRecording`), its parts, video
  and keys with it. A retention cleanup
  ([Storage](../../storage/#retention-cleanups)) deletes the files of
  those that ended long ago, but those of tasks marked important, and keeps
  their records, marked cleaned up (`cleanedAt`): such a one is listed
  still, no longer plays, and its file answers 410.
- **In the web app**, a desktop or terminal task's Recordings tab lists
  them, downloads one's file and plays one, what was typed beside it, line
  by line, each line playing from where it began. A desktop's plays in
  Guacamole's player as it is read, or, converted, as a video in the
  browser's own player, its keys read as Guacamole's player reads them. A terminal's plays in the
  terminal player at its recorded sizes: pauses past 2 seconds are skipped
  unless turned off, at 1× to 16×, its keys named (`<Up>`, `<Ctrl+C>`). Its
  output also downloads as text (`terminal-<task>-<number>.txt`): the
  lines the terminal showed, scrollback and all, wrapped lines joined,
  without colours. A full-screen
  program's screens (an editor, `top`) are not in it, they are drawn on the
  terminal's other screen; what the shell wrote around them is.

A session's **Media** tab is its machine's media history: recordings and
screenshots from every session of that machine, newest first, each labeled
with its originating session. **All sessions** is the default; the session
selector narrows both lists to one. An operator can delete a recording or a
complete screenshot from these views; a screenshot can also be deleted from
its task view. Task Recordings tabs and live players remain task-scoped.
Media recorded before machine keys were kept is backfilled from its session;
one whose session is gone gets the private `session:<id>` key.

## Design notes

**A session's port comes back; a new one is a cold one.** An operator's
tools hold a tunnel's port (a `proxychains` line, a saved RDP connection,
a browser's proxy): opened again, the same tunnel on the same port keeps
them working, so core offers it before any other. Without that, the first
free port went to every new tunnel, and the range's first ports carried
nearly all of them, each seen by whatever watches the network in front of
core. Heat counts takings, not time held: a port's heat says how often
tools were pointed at it, and a count that only grows still spreads new
tunnels evenly, each cold port taken until it is as warm as the rest.

**What an RDP desktop still shows its server.** Its defaults say nothing
of the operator (above), but a desktop is still guacd's, not Windows'
own client, and a server's logs can tell: each connection comes from
127.0.0.1 where the minion forwards to its own host's port; the graphics
offered have no H.264 (guacd cannot decode it); the sign-in itself
(Security 4624 type 3 and 10, RCM 1149, LSM 21 to 25), and on a desktop
edition of Windows the console's user put out of their session. What is
done in the session leaves what it leaves for any client. These are
inherent, not settings.

**A desktop is a forward, drawn by core.** The minion carries a desktop as
it carries any forward's TCP streams, and knows nothing of RDP or VNC: a
new desktop protocol, or a setting, is core's and guacd's work alone, as
every front is.
