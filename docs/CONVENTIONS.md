# Conventions

Repo-specific conventions for medusa, DefensX's asynchronous event-notification library. Companion to `AGENTS.md` (architecture) — this file is the "how we write and ship code here" reference. When a convention here conflicts with a general best practice, this file wins for this repo.

## 1. One object type, four files, one pattern

Each subject type is laid out as `src/<type>.c` + public `src/<type>.h` + `src/<type>-struct.h` + `src/<type>-private.h`. Public API is `medusa_<type>_*`; the object embeds a `struct medusa_subject` and is created/destroyed with `medusa_<type>_create[_with_options]` / `medusa_<type>_destroy`. Follow the existing file quartet and naming when adding a type; don't collapse the struct/private split or expose internals through the public header. C only — the core has no C++.

## 2. The build only sees files listed in `src/Makefile`

Adding a `.c`/`.h` under `src/` does nothing until it's in `src/Makefile`. A new **public** header must also be added to the `install:` list in the root `Makefile` (it copies `dist/include/medusa/<name>.h`). Capabilities are build flags — `MEDUSA_POLL_*_ENABLE`, `MEDUSA_SIGNAL_*_ENABLE`, `MEDUSA_TIMER_*_ENABLE`, `MEDUSA_TCPSOCKET_OPENSSL_ENABLE`, `MEDUSA_EXEC_ENABLE` — and anything gated must compile **and** behave correctly under both states of its flag. The build framework is the shared `3rdparty/libmakefile` submodule; don't reach for autotools/CMake idioms.

## 3. The event loop is sacred — never block it

A `medusa_monitor` is a single event loop. Synchronous DNS, a blocking `read`/`write`, or any sleep on the loop thread stalls **every** subject that monitor is serving. New I/O goes through medusa's own async primitives (io/timer/tcpsocket/udpsocket + their callbacks). This is why the library vendors an async DNS resolver and a non-blocking TLS integration rather than calling the blocking equivalents.

## 4. Subject lifetime is the #1 hazard

Subjects are reference-tracked and the monitor defers create/modify/destroy to a single point in the loop via the `MEDUSA_SUBJECT_FLAG_MOD`/`FLAG_DEL` flags. `onevent` callbacks fire repeatedly and end with a `MEDUSA_*_EVENT_DESTROY`. The most likely memory bug here is a **use-after-free around teardown**: an object `destroy`'d inside its own callback, or freed in one callback and still referenced in another or still sitting in the monitor's `MOD`/`DEL` lists. Rules of thumb: destroy a subject only through its `medusa_<type>_destroy` path (never a raw `free` while it's monitored); be explicit about which callback owns a per-request/per-connection allocation; free where you allocated; null out pointers you hand off. Mismatched retain/flag handling corrupts the monitor's object trees for *every* subject, not just yours.

## 5. There IS a working test harness — add to it

`test/*-??.c` is auto-discovered (`$(wildcard *-??.c)`) and run by `make MEDUSA_BUILD_TEST=y && make tests`; Jenkins (`Jenkinsfile`) builds then tests on every change. So, unlike some repos in the org:

- A behavior change, parser fix, or bug fix **should** add or update a test following the `name-NN.c` convention. Each test links `../dist/lib/libmedusa.a` and `watchdog.c` (a timeout guard so a wedged test fails instead of hanging CI).
- Validate memory-safety fixes under AddressSanitizer / valgrind, not just by reading — the whole point of the harness is to exercise the callback lifecycle under a sanitizer.
- A reviewer asking "where's the test?" is actionable here; answer it with a `test/*-NN.c`, not a justification.

## 6. Input is hostile; parsing lives behind vendored code

Everything reachable from the HTTP (`httprequest.c`/`httpserver.c`, via `http-parser`), DNS (`dnsrequest.c`/`dnsresolver.c`, via `SPCDNS` `dns_decode` into fixed `bufresult[DNS_DECODEBUF_*]` buffers), and WebSocket (`websocketserver.c`/`websocketclient.c` framing) paths is attacker-controlled. Compute every length/offset defensively, check `SPCDNS` return/size codes before trusting a decoded reply, and treat WebSocket 64-bit payload lengths, masking, fragmentation, and control-frame sizes as overflow sites. `url.c`, `base64.c`, and the `buffer*`/`iovec` helpers are the low-level primitives these sit on — guard their length math too.

## 7. TLS must verify, cross-backend must stay consistent

TLS (`tcpsocket.c`, `MEDUSA_TCPSOCKET_OPENSSL_ENABLE`) must verify the certificate **and** the hostname, drive the handshake correctly on a non-blocking socket (`WANT_READ`/`WANT_WRITE` re-arm), and never silently downgrade to an unverified connection — a bypass here is an MITM across the whole stack. A change to the loop/subject machinery must hold across every poll backend (`epoll`/`kqueue`/`poll`/`select`/`wsapoll`/`iocp`) and timer/signal backend; mind `select`'s `FD_SETSIZE` ceiling and fd lifetime under `clodestroy`.

## 8. Commits, submodules, and CI

Keep submodule pointer bumps (`3rdparty/http-parser`, `3rdparty/SPCDNS`, `3rdparty/libmakefile`) in their own commits with a note on what changed upstream and why — `http-parser` and `SPCDNS` are the parsers, so a bump is a security-relevant change, not a chore. CI is **Jenkins** (`Jenkinsfile`): build with `MEDUSA_BUILD_TEST=n`, then test with `MEDUSA_BUILD_TEST=y`. PR review is handled by the Ferman workflow (`.github/workflows/ai-pr-review.yml`); comment `review` or `/review` on a PR to run it (it must be merged to `master` first, because `issue_comment` workflows run from the default branch).
