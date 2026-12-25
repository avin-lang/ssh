# Design decisions

Each entry is **Proposed** (2026-11-17, branch `binding`), for the director to settle on the user's
delegation. Entries marked **Review with the user** are the debatable ones.

## libssh2 runs non-blocking, and every wait is a `select` on the session's descriptor

Every session is set non-blocking. A call that would wait answers `LIBSSH2_ERROR_EAGAIN`; the package
asks `libssh2_session_block_directions` whether part of a packet waits to go out, and waits in a
`select` with a `writable()` arm where it does and a `readable()` arm where it does not, over a small
`Readiness`/`Writability` of its own on the descriptor (`poll` with a zero timeout says whether it is
ready now). The runtime's poller
watches the descriptor, so a lightweight thread parks without holding its worker, the wait is a
cancellation point (a `withTimeout`, `withDeadline` or a cancelled scope ends it), and an `after`
arm carries the session's own timeout and the keepalive's next due time. *Alternatives*: blocking
libssh2 calls marked `blocking` (one worker held per waiting session: 200 sessions would want 200
workers, and nothing could cancel a wait); shelling out to `ssh` (the user chose libssh2).

## The session owns a descriptor of its own

`Session.connect` makes the connection with `TcpStream.connect` (so name lookup and connecting are
the runtime's, cancellable), `dup`s its descriptor, and closes the stream at once. The session
`holds:` the duplicate from the handshake on, and its release shuts it down, frees the session without
ever making it blocking, and closes it, so a finalizer never waits on a silent server (see "Closing
never waits for a host that has gone"). *Alternatives*: keeping the `TcpStream` open beside
the session (two owners of one socket; the stream's finalizer and the session's release in either
order); handing libssh2 the stream's own descriptor (closed under it by the stream, and its number
reused). **Review with the user**: the release says nothing to the server; `close()` is where the
goodbye is said.

## A wait cut off leaves the session `Interrupted`

A wait that runs past the session's `timeout`, or whose thread is cancelled, leaves the operation it
was part of half done: libssh2's state machines (a login, a channel request, a write already
partly sent) can only be continued with the same call. So every later operation on the session
answers `Interrupted` (or the `TimedOut` that caused it, once), and `close()` gives everything back
without waiting on the server. A cancelled thread is noticed through a flag set around each park,
which the cancellation leaves set. *Alternatives*: resuming the cut-off call on the next operation
(the program would have to repeat exactly what it was doing); treating a read's timeout as harmless
(true of reads alone, and a rule per operation is easy to get wrong). **Review with the user**: a
read that times out also ends the session.

## Output comes as chunks from `next()`, not as two `Reader`s

`Exec.next()` answers the next piece of output from whichever stream has one, `Stdout(bytes)` or
`Stderr(bytes)`, each at most one 32 KiB read, so a program follows both streams as they arrive with
bounded memory and cannot deadlock on the stream it is not reading. `StderrMode.Merge` and `Discard`
give one stream (libssh2's own merge or drop). Standard input is `stdin(bytes)` and `closeStdin()`,
and `Exec` is an `io.ByteWriter` through `write`. *Alternatives*: a `Reader` per stream (a program
reading standard output to its end while standard error fills the channel's 2 MB window stops for
ever); a channel of chunks fed by a thread of its own (a second thread per command, and the session
would have to be shared between the two). **Review with the user**: whether `Exec` should also be a
`Reader` of the merged stream.

## `run` keeps the first `limit` bytes of each stream and reads the rest

`run(command, limit = 16 MiB)` answers `Output(status, stdout, stderr, truncated)`, keeping at most
`limit` bytes of each stream, reading and dropping the rest so the command can finish, and saying
whether it dropped any. *Alternatives*: failing past the limit (the exit status is still wanted);
keeping the last bytes (the first usually say what went wrong first).

## Host keys: `Strict` by default, `AcceptNew`, `Pinned`; nothing accepts any key

`Strict` checks `~/.ssh/known_hosts` (or the file the options name) with `libssh2_knownhost_checkp`,
which matches `[host]:port` entries and hashed ones. `AcceptNew` appends the new host's line itself
(`[host]:port type base64`), adding a line end first where the file's last line has none, rather
than `libssh2_knownhost_writefile`, which would rewrite the whole file from what libssh2 parsed and
drop lines it does not understand. `Pinned(fingerprint)` compares the SHA-256 fingerprint as
`ssh-keygen -l` writes it and reads no file. A file that does not exist lists nothing. *Alternatives*:
an `AcceptAny` policy (left out: a runner that wants it can pin); failing on a missing file under
`Strict` (it is a host not listed, the same decision). **Review with the user**: no accept-any.

## The host key algorithms are asked for in OpenSSH's order, the listed types first

A server with several host keys presents the one of the first algorithm in the client's list it also
has, and libssh2's own list puts ECDSA before Ed25519; a host whose file line OpenSSH wrote for its
Ed25519 key would present ECDSA and be refused as unknown. Before the handshake a session sets
`libssh2_session_method_pref(LIBSSH2_METHOD_HOSTKEY)` as OpenSSH orders `HostKeyAlgorithms`: the
algorithms of the key types the known-hosts file holds for the host first, then the rest in
OpenSSH's default order (Ed25519, ECDSA P-256/384/521, `rsa-sha2-512`, `rsa-sha2-256`; no DSA and no
SHA-1 `ssh-rsa`, which OpenSSH no longer offers). The types listed are found with
`libssh2_knownhost_checkp` itself, checking a one-byte key of each type: a mismatch means the host has
a line of that type. So the host is matched exactly as the check after the handshake matches it —
`[host]:port` and the host alone, plain or hashed — and the two cannot disagree. `Pinned` reads no
file and asks in the default order. *Alternatives*: parsing the file in the package (a second
matcher, which hashed names and libssh2's port rules would have to copy); libssh2's own order (ECDSA
first, refusing the hosts OpenSSH recorded by their Ed25519 key).

## Logins: agent, key file, password; keyboard-interactive is not bound

`authMethods(user)` asks once per user (`libssh2_userauth_list`, which is itself a `none` login, so a
server that needs none logs in there). Every login first checks the method is offered and answers
`AuthFailed(method, offered)` otherwise. The agent tries each key it holds in turn; its keys are
handles kept by the agent that never leave the one call. A wrong passphrase or unreadable key file is
`KeyFile`. *Alternatives*: keyboard-interactive (a callback answering an array of prompts; OpenSSH
takes passwords through `password` too, so it adds little now).

## Errors: one `SshError`; `safeToRetry` only where nothing reached the server

`Connect`, `Handshake` and `ChannelRefused` came before any command or transfer reached the server,
so trying again cannot run anything twice; nothing else is marked safe. `SftpFailed` and `Local` are
not marked either, though an SFTP refusal usually changed nothing: whether a retry is sound depends on
what the program was transferring.

## A session closes its commands first; a command after its session closed answers `Closed`

`libssh2_session_free` frees every channel still open, so a channel used after its session was closed
would be used after it was freed. The session keeps every channel its commands opened until the
command closes it, closes them all (the protocol's close, at most `closeTimeout` each) before saying
goodbye, and every operation of a command checks its session first. A command's channel is kept by
its session until one of them is closed, not collected on its own while the session lives.
**Review with the user**: a program that drops commands without closing them holds their channels
until the session closes.

## SFTP transfers stream through `io.Reader` and `io.ByteWriter`, 64 KiB at a time

`upload(reader, remote, mode)` and `download(remote, writer)` move one piece of at most 64 KiB at a
time, so a transfer of any size holds one piece; `putFile` and `getFile` wrap them around local files.
An upload creates or empties the remote file (`CREAT | TRUNC`). Around them only what a runner needs:
`stat`, `mkdir`, `remove`, `removeDir`. The server's refusal is `SftpFailed(path, status, reason)`
with the SFTP status code; the local side's failure is `Local(IoError)`. *Alternatives*: a remote
`File` handle that is itself a `Reader`/`ByteWriter` (more surface, and every handle a program holds is
one more thing the session must close); SCP (the server here runs SFTP, and SCP gives no status).
**Review with the user**: whether a remote file handle, rename, symlinks and directory listing belong
in the package now or when the runner needs them.

## Remote files and SFTP subsystems are freed by the session, never by the collector

libssh2 frees an SFTP file handle only in `libssh2_sftp_close_handle`, which talks to the server, and
an SFTP subsystem's state goes with its channel when the session is freed. So neither handle's release
frees anything: every transfer closes its file the protocol's way (at most `closeTimeout`), and a file
whose close was cut off, by a timeout or a cancellation, stays on the session's list. The session's
`close` then shuts the socket down and moves the session to one that answers at once, so the call fails
and frees the file, and the subsystem after it (see "Closing never waits for a host that has gone"). A
session collected with a file open leaks that file's record, as before. *Alternatives*: closing the handle in
the release (a finalizer that waits on the server, or one that cannot finish non-blocking and leaks);
freeing nothing until the session is collected (a closed session would leak its interrupted files).

## Closing a running command sends it `TERM`, and nothing waits for the server's close

A closed channel stops only a command that writes (it meets a closed pipe); `sleep 30` would run on.
So closing a command whose output has not ended, by `Exec.close` or by the session's `close`, first
sends the `signal` request `TERM`, then the protocol's close, and frees the channel without waiting
for the server's own close, which comes only once the command has exited and which libssh2 drops for
a freed channel. `Exec.signal(name)` sends any signal. *Alternatives*: waiting for the server's
close (a command that ignores the channel kept `close` waiting its whole `closeTimeout`, and then
left the session interrupted); `KILL` (gives the command no chance to clean up). **Review with the
user**: `TERM` reaches the process the server started, the user's shell; a shell that does not hand
it on leaves its children running.

## A command or SFTP before logging in is `NotAuthenticated`, at once

OpenSSH answers a channel opened before a login with nothing at all, so the request waited out the
session's whole timeout. `exec`, `run` and `sftp` check `libssh2_userauth_authenticated` first.

## Every failure of the handshake is `Handshake`, safe to retry

A connection reset before the server's banner arrived (a listening queue overflowing drops
connections that way) failed as `Disconnected`, which is not safe to retry, though nothing but the
connection had reached the server. Every failure inside the handshake but a timeout is now
`Handshake(reason)`, the reason keeping libssh2's words.

## Connections to one server are bounded by the program, not by the package

(Settled on the user's delegation 2026-11-20, branch `many-flake`.) The kernel resets a connection
that finds the server's listening queue full, at `connect` or before the banner; `sshd` asks for a
queue of 128 and macOS caps every queue at `kern.ipc.somaxconn`, 128 by default. Two hundred
sessions connecting at once to an `sshd` on the same Mac met about 180 resets a run, and the
200-session test, which retried them five times with a short backoff, failed whenever one connection
was reset six times. The test now connects at most 64 at a time through a `Semaphore`, with no
retry, and still holds all 200 sessions open at once; the README shows the bound. *Alternatives*: a
limiter inside `Session.connect`, per host and port (every fan-out would be safe unasked, but the
right bound is the server's queue, which the client cannot see, and a process-wide limit would slow
programs whose servers take more); more retries with a longer backoff (passes more often, and still
depends on how fast `sshd` forks). **Review with the user**: whether `Options` should carry such a
limit.

## The session and its commands share a module-private `Link`

A class's private members are private to it, and a command needs the session's waits and state; the
two public classes share a private class holding them, so nothing of it is visible outside the
module.

## A terminal is an option of `exec`, and a shell is an `Exec`

(Proposed 2026-11-19, branch `pty-forward`.) `exec(command, stderr, pty)` and `shell(pty, stderr)`
both answer an `Exec`, read and written as any command is; `Pty(term, columns, rows, modes)` holds the
request, its modes as `(opcode, value)` pairs with the common opcodes named on `TerminalMode`, and
`resize` is a method of `Exec` that answers `Invalid` on a command without a terminal. Under a
terminal the server sends no standard error of its own, so the `Exec` reads standard output alone,
whatever `stderr` asked. `shell()` asks for an `xterm` of 80 by 24 unless told otherwise, as an
interactive shell is what one usually wants; `shell(pty = None)` is the non-interactive one. The
`shell` request is bound with a null message, since OpenSSH ends a session whose `shell` request
carries one. *Alternatives*: a separate `Terminal` class (a second reader of output to keep in step
with `Exec`); modes as a `data` of every RFC 4254 opcode (seventy names for a rarely used field).

## A tunnel is a byte stream; `relay` joins one to a local connection, on the session's thread

(Proposed 2026-11-19, branch `pty-forward`.) `Session.tunnel(host, port)` opens a `direct-tcpip`
channel and answers a `Tunnel`, an `io.Reader` and `io.ByteWriter` with `closeWrite` as its
half-close; a tunnel is closed without the `TERM` a command is sent. `Tunnel.relay(local)` copies both
ways between it and any `ByteStream` this thread owns, holding at most one piece in each direction
so a side that does not read holds the other back through the SSH window, and passing each end on as
a half-close. It waits on the session's socket and the local stream in one `select`. Because a
`select`'s arms are fixed when it is written, the wait is spelled out for each combination of the
three it may need (local readable, local writable, the session's socket readable or writable), which
is twelve small `select`s in `Socket.waitWith`.

**No `ssh -L` convenience that serves several local connections at once.** A session belongs to one
thread, so every tunnel's bytes are read and written there; serving N connections at once would
mean one thread waiting on N local streams and the session together, which a `select` with arms
fixed in the source cannot express, and handing the bytes to per-connection threads instead is ruled
out because `Array[byte]` is not `Sendable` (only the standard library may mark a class
`@trusted_sendable`), so each piece would be copied into a `Vector[byte]`. The README shows the
one-at-a-time loop. **Review with the user**: a `select` over a collection of streams, or a
sendable byte buffer, would let the package add it.

Listening on the server's side (`ssh -R`, `tcpip-forward`) is not bound: an accepted forward needs
the same multi-connection wait.

## `~/.ssh/config` is read by a pure parser, and `connect(alias)` logs in

(Proposed 2026-11-19, branch `pty-forward`.) `SshConfig` parses the file into lines (Includes expanded
when it is read, nested as blocks so a `Host` inside an included file ends at that file's end, as in
`ssh`), and `host(alias)` replays them for the alias. Choices:

- **Only the keywords the package uses are interpreted**; every other keyword is passed over without
  a check, since real files hold dozens the package has no use for. A used keyword with a value it
  cannot take (`Port abc`) is `Config(path, line, reason)`.
- **`Match` takes `host`, `user` and `all`; any other criterion is refused** when the file is read,
  naming the criterion and its line. `Match host` fits the `HostName` set so far, else the alias, as
  in `ssh`.
- **A relative `Include` is read from the directory of the file read first** (`~/.ssh` for the
  user's file, as `ssh` does); a path matching nothing is passed over; nesting stops at 16.
- **`StrictHostKeyChecking no` and `off` are taken as `accept-new`**: the package never accepts a
  changed key (see the host-key entry above), and `ask` is `yes`, there being no one to ask.
- **`IdentitiesOnly`** is read too, so a configuration can keep the agent out of a login.
- **`connect(alias)` logs in** with the agent (unless `IdentitiesOnly yes`), then each identity file
  that exists, else the default `~/.ssh/id_*` keys; a key under a passphrase is passed over. A
  caller wanting another order connects with `Session.connect(h.hostName, h.port, h.options())` and
  logs in itself.
- **`ProxyJump` is implemented** over `direct-tcpip`: libssh2 needs a socket for a session, so a
  thread of its own makes the jump host's session (resolved through the same configuration, its own
  `ProxyJump` followed, at most 8 deep), opens a tunnel to the target, and relays it to the first
  connection to a listener on a loopback port, which the target's session then connects to; its host
  key is checked under the target's own name and port. The thread ends when the target's session
  closes. **Review with the user**: another process of the machine could connect to that loopback
  port first, in the instant before the session does; it would gain nothing, since the target's key
  is checked, but the session would then fail to connect.

*Alternatives*: refusing `ProxyJump` (fettle's jump hosts need it); libssh2's send and receive
callbacks pointed at the jump channel (C callbacks into Avin code from inside libssh2, with no way to
park the thread).

## `wait` waits for the server's close before sending its own

(Settled on the user's delegation 2026-11-20, branch `exec-close`.) A command has ended when the
server closes its channel, which the server does after `exit-status` or `exit-signal` (RFC 4254
§6.10); the end of its output (`EOF`, §5.3) says only that no more output comes. On Linux a command
on a terminal that closes its own descriptors of it and goes on running (`sudo` under `use_pty`) ends
the output at once, and `wait` closed the channel then: OpenSSH took that close as the client hanging
up, closed the terminal, and the command died of `HUP`. `wait` now reads the output to its end, waits
for the server's close, and answers it with its own. The wait is bounded as every wait of the session
is: by its `timeout`, after which it is `TimedOut` and the session `Interrupted`, and by a deadline
of the caller's. With no `timeout` and no deadline, a server that never closes holds `wait` as it
would hold `next`, as OpenSSH's own client waits. *Alternatives*: closing once `exit-status` has
arrived plus a grace of `closeTimeout` (libssh2 answers `0` both for an exit status of `0` and for
none, so the arrival of a successful one cannot be seen); a fixed limit from the end of the output (it
would hang up exactly the long-running commands this fixes). A server that closes without saying how
the command ended reads as `Exited(0)`, which is what libssh2 answers; no OpenSSH server does that.
**Review with the user**: whether `wait` should take a limit of its own, apart from the session's
`timeout`.

## Writing to a channel reads what comes back, and keeps at most 16 MiB of it

(Proposed 2026-12-24, branch `exec-stdin`.) The server takes about two megabytes on a channel before the
command reads any, and holds the command back once two megabytes of its output are unread. A command
that prints more than that before it reads, given more than that to read, stopped both ends for ever;
and a command that had ended never made room at all. `Exec.stdin` and `Tunnel.send` now read while
they wait for room, keeping the pieces for `next`, `wait` and `receive`, and answer `CommandEnded` or
`TunnelEnded` once the server has closed the channel. They read only while there is no room, so a
program whose input always fitted sees no change.

- **What is kept is bounded, and past the bound the write waits as it did before.** With no bound, a
  command that prints for ever and never reads would fill memory, and the session's `timeout` would not
  stop it, since every wait is short. An error at the bound would break programs that are right: a command that
  prints in the background while it reads its input was always held back by its window, and still takes
  all of its input so. 16 MiB is what `run` keeps by default, eight windows.
- **`stdinReading(bytes, onOutput)` hands the output over** instead, for a command that prints more than
  the bound first, or is fed through a filter of any size.
- **Input the server had room for is `Ok` though the command has ended.** An error there would come or
  not by a race, to programs that send a line to a command that ignores it. So `CommandEnded` means that
  input was left unsent, never that all that was sent was read.
- **Nothing returns with a packet half sent.** libssh2 answers `EAGAIN` to every other call until the
  call that began the packet has finished it, so a write reads only between packets, a relay makes
  again the one call that is unfinished, and a keepalive is sent only while the socket takes bytes.
- **After `wait`, `closeStdin`, `signal` and `resize` send nothing and are `Ok`**, and `stdin` is
  `CommandEnded`: both ends have closed the channel, and OpenSSH's server drops the whole connection of a
  client that names a channel it has let go.
- **A relay whose host has closed returns `Ok`** once `local` sends more than there is room for, having
  passed on what the host sent: closing `local` then tells it what the host's own close would have.
- **An SFTP subsystem the server ended is `SftpFailed` with status 7**, connection lost, the code SFTP
  sets aside for the client to give. The file open in it stays with the session, freed as it closes.

A subsystem that ends before it has said its version (a server whose SFTP program is missing) cannot be
seen: libssh2 keeps the channel to itself until then. `Session.sftp` waits as long as the session's
`timeout` there. *Alternatives*: a second thread to read (a session belongs to one); an error with the
number of bytes sent, for the caller to read and go on (every caller would write the same loop).

## A host silent for `keepaliveMax` keepalive intervals is given up

**Proposed** (2026-12-24, branch `silent-host`). A host that loses its power or its network closes
nothing, and a wait for it never ended: keepalives went out, and nothing counted the answers. The time a
session waits is now cut into intervals of `keepalive`, each begun by a keepalive that asks for an
answer; an answer of failure, which OpenSSH gives, is one. After `keepaliveMax` intervals together, 3 by
default, in which not one byte came, the wait is `Disconnected`, the session is no longer open, and
closing it says nothing.

- **Intervals are counted, not time.** One counts only if the session was waiting as it ended. An
  interval noticed more than its own length late (a second, for a shorter one), or longer by the wall
  clock than by the monotonic one, was spent asleep or on something else, and the count begins again. So
  a laptop's lid closed for an hour ends nothing, and setting the clock does no more than begin the count
  again. The package keeps the schedule itself; libssh2's own is by the wall clock, in whole seconds.
- **With a packet half sent, no keepalive can go out**, and the interval counts unless the socket took
  bytes or more arrived. So a server that is stopped, its machine alive, is given up too.
- **In the handshake and a login no keepalive goes out**, since the protocol allows none before the login
  is accepted and some servers drop a client that sends one; the host owes an answer there anyway. A
  login that takes the server longer than all the intervals is given up.
- **In the handshake the error is `Handshake`**, as every other failure there is, safe to retry.
- **A relay whose local side does not read** leaves what arrives in the socket; more there is a sign of
  the host, and with 16 KiB there the host is not called silent, since it may have no room to answer in.
- **Whether anything came is asked of the system**, which counts the bytes a connection has brought
  (`TCP_CONNECTION_INFO` on macOS, `TCP_INFO` on Linux). libssh2 does not say that it read the answer to a
  keepalive, and any call may: a write reads what has arrived before it sends.
- **An interval under a tenth of a second is taken as that**, and none, or less, is `Invalid`: one
  shorter than the time to the host and back would end sessions with hosts that are well.
- **The answers stay in libssh2's queue**, one byte each, which nothing takes, and
  `libssh2_poll_channel_read` answers an error at the first of them. The package took that for output
  waiting to be read, so once a keepalive was answered, a wait for a command's output went round
  without waiting, at the cost of a processor, and sent no keepalive after. It asks
  `libssh2_channel_window_read_ex` now.
- **An answer does not lengthen `timeout`.** Each wait had its own, so with an interval under the timeout
  a wait that was answered never ran out. The waits that make one call again now share one, begun anew
  only where more came than an answer holds, or a packet half sent moved.
- **With `keepalive = None` nothing is counted.** `timeout`, a deadline, or the system giving up bytes it
  could not deliver, are then all that end a wait.

*Alternatives*: the system's own TCP keepalives (their number and pace are set differently on each
system, and they do not run while bytes wait to go out); a deadline since the last byte (a machine
asleep, or a program busy elsewhere, would look like a silent host). **Review with the user**: whether
`keepalive` should be on by default.

## Closing never waits for a host that has gone

**Proposed** (2026-12-24, branch `silent-host`). Closing used to make libssh2 blocking over a socket
already shut down, taking every call to fail at once there. One does not. libssh2 sends one packet at a
time, and while one is half sent it answers `EAGAIN` to a call that would send another without looking
at the socket. Freeing a channel sends its end and its close first; so with a write half sent it was
`EAGAIN` for ever, and a blocking session polls the socket, which is ready, being shut down, and calls
again. The session is therefore never blocking, and what libssh2 cannot free that way is freed by
moving the session to a socket of the package's own, one end of a pair whose other end has finished:

- libssh2 frees a channel without a word once it has read the end of its connection, and it reads for
  that, before any packet, in the handshake. The session's release begins a handshake again on that
  socket where the session was not freed at once.
- `close()` moves the session before that where SFTP is open, since libssh2 frees a remote file, and a
  subsystem's record, only as it closes them. The half-sent write is finished into the pair, and they
  close.

What can be left behind is an SFTP subsystem's record, 448 bytes, where the packet half sent was
something other than a write (a request, a window's opening), or any packet where the session was never
closed but collected; and, in a process that can open no more descriptors, the session itself. Neither
is used again. `leaks` finds nothing else after thirty sessions cut off in a write, an upload or a read.
A session whose connection was found lost closes at once too, saying nothing. *Alternatives*: leaving
the whole session behind (a program that keeps hundreds of connections for months meets many hosts that
vanish); freeing its memory through an allocator of the package's own (a good deal of C, and the
ciphers' memory is not the session's).

## `nextWithin` waits for output with a limit, and running out of it is no error

**Proposed** (2026-12-24, branch `next-within`). A program that shows a command's progress has to look up
between two pieces of output, and `withTimeout` around `next` cuts the wait off, which leaves the session
`Interrupted`. `Exec.nextWithin(limit)` answers a `Waited`: `Piece(chunk)`, `Ended`, or `NothingYet`,
after which everything can be used and nothing is lost: libssh2 keeps a packet read in part, and goes on
with it in the next call that reads.

- **`limit` takes the place of the session's `timeout`.** The caller has said how long to wait, and quiet
  is what it asked to be told of. A `timeout` shorter than the limit does not end the wait, and none is
  added up over the calls, so without `keepalive` a loop of `nextWithin` never notices a host that has gone.
- **Zero does not wait, and a negative limit is zero**: a limit worked out as what is left of some time
  may have just run out, and that is no mistake of the program's.
- **The keepalive intervals are the session's, not the call's.** Every call that finds nothing looks
  whether one has ended, a call of no time too.
- **An answer read by a call that did not wait for it counts**, since the system's own count of the bytes
  that arrived is looked at as each interval ends. Looking at the socket before each read was tried, and
  gave up a living host: an answer that came between the look and the read went unseen, over and over
  where input was sent between waits of no time.
- **A read may have begun a packet of its own**, telling the server it may send more, and the time may
  run out with that half sent, after which libssh2 sends nothing else. The session remembers the read,
  and whatever is called next makes it again first, keeping what it reads for its command.

*Alternatives*: `Ok(None)` for nothing yet (`next` says the end so); an error `NothingYet` (`?` would
return from the loop that is meant to go on); applying `timeout` over a row of calls (a command that is
quiet for long would be cut off, and `keepalive` tells a quiet command from a silent host).
