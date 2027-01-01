# Changelog

## [0.1.0-alpha.14] - 2027-01-01

- Upgrade the workspace toolchain from Blood `0.0.28` to `0.0.30` and pin it in `workspace.blood`. On macOS arm64, Blood `0.0.30` needs Apple Clang 17+ or upstream Clang 18+. On Linux arm64 it needs Clang 18+.
- **Breaking:** `snmp.udp.bind_loopback` and `bind_loopback_v6` return an owned `std.os.Fd` instead of a raw `i32`. `snmp.mock.serve_udp` and `serve_udp_delayed` borrow that `Fd` and no longer close it, so the caller does. Since Blood `0.0.29`, turning a raw descriptor back into an `Fd` needs `std.os.Libc`, which would have forced an FFI grant on every package that depends on `snmp`.
- The live UDP transport holds its sockets as owned `Fd`s for the same reason. Its behavior and required capabilities are unchanged.
- Refresh the vendored upstream Blood agent skill (tag `v0.0.30`) in `.claude/skills/blood/`.
- Update CI to the `v0.0.30` setup-blood action.

## [0.1.0-alpha.13] - 2026-12-30

- Upgrade the workspace toolchain to Blood `0.0.28` and pin it in `workspace.blood`. The library and `bsnmpwalk` needed no code changes.
- Refresh the vendored upstream Blood agent skill (tag `v0.0.28`) in `.claude/skills/blood/`.
- Update CI to the `v0.0.28` setup-blood action.

## [0.1.0-alpha.12] - 2026-12-30

- Upgrade the workspace toolchain to Blood `0.0.27` and pin it in `workspace.blood`. The library and `bsnmpwalk` needed no code changes.
- Refresh the vendored upstream Blood agent skill (tag `v0.0.27`) in `.claude/skills/blood/`.
- Update CI to the `v0.0.27` setup-blood action.

## [0.1.0-alpha.11] - 2026-12-29

- Upgrade the workspace toolchain to Blood `0.0.26` and pin it in `workspace.blood`. The library and `bsnmpwalk` needed no code changes.
- Refresh the vendored upstream Blood agent skill (tag `v0.0.26`) in `.claude/skills/blood/`.
- Update CI to the `v0.0.26` setup-blood action.

## [0.1.0-alpha.10] - 2026-12-28

- A request that runs out of attempts now always fails with `Error.Timeout`. Before, a late reply on the way turned it into `Error.RequestId` with a made-up `got`, so a walk that could be resumed looked like it had failed for good. The client no longer returns `Error.RequestId` (#17).
- An SNMPv3 client keeps its keys when it resynchronizes with the device's clock, instead of deriving them again. This happened on every poll when a client was reused at intervals over 150 seconds (#18).

## [0.1.0-alpha.9] - 2026-12-28

- Fix a late reply to one client breaking the next client on the same `Transport.Live()`. It could fail that client with `Error.Community` or, on SNMPv3, `Error.Auth`, or be returned as the answer to another request. Each client now starts at a random request-id and msgID, and replies with another id are ignored before their community or authentication is checked (#14).
- An SNMPv2c client now ignores late SNMPv3 replies on a shared transport instead of failing with `Error.UnsupportedVersion`.
- Keep request-ids and msgIDs within 31 bits.
- Start each SNMPv3 client's privacy salt at a random value instead of 1. Before, two `authPriv` clients with the same credentials could reuse an AES key and IV (#16).

## [0.1.0-alpha.8] - 2026-12-27

- `snmp.value.format_ip` now formats 16-byte addresses as IPv6 text, such as `2001:db8::2`, instead of hex bytes (#12).

## [0.1.0-alpha.7] - 2026-12-27

- Add streaming walks: `snmp.client.Walker` returns varbinds and `snmp.tables.TableWalker` returns complete rows, one small batch at a time, without holding the whole result in memory. `walk`, `walk_table`, and `walk_columns` now run on them.
- `bsnmpwalk` prints a walk as replies arrive. A failed walk keeps the output so far and exits `1`; with `--json`, the array is left unclosed.
- When an agent rejects `GETBULK` partway through `walk_columns`, continue from the same place instead of starting over, and use multi-column `GETNEXT`.
- A `walk` of exactly `max_results` objects now succeeds, as table walks already did.
- `walk` now remembers what the agent accepts: the smaller size after `tooBig`, and `GETNEXT` after two `GETBULK` errors in a row. Before, it relearned both at every step, sending up to four times the requests.
- Walks and `walk_columns` halve `GETBULK` on each retry after a timeout, and keep the smaller size after two such steps in a row.
- Retry waits now grow after each timeout. Configure them with `Options.backoff` (default `2`; `1` restores fixed waits) and `Options.max_timeout_ms` (default `10000`). With the defaults, an unreachable device takes 14 seconds to fail instead of 6.
- Add `Options.delay_ms` to pause between requests. Custom `Transport` layers must implement the new `pause` operation.
- Add `bsnmpwalk --backoff`, `--max-timeout`, and `--delay-ms`.
- Add an agent skill for using the library in `skills/blood-snmp/`.
- Add `bsnmpwalk --max-results` (default `10000`) to raise or lower the walk object limit per run, and name the flag in the error shown when a walk passes it.
- Upgrade the workspace toolchain to Blood `0.0.25` and pin it in `workspace.blood`. The library and `bsnmpwalk` needed no code changes.
- Vendor the upstream Blood agent skill (tag `v0.0.25`) in `.claude/skills/blood/`.
- Add GitHub Actions CI: `blood check`, `blood lint`, `blood test`, and a `bsnmpwalk` build on Linux x86-64 and macOS arm64.

## [0.1.0-alpha.6] - 2026-12-26

- Treat `Options.max_rep` as the total per-request value budget in multi-column table walks, dividing it across active columns so wide tables keep responses under UDP fragmentation limits.

## [0.1.0-alpha.5] - 2026-12-26

- Add table-aware walking in `snmp.tables`: `walk_table`, `walk_columns`, `walk_table_all`, and `columns_from_table` group multi-column results into rows by instance index, use multi-column `GETBULK`, and fall back to per-column `GETNEXT`.

## [0.1.0-alpha.4] - 2026-12-26

- Fix `Transport.Live` to reuse one UDP socket per address family for the life of the layer, so delayed answers can arrive on retries without opening a new source port per attempt.
- Ignore malformed and late responses with another request/message ID by continuing to wait until the attempt deadline instead of consuming a retry; apply the same receive loop to SNMPv3 discovery and requests.
- Report the underlying I/O failure reason in `Error.Network { detail }` instead of an empty path when socket operations fail.
- Reject unauthenticated or lower-security SNMPv3 Response PDUs for `authNoPriv`/`authPriv` clients; lower-security Reports remain accepted for discovery and time sync. Extend the mock agent with auth/priv support.

## [0.1.0-alpha.3] - 2026-12-26

- Upgrade the workspace toolchain to Blood `0.0.23`.
- Pin Blood `0.0.23` in `workspace.blood`.
- Refresh README, CONTRIBUTING, AGENTS.md, and HMAC-MD5 notes for the Blood `0.0.23` toolchain.
- The library and `bsnmpwalk` compiled, tested, and built on `0.0.23` without source changes.
- Accept one-arc OID roots such as `.1` and walk the whole SNMP tree, matching `snmpwalk host .1`.
- Add IPv6 target support: `snmp.udp.resolve` accepts IPv6 literals (bare, bracketed, and numeric `%scope_id`), the live UDP transport binds the target's address family, and `bind_loopback_v6` helps test IPv6 loopback.

## [0.1.0-alpha.2] - 2026-12-24

- Upgrade the workspace toolchain to Blood `0.0.22`.
- Pin Blood `0.0.22` in `workspace.blood`.
- Drop a needless `engine_id` clone in SNMPv3 report handling so `blood lint` reports 0 findings.
- Refresh README, CONTRIBUTING, and installer URLs for the Blood `0.0.22` toolchain.

## v0.1.0-alpha.1 — 2026-12-23

Initial alpha of the SNMPv2c and SNMPv3 USM client library and `bsnmpwalk` CLI.

- SNMPv2c client: GET, GETNEXT, GETBULK, walk, live UDP, and `bsnmpwalk`.
- SNMPv3 USM: discovery, time sync, `noAuthNoPriv` / `authNoPriv` / `authPriv`, HMAC-MD5-96, HMAC-SHA-1-96, HMAC-SHA-256-192, AES-128-CFB.
- Unified `Config` / `Client.open` across v2c and v3.
- OID prefix, suffix, and table-index helpers; typed `Value` accessors for string, bytes, int, u64, OID, IP, and MAC.
- Well-known table roots in `snmp.tables` (`system`, `ifTable`, `ifXTable`, `ipAddrTable`, ARP, FDB, LLDP, CDP).
- Hardening tests for malformed BER/SNMPv3 packets, bad auth digests, salt length, `notInTimeWindow` resync, and walk loops.

Blood `std.crypto` is pre-alpha and unaudited. SNMPv3 in this release is not for production security use.
