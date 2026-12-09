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
- **One core instance.** The listeners live in core's process, as its
  persistent connections do ([One core
  instance](../../architecture/#one-core-instance)): scaling out pins a
  port to the instance that holds it.
- **Kept, and opened again.** Core keeps which port serves which task
  (`operational_ports`: the port, its front, operation, session, task, who
  opened it and when, the task's `max_streams`, `timeout` and bandwidth
  cap, a forward's destination (a host and a port, or a path), its source
  address and TLS, whether its SOCKS takes UDP and BIND, a terminal's
  program, args and size, how many streams it opened, and the
  stream numbers it took, a thousand at a time: one write for a thousand
  streams, and a number never used twice, a restart's neither, as a
  restart goes on past the last thousand). A restart opens again the ports
  of tasks still running; one that does not open ends its task, as Stop does. Streams do
  not outlive a restart: their clients' connections close, and the minion's
  sockets for them close when it next says anything of them (core answers
  `tunnel_close` 3).
- **Which port.** A tunnel whose `port` is 0 gets one its session took
  before: the one it last took for the same use (the same front and, for a
  forward or a desktop, the same destination; for a terminal, the same
  program), then the last for the same front, then the last for any. A
  session with none of those free gets one of the **least heated** ports at
  random: the ports taken the fewest times, every operation's tunnels
  counted, so tunnels spread over the range rather than coming back to its
  first ports. Core keeps each session's uses (`operational_port_uses`: the
  port, the front, the destination or program, how many times, the first
  and the last), which go with their operation, and each port's heat
  (`operational_port_heat`: how many times it was taken, and the last),
  which holds nothing of an operation and stays. A port named is taken as
  asked, and counted the same.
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
Open desktop form, each time at the defaults: core defines the settings
by front (`pkg/desktops`), GraphQL `minionDesktopSettings(front)` serves
them as fields, the [socket](#the-desktops-socket) takes the values
picked (`settings`), and core checks them and gives guacd their params.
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
with patches of its own (`logos-core/deploy/guacd/patches`): a
`workstation-name` for RDP, NTLM's, which FreeRDP 3 takes
(`FreeRDP_SspiClientHostname`) where it would give the host's name;
`os-major-type` and `os-minor-type`, which guacd otherwise sends as 0;
the `timezone` read in again once guacd sets it; and an RDP connection
still opening abandoned as its last user leaves (FreeRDP's abort), rather
than logging in for no one, and failed rather than tried again without a
login when that user left at the login form. Another guacd opens no RDP
desktop, each of them sending a workstation name.
A password typed is no setting: guacd asks for it (`required`), and the
answer goes to guacd alone.

### The desktop's socket

`GET /api/v1/minion-tasks/{id}/desktop?width=&height=&dpi=&settings=`, a
WebSocket with the subprotocol `guacamole`, for an operator of the task's
operation; its origin is checked as the GraphQL socket's. It speaks
Guacamole's own protocol with the web app's Guacamole client (its
WebSocket tunnel), the client and guacd the same release:

1. Core sends the tunnel's id (the internal instruction `0.,36.<uuid>;`).
2. Core opens the session in guacd, as Guacamole's own web application
   does: `select` the protocol, guacd's `args`, then the display's `size`
   (a fixed screen's, RDP's by default, else the web app's pane in device
   pixels, with its DPI), `audio` and `video` (none), `image` (PNG, JPEG,
   WebP), the operator's `name` (no `timezone`: the browser's is not
   sent), and `connect` with guacd's version and each argument
   guacd asked for: the [settings](#a-desktops-settings)' params (`settings`,
   a JSON object of the front's, each left out at its default), then what
   no setting changes: the server, core's port for the task, the login, the
   credential's, and RDP's computer names that no setting gives (its
   `workstation-name` and `client-name`, as `client_name` says). guacd has
   10 seconds to be `ready`: core says why it is not before the web app's
   Guacamole tunnel gives up waiting for a word (15 seconds), which core
   sends none of meanwhile.
3. Once guacd is `ready`, core relays the session: guacd's instructions
   to the web app as they come, whole ones to a message (core's own, a
   ping's answer, go between them, and the web app's Guacamole tunnel
   parses its messages as one stream), the web app's instructions to
   guacd, but for its tunnel's own (opcode empty): a ping, which core
   answers. It records the session as it relays it
   ([Recordings](#recordings)). The session ends as either side ends it,
   and as either is gone: a web app that says nothing for a minute (its
   client pings every half second), or takes nothing for 10 seconds; guacd
   that takes nothing for 10 seconds, or says nothing for 15 (it sends a
   `nop` where it wrote nothing for 5 seconds: its keep-alive).

A desktop core or guacd does not open sends an `error` instruction (its
message and Guacamole status code: `0x0207` guacd not reached, `0x0204` the
task's tunnel not open, `0x0300` a setting refused, each by its key,
`0x0100` a param guacd does not take,
`0x0303` its login unusable, `0x0200` core could not read the task's port
or its login, guacd's own) and
closes the socket with the code as the reason, as Guacamole's tunnel reads
it. So does a session core ends: `0x0308` the web app silent, `0x0300` a
message from it not Guacamole's, `0x0202` guacd taking nothing or silent.
One guacd ends closes the socket with no reason (guacd's own `error` comes
first where it says why); a web app that takes nothing is not told: its
socket closes.

## Recordings

Core records each desktop the web app opens, and each terminal session,
as it relays them (`pkg/recordings`), one recording each:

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
  (`DESKTOP_RECORDING_BUCKET`, `desktop-recordings`: named when desktops
  alone were recorded), in parts (`parts/<recording>/<n>`, from 0): one
  every 5 seconds, or at 4 MiB. A core that stops loses what it had not
  kept, its last seconds at most. A part the store does not take is tried
  again at the head of the next; past 32 MiB held, what comes is dropped,
  whole instructions or events at a time, and counted (`lost`): the
  recording plays past them.
- **A desktop's becomes a video** once it ended, where core has an
  encoder ([guacenc](../../core-infrastructure/#guacenc--recording-videos-optional)):
  H.264 in MP4 (`video/<recording>.mp4`), drawn by `guacenc` at the
  desktop's size, a tenth to a fiftieth of its parts' bytes. Its keys are
  kept beside it first (`keys/<recording>.json`: guacd's first `sync`, and
  each `key` instruction's keysym, pressed and timestamp), then its parts
  are deleted. Core converts one at a time, the oldest first, those made
  before it had an encoder too. An encoder that does not answer is asked
  again later, the pauses growing; one that fails a recording 5 times
  leaves it as it was, its parts kept and played as before. Without an
  encoder none is converted. A terminal's is not: it is small already.
- **Its record** (`desktop_recordings`, named likewise): its number in the
  task, from 1; its `format` (`guac`, a desktop's; `asciicast`, a
  terminal's); who opened it and when (an operator's id and name; none for
  a raw terminal client) and its `client` as the task's streams say it
  (`web: <user>`, or the client's address); a terminal's `stream`; the
  settings a desktop opened with, as the web app sent them; its size (a
  desktop's display in pixels, a terminal's columns and rows); its parts
  and their bytes; how long it plays (a desktop's from guacd's first frame
  to its last, a terminal's to its last event); and its state:
  `RECORDING`, `SAVED` once it ended, or `FAILED`, not opened (nothing
  recorded). How it ended (`end`): `closed` (the web app closed the
  desktop or the terminal, or a raw client left), `desktop` (guacd ended
  it: the server's end, or an error, its message in `msg`), `process`
  (the terminal's process ended: its exit in `msg`, `exit 0`),
  `task_ended` (the task was stopped), `reset` (the minion lost the
  terminal's stream), `core_stopped` (core stopped while it recorded: a
  sweep each minute ends a recording whose core has not written its record
  for 2 minutes, as far as its parts go) or `not_opened` (why, in `msg`).
  A desktop's video (`video`): `CONVERTING`, `CONVERTED` (its bytes,
  `video_size`) or `FAILED` (why, in `video_error`); none until it is
  converted.
  The task counts its recordings (`MinionTask.recordings`), and its live
  updates say it as one starts, ends or is deleted.
- **Read** by anyone of the operation, viewers too: GraphQL
  `recordings(taskId, last, before)`, a task's, the latest first;
  `operationRecordings(operationId, sessionId, front, since, last,
  before)`, an operation's, every task's, the latest first;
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
  browser's own player, its keys read as Guacamole's player reads them. A terminal's plays in xterm.js, as the
  Terminal tab draws one, at its sizes: pauses past 2 seconds are skipped
  unless turned off, at 1× to 16×, its keys named (`<Up>`, `<Ctrl+C>`). Its
  output also downloads as text (`terminal-<task>-<number>.txt`): the
  lines the terminal showed, scrollback and all, wrapped lines joined,
  without colours, made in the browser by xterm.js. A full-screen
  program's screens (an editor, `top`) are not in it, they are drawn on the
  terminal's other screen; what the shell wrote around them is.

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

**Core records a desktop, not guacd.** guacd can record a session itself,
but into files on its own disk: core would need to share a volume with it,
which a chart that runs guacd as a Deployment of its own does not give.
Core relays every byte of a desktop anyway, and writes what guacd would,
in guacd's format: the same player plays it, and the parts go to the
object store core keeps the minions' files in.

**Parts, never joined.** An object in the store is written whole, and a
recording grows for hours: parts of a few seconds keep what a core that
stops loses small, and read one after another they are the recording, so
nothing joins them, and no join is left half done by a core that
stopped.
