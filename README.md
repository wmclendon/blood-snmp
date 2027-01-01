# blood-snmp

Pure-Blood SNMP client library (`snmp`) and `bsnmpwalk`, a small walk/get CLI.

Repository: https://github.com/wmclendon/blood-snmp

The library has no C/FFI and no `net-snmp` dependency. It supports read-only SNMPv2c and SNMPv3 USM: `GET`, `GETNEXT`, `GETBULK`, `walk`, and table-aware multi-column walks.

Pinned toolchain: **Blood v0.0.30**. Blood is pre-alpha; APIs can change before 1.0.

**Crypto disclaimer:** Blood's `std.crypto` is early pre-alpha and unaudited. SNMPv3 authentication and privacy in this library are not for production security use until that changes. AES-128-CFB uses a pure-Blood AES-128 block encrypt because Blood 0.0.30 does not export a public raw AES block or CFB mode.

This is the `v0.1.0-alpha.13` release. The Git tag is `v0.1.0-alpha.13`. Blood's package manifest accepts the pre-release version, so `package.blood` uses `0.1.0-alpha.13`.

## Install Blood

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh
sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use Blood **v0.0.30**. Linux needs `lld` and Clang 16+ (18+ on arm64). macOS arm64 needs Apple Clang 17+ or upstream Clang 18+.

## Build, test, and install `bsnmpwalk`

```sh
blood check
blood lint
blood test
blood build bsnmpwalk.main -o ./bin/bsnmpwalk
install -m 755 ./bin/bsnmpwalk ~/.local/bin/bsnmpwalk
```

## Library quickstart

`Client` methods need the `snmp.transport.Transport` service. Live code uses `snmp.transport.Transport.Live()`. Tests can `provide { snmp.transport.Transport.Memory(agent) }` with an in-memory MIB.

### SNMPv2c

```blood
let target = snmp.udp.resolve("127.0.0.1", 161)?
let cfg = snmp.client.Config.v2c(target, "public")
provide { snmp.transport.Transport.Live() } {
    let c = snmp.client.Client.open(cfg)?
    let root = snmp.tables.parse_root(snmp.tables.SYSTEM)?
    let walked = snmp.client.walk(mut c, root)?
    for vb in walked.varbinds {
        let line = snmp.value.format_line(vb.oid, snmp.mock.clone_value(vb.value))
    }
}
```

### SNMPv3 `authPriv`

```blood
let target = snmp.udp.resolve("127.0.0.1", 161)?
let cfg = snmp.client.Config.v3(
    target,
    "v3authprivsha",
    .AuthPriv,
    .Sha1,
    "authpass1234",
    .Aes128,
    "privpass1234",
    "",
)
provide { snmp.transport.Transport.Live() } {
    let c = snmp.client.Client.open(cfg)?
    let oid = snmp.oid.parse("1.3.6.1.2.1.1.5.0")?
    let vb = snmp.client.get_one(mut c, oid)?
    let name = snmp.value.as_str(snmp.mock.clone_value(vb.value)) ?? ""
}
```

`Config` / `Client.open` cover both versions. `Client.new` and `Client.v3` remain available. `get`, `get_many`, `get_one`, `get_next`, `get_bulk`, and `walk` are the request primitives.

IPv4 and IPv6 targets are supported. `snmp.udp.resolve` accepts bare or bracketed IP literals (for example `::1`, `[::1]`, or `fe80::1%3`) and DNS host names; the live transport binds a UDP socket for the target address family.

OID helpers: `is_prefix_of`, `suffix`, `index_arcs`, `last_arc`, `append_arc`. Value accessors: `as_str`, `as_bytes`, `as_i64`, `as_u64`, `as_oid`, `as_ip`, `as_mac`, plus `format_ip` (IPv4 and IPv6) and `format_mac`. `as_ip` is IPv4 only; read an IPv6 address with `as_bytes`.

Well-known roots live in `snmp.tables`: `SYSTEM`, `IF_TABLE`, `IF_X_TABLE`, `IP_ADDR_TABLE`, `IP_NET_TO_MEDIA`, `DOT1D_TP_FDB`, `LLDP_REM_TABLE`, `CDP_CACHE_TABLE`.

See `examples/README.md` for the same snippets, including table-index extraction.

Walk policy:

- `snmp.oid.parse(".1")` and `bsnmpwalk host .1` walk the whole SNMP tree, matching `snmpwalk host .1`.
- Default walk uses `GETBULK` (`max_rep` 25).
- On `tooBig`, the walk halves its repetition count and keeps the smaller one.
- After a timeout, each `GETBULK` retry asks for half as much. Two such steps in a row keep the smaller size for the rest of the walk, so one lost packet does not.
- If the agent errors on `GETBULK`, that step uses `GETNEXT`. Two errors in a row keep the rest of the walk on `GETNEXT`.
- A walk with more than `max_results` values (10000) fails with `TooManyResults`. The limit guards the caller; it does not protect the device.
- The walk stops when an OID leaves the subtree, on `EndOfMibView`, or on an empty response.
- Every returned OID must be strictly greater than the previous one. A non-monotonic agent fails with `WalkLoop`.

Streaming:

- `walk`, `walk_table`, and `walk_columns` hold every result in memory and return nothing if the walk fails.
- `snmp.client.Walker` and `snmp.tables.TableWalker` return one small batch at a time and keep none of them, so memory stays flat for any table size. `TableWalker` returns complete rows in index order.
- Results already returned are yours even if the walk fails later. After a `Timeout`, calling `next` again resumes from the same place.

```blood
let w = snmp.client.Walker.new(c, root)
loop {
    let batch = snmp.client.Walker.next(mut w, mut c)?
    if batch is .None {
        break
    }
    for vb in batch.unwrap_or([]) {
        let line = snmp.value.format_line(vb.oid, snmp.mock.clone_value(vb.value))
    }
}
```

Polling many devices is the application's job: give each worker its own `Transport.Live()` and `Client`. See `skills/blood-snmp/SKILL.md` for an example.

Polling load:

- Each client sends one request at a time. Clients do not coordinate, so use one per device.
- `Options.delay_ms` (default 0) is the minimum quiet time before each request.
- After a timeout, the wait grows by `Options.backoff` (default 2) up to `Options.max_timeout_ms` (default 10000). With the defaults a request waits 2, 4, then 8 seconds, so an unreachable device takes 14 seconds to fail. `backoff: 1` keeps every wait at `timeout_ms`.

```blood
let cfg = snmp.client.Config.v2c(target, "public")
cfg.options = snmp.client.Options { max_results: 500000, delay_ms: 20 }
```

Table walking:

- `snmp.tables.walk_table(client, table_root, column_arcs)` walks columns under a standard SMI table entry (entry arc `1`), for example `IF_TABLE` columns `[2, 3, 8]`.
- `snmp.tables.walk_columns(client, column_oids)` takes full column OIDs and fetches multiple columns together with multi-column `GETBULK`. `Options.max_rep` is treated as the total per-request value budget and divided across active columns, keeping wide-table responses small.
- `snmp.tables.walk_table_all(client, table_root)` walks every column under a table root and groups instances into rows.
- Rows are grouped by instance index arcs (`Row.index`) and cells carry their full column OID (`Cell.column`); sparse rows keep only the cells that exist. If the agent rejects `GETBULK` or `tooBig` cannot be reduced, the walk continues with `GETNEXT` from where it was, asking for fewer columns at once if it must.

```blood
let table = snmp.tables.parse_root(snmp.tables.IF_TABLE)?
let walked = snmp.tables.walk_table(mut c, table, [2, 3, 8])?
for row in walked.rows {
    let index = snmp.oid.format(row.index, false)
    for cell in row.cells {
        let line = snmp.value.format_line(cell.column, snmp.mock.clone_value(cell.value))
    }
}
```

SNMPv3 USM:

- The first v3 request is an engine-discovery probe (`noAuthNoPriv`, empty engine ID).
- `usmStatsUnknownEngineIDs` Reports supply `engineID`, boots, and time.
- `usmStatsNotInTimeWindows` Reports resynchronize boots/time and retry.
- Security levels: `noAuthNoPriv`, `authNoPriv`, `authPriv`.
- Responses must meet the configured security level; lower-security messages are accepted only as Reports.
- Authentication: HMAC-MD5-96, HMAC-SHA-1-96, HMAC-SHA-256-192.
- Privacy: AES-128-CFB (RFC 3826).

## Depend on `snmp`

Add the library from Git tag `v0.1.0-alpha.13`. External Git packages get no capabilities by default, so grant `.Net` and `.Clock` for live UDP, DNS, poll timeouts, and the clock:

```blood
Package {
    name: "my-app"
    version: "0.1.0"
    deps: [
        Dep { name: "snmp", source: .Git { url: "https://github.com/wmclendon/blood-snmp.git", tag: "v0.1.0-alpha.13", path: "snmp" }, caps: [.Net, .Clock] }
    ]
}
```

Then import `snmp` and run a GET or walk:

```blood
let target = snmp.udp.resolve("127.0.0.1", 161)?
let cfg = snmp.client.Config.v2c(target, "public")
provide { snmp.transport.Transport.Live() } {
    let c = snmp.client.Client.open(cfg)?
    let oid = snmp.oid.parse("1.3.6.1.2.1.1.5.0")?
    let vb = snmp.client.get_one(mut c, oid)?
    let root = snmp.tables.parse_root(snmp.tables.SYSTEM)?
    let walked = snmp.client.walk(mut c, root)?
}
```

For a local checkout, Blood 0.0.30 path dependencies must be members of a workspace at their common ancestor:

```blood
Workspace { members: ["my-app", "blood-snmp/snmp"] }
```

```blood
Package {
    name: "my-app"
    version: "0.1.0"
    deps: [
        Dep { name: "snmp", source: .Path { path: "../blood-snmp/snmp" } }
    ]
}
```

## Agent skill

`skills/blood-snmp/SKILL.md` teaches coding agents to use this library. To use it in another repository, copy `skills/blood-snmp` to `.claude/skills/blood-snmp` there, from the same tag as the `snmp` dependency.

## `bsnmpwalk`

```sh
bsnmpwalk -c public 127.0.0.1
bsnmpwalk -c public -p 161 --no-bulk 127.0.0.1 1.3.6.1.2.1
bsnmpwalk -c public 127.0.0.1 .1
bsnmpwalk --get 127.0.0.1 1.3.6.1.2.1.1.5.0
bsnmpwalk --json 127.0.0.1
bsnmpwalk --max-results 500000 --delay-ms 20 127.0.0.1 1.3.6.1.2.1.17.4.3
bsnmpwalk -c public ::1
bsnmpwalk -c public '[fe80::1%3]'

# SNMPv3
bsnmpwalk -v 3 -u v3noauth -l noAuthNoPriv -p 1161 127.0.0.1
bsnmpwalk -v 3 -u v3authsha -l authNoPriv -a SHA -A authpass1234 -p 1161 127.0.0.1 --get 1.3.6.1.2.1.1.5.0
bsnmpwalk -v 3 -u v3authprivsha -l authPriv -a SHA -A authpass1234 -x AES -X privpass1234 -p 1161 127.0.0.1
bsnmpwalk -v 3 -u v3authpriv256 -l authPriv -a SHA-256 -A authpass1234 -x AES -X privpass1234 -p 1161 127.0.0.1
```

Passphrases can also come from `SNMP_AUTH_PASS` and `SNMP_PRIV_PASS` when `-A` / `-X` are omitted.

| Flag | Default | Meaning |
|---|---|---|
| `-c`, `--community` | `public` | SNMPv2c community |
| `-v`, `--snmp-version` | `2c` | SNMP version (`2c` or `3`) |
| `-p`, `--port` | `161` | UDP port |
| `-t`, `--timeout` | `2000` | Wait for the first reply, in milliseconds |
| `-r`, `--retries` | `2` | Retransmissions after a timeout |
| `--backoff` | `2` | Multiply the wait by this after each timeout (`1` keeps it fixed) |
| `--max-timeout` | `10000` | Longest wait backoff may reach, in milliseconds |
| `--delay-ms` | `0` | Pause between requests, in milliseconds |
| `--max-rep` | `25` | `GETBULK` max-repetitions |
| `--max-results` | `10000` | Fail a walk that has more objects than this |
| `--bulk` | on | Use `GETBULK` walking |
| `--no-bulk` | off | Force `GETNEXT` walking |
| `--get` | off | Single `GET` of the given OID |
| `--json` | off | JSON output |
| `-u`, `--user` | | SNMPv3 USM user name |
| `-l`, `--level` | `noAuthNoPriv` | `noAuthNoPriv`, `authNoPriv`, or `authPriv` |
| `-a`, `--auth-proto` | `SHA` | `SHA`, `SHA-256`, or `MD5` |
| `-A`, `--auth-pass` | | SNMPv3 auth passphrase |
| `-x`, `--priv-proto` | `AES` | SNMPv3 privacy protocol (`AES`) |
| `-X`, `--priv-pass` | | SNMPv3 privacy passphrase |
| `--context` | empty | SNMPv3 context name |
| `-h`, `--help` / `--version` | | Help and program version |
| `<host> [root-oid]` | root `1.3.6.1.2.1.1` | Target and optional root OID. `.1` walks the whole SNMP tree |

Text output is `net-snmp`-familiar:

```text
.1.3.6.1.2.1.1.1.0 = STRING: "MockOS 1.0"
.1.3.6.1.2.1.1.3.0 = Timeticks: (123456) 0:20:34.56
```

Walks print as replies arrive, so a walk that fails has already printed the objects before the failure. Check the exit status: `0` on success and `1` on failure. With `--json`, a failed walk leaves the array unclosed so it does not parse as complete. A summary line goes to stderr on success. `-h` exits `0`.

`--version` prints the program version. SNMP version is `-v` / `--snmp-version`, because Blood's CLI derive reserves `--version`.

## Layout

```text
workspace.blood
snmp/          reusable library
bsnmpwalk/     demo CLI
examples/      library snippets
skills/        agent skill for using the library
```

Blood packages keep sources at the package root (`blood new --lib`), not under `src/`.

## Limitations

- Read-only: no `SET`, traps, or informs.
- SNMPv3 privacy is AES-128 only. DES is not implemented.
- Community strings and `noAuthNoPriv` payloads travel without encryption. Do not log secrets.
- One request at a time per client. `walk_table_all` cannot stream.
- Receive timeouts use a non-blocking socket plus `std.sys.Poll`; Blood 0.0.30 has no public `SO_RCVTIMEO` setter.
- Blood 0.0.30 `std.crypto` publishes HMAC-SHA1/SHA-256 and MD5, but not HMAC-MD5 or raw AES. This library builds HMAC-MD5 from MD5 and implements AES-128-CFB in pure Blood.

## License

MIT. See `LICENSE`.
