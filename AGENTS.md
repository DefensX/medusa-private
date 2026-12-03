# AGENTS.md

Instructions for AI coding agents working in this repository. Written for agents, not as onboarding material. Human setup lives in `README.md`.

medusa is DefensX's **asynchronous event-notification library**: it runs registered callbacks when events occur on file descriptors, after timeouts, or in response to signals, and layers a full async networking stack on top (TCP/UDP sockets, TLS, HTTP client/server, WebSocket client/server, DNS). It is the event loop the rest of the stack (rogue, quicksilver, embedded agents/services) links against — so a memory-safety bug or a parser overflow in medusa is a crash or corruption primitive in every consumer, reachable from attacker-controlled network bytes.

## Stack

- **C**, built as `libmedusa` (`.a`, `.o`, and `.so` targets; see `MEDUSA_LIBMEDUSA_TARGET_*`). No C++ in the core.
- **Event loop:** `struct medusa_monitor` is the loop. Multiple **poll backends** selected at build/runtime — `epoll`, `kqueue`, `poll`, `select`, `wsapoll`, `iocp` (`src/poll-*.c`). **Timer backends:** `timerfd`, `monotonic`. **Signal backends:** `sigaction`, `signalfd`, `null`.
- **TLS:** OpenSSL, integrated in `tcpsocket.c`, gated by `MEDUSA_TCPSOCKET_OPENSSL_ENABLE`.
- **Vendored parsers (submodules under `3rdparty/`):** `http-parser` (HTTP, used by `httprequest.c`/`httpserver.c`), `SPCDNS` (DNS wire decode, used by `dnsrequest.c`/`dnsresolver.c`). Build framework is `libmakefile` (the `3rdparty/libmakefile` submodule, Kbuild-style, shared with rogue/quicksilver).

## Commands

```bash
git submodule update --init --recursive        # first checkout (libmakefile, http-parser, SPCDNS)
MEDUSA_BUILD_EXAMPLES=y MEDUSA_BUILD_TEST=y make -j8   # build library (+ examples + tests)
make -j8 tests                                  # run the test suite (needs MEDUSA_BUILD_TEST=y build)
```

On darwin/mingw, TLS needs a locally built OpenSSL and extra `CFLAGS`/`LDFLAGS` — see `README.md` §3.2/§3.3. Build system is **Kbuild-style, not autotools/CMake**: the root `Makefile` sets `subdir-y = src` (plus `test`/`examples` when their flags are `y`) and includes `3rdparty/libmakefile/Makefile.lib`. Nearly every capability is a build flag (`MEDUSA_POLL_*_ENABLE`, `MEDUSA_SIGNAL_*_ENABLE`, `MEDUSA_TIMER_*_ENABLE`, `MEDUSA_TCPSOCKET_OPENSSL_ENABLE`, `MEDUSA_EXEC_ENABLE`) — **feature-gated code must compile and behave under both states of its flag.**

## Architecture

### Everything is a `medusa_subject` on a monitor

Each object type — `io`, `timer`, `signal`, `condition`, `tcpsocket`, `udpsocket`, `exec`, `httprequest`, `httpserver` (+ `httpserver_client`), `dnsrequest`, `dnsresolver` (+ lookup), `websocketclient`, `websocketserver` (+ `websocketserver_client`) — embeds a `struct medusa_subject` (`src/subject-struct.h`) and is owned by exactly one `struct medusa_monitor`. Each `src/<type>.c` has a public `<type>.h`, a `<type>-struct.h`, and usually a `<type>-private.h`.

- **Lifecycle:** `medusa_<type>_create[_with_options](...)` → ... → `medusa_<type>_destroy(...)`. Objects are reference-tracked; the monitor processes create/modify/destroy at a **single point** in the loop via the subject `MEDUSA_SUBJECT_FLAG_MOD` / `FLAG_DEL` flags and object trees/priority queues (`pqueue.c`) — state changes are deferred, not immediate.
- **Callbacks:** `onevent(subject, unsigned int events, void *context, void *param)`. Event masks are per type (e.g. `MEDUSA_IO_EVENT_IN/OUT/ERR/HUP/...`), and a final `MEDUSA_*_EVENT_DESTROY` is delivered when the object tears down. Callbacks fire **repeatedly** over a connection's lifetime — the per-request/per-connection object freed in one callback but touched in another is the most likely memory bug in this codebase.

### Networking stack

`tcpsocket.c` (optionally TLS) is the base for the HTTP and WebSocket servers/clients. `httpserver.c`/`httprequest.c` drive the vendored `http-parser`; `websocketserver.c`/`websocketclient.c` implement framing (mask, 64-bit length, fragmentation, control frames) on top of a socket; `dnsresolver.c`/`dnsrequest.c` send queries and decode replies with `SPCDNS` into fixed decode buffers. All of these parse **attacker-reachable** bytes.

### Threading

A monitor defaults to `MEDUSA_MONITOR_FLAG_THREAD_SAFE` (internal lock + a wakeup mechanism — pipe/backend, `MEDUSA_MONITOR_WAKEUP_*`), so another thread can signal the loop through the documented wakeup path. Individual subjects are **not** free-threaded: don't manipulate a subject or the monitor's internal lists directly from another thread, and don't assume the lock is present when the thread-safe flag may be cleared.

## Rules

- **Never block the event loop.** Synchronous DNS, blocking `read`/`write`, or sleeps on the loop thread stall every subject on that monitor. Use medusa's own async primitives (io/timer/tcpsocket + callbacks).
- **Respect subject lifetime.** Don't free a subject that still has an event in flight or is still queued in the monitor's `MOD`/`DEL` lists; be explicit about which callback owns a per-request allocation; null out pointers you hand off. Destroying a subject inside its own callback must go through the normal `destroy` path, not a raw `free`.
- **Register new sources in `src/Makefile`** (and add a new public header to the root `Makefile` `install:` list). Keep submodule pointer bumps (`http-parser`, `SPCDNS`, `libmakefile`) in their own, justified commits — the first two are the parsers, so a bump is security-relevant.
- **Honor the build flags.** Code gated by a `MEDUSA_*_ENABLE` flag must compile under both `=y` and `=n`; cross-backend changes must hold for every poll/timer/signal backend.
- **There IS a test suite — use it.** `test/*-??.c` is auto-discovered and run by `make tests` (and by Jenkins). A parser, lifecycle, or behavior change should add or update a test following the `name-NN.c` convention (each links `libmedusa.a` + `watchdog.c`). Validate memory-safety fixes under ASan/valgrind. See `docs/CONVENTIONS.md`.
- **Never hand-edit vendored submodule trees** (`3rdparty/*`). Fix upstream or wrap, then bump the pointer.
