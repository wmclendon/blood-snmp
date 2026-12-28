---
name: blood-snmp
description: Poll SNMP devices from Blood code with the `snmp` package (blood-snmp). Use when a task reads interfaces, MAC, ARP, LLDP/CDP, or other SNMP data in a `.blood` project, adds or configures the `snmp` dependency, tunes polling load on routers and switches, or tests code that uses `snmp.client` or `snmp.tables`.
---

# blood-snmp

Read-only SNMPv2c and SNMPv3 client in pure Blood: GET, GETNEXT, GETBULK, subtree walks, and table walks grouped into rows, all at once or streamed. There is no SET, trap, or inform support.

This covers using the library. For Blood itself, use the `blood` skill or `blood guide`. For exact signatures, run `blood map --sig 'snmp.client.*'` (also `snmp.tables.*`, `snmp.oid.*`, `snmp.value.*`).

## Add the dependency

```blood
Dep { name: "snmp", source: .Git { url: "https://github.com/wmclendon/blood-snmp.git", tag: "TAG", path: "snmp" }, caps: [.Net, .Clock] }
```

Use the newest release tag, then run `blood pkg lock`. `.Net` and `.Clock` are the only capabilities it needs. `Walker`, `TableWalker`, `backoff`, `max_timeout_ms`, and `delay_ms` need `v0.1.0-alpha.7` or later.

## Example

```blood
namespace app

pub fn main() -> u8 needs { std.sys.Host } {
    try {
        poll("192.0.2.1")?
        0
    } catch {
        err => {
            std.sys.Stdio.eprintln("poll failed: $err")
            1
        },
    }
}

fn poll(host: str) needs { std.sys.Host } fails { snmp.errors.Error } {
    let cfg = snmp.client.Config.v2c(snmp.udp.resolve(host, 161)?, "public")
    cfg.options = snmp.client.Options { max_results: 500000, delay_ms: 20 }
    provide { snmp.transport.Transport.Live() } {
        let c = snmp.client.Client.open(cfg)?
        for name in if_names(mut c)? {
            std.sys.Stdio.eprintln(name)
        }
    }
}

/// `ifIndex name` for every interface.
pub fn if_names(mut c: snmp.client.Client) -> Vec<str> needs { snmp.transport.Transport } fails { snmp.errors.Error } {
    let table = snmp.tables.parse_root(snmp.tables.IF_X_TABLE)?
    let walked = snmp.tables.walk_table(mut c, table, [1])?  // ifName
    let out: Vec<str> = []
    for row in walked.rows {
        for cell in row.cells {
            let index = snmp.oid.format(row.index, false)
            let name = snmp.value.as_str(snmp.mock.clone_value(cell.value)) ?? "?"
            out.push("$index $name")
        }
    }
    out
}
```

Write device logic like `if_names`: take `mut c: snmp.client.Client`, need only `snmp.transport.Transport`, and leave `provide` to the caller. The same function then runs against a device or a fake.

For SNMPv3, build the config with `Config.v3(target, user, level, auth_proto, auth_pass, priv_proto, priv_pass, context)`:

- `level`: `.NoAuthNoPriv`, `.AuthNoPriv`, `.AuthPriv`
- `auth_proto`: `.None`, `.Md5`, `.Sha1`, `.Sha256`
- `priv_proto`: `.None`, `.Aes128`

## Choose a call

| Need | Call |
|---|---|
| Known instances, such as `sysName.0` | `snmp.client.get_one`, or `get_many` for several in one request |
| Some columns of a table | `snmp.tables.walk_table(mut c, table, [column arcs])` |
| Columns from different tables with the same index | `snmp.tables.walk_columns(mut c, column_oids)` |
| A whole table | `snmp.tables.walk_table_all(mut c, table)` |
| A whole subtree, as a flat list | `snmp.client.walk(mut c, root)` |
| Large tables, or many devices at once | `snmp.tables.TableWalker` or `snmp.client.Walker` (see Stream results) |

Prefer `walk_table` with only the columns you use. It is the biggest saving for both sides.

`walk_table` takes the table OID (`ifTable`), not the entry OID (`ifEntry`), and adds the entry arc `1` itself. Table roots in `snmp.tables`: `SYSTEM`, `IF_TABLE`, `IF_X_TABLE`, `IP_ADDR_TABLE`, `IP_NET_TO_MEDIA` (ARP), `DOT1D_TP_FDB` (MACs), `LLDP_REM_TABLE`, `CDP_CACHE_TABLE`.

## Stream results

The `walk*` functions hold every result in memory. A walker returns one small batch at a time and keeps none of them, so memory stays flat for any table size. Use one for MAC, ARP, and route tables, and whenever many devices are polled at once.

```blood
/// Stores each MAC row as it arrives and returns how many there were.
pub fn store_macs(mut c: snmp.client.Client) -> u64 needs { snmp.transport.Transport } fails { snmp.errors.Error } {
    let table = snmp.tables.parse_root(snmp.tables.DOT1D_TP_FDB)?
    let w = snmp.tables.TableWalker.new(c, snmp.tables.columns_from_table(table, [2, 3]))?  // port, status
    let n: u64 = 0
    loop {
        let batch = snmp.tables.TableWalker.next(mut w, mut c)?
        if batch is .None {
            break
        }
        for row in batch.unwrap_or([]) {
            // `save` is your own code. Polling waits until it returns.
            save(row)
            n += 1
        }
    }
    n
}
```

- `TableWalker` returns complete rows in index order. It needs the columns named; `walk_table_all` cannot stream.
- `snmp.client.Walker.new(c, root)` and `Walker.next(mut w, mut c)` do the same for a flat subtree.
- A walk can fail after you have stored some rows. Write them under a poll ID and treat them as current only after `.None`. Otherwise a timeout looks like deleted MACs.
- After `.Timeout`, calling `next` again resumes from the same place. Other failures are final for that walker.
- Stop early by not calling `next` again. There is nothing to close.
- `max_results` still applies, as a guard against runaway walks. Raise it, or set `std.u64.MAX` for no limit.

## Poll many devices

The library polls one device per `Client`, one request at a time. Scheduling, worker counts, per-device intervals, and backing off from dead devices belong to the application. Give each concurrent worker its own `Transport.Live()` and `Client`:

```blood
/// Polls every host, at most 32 at a time.
pub fn poll_all(hosts: Vec<str>) needs { std.tasks.Tasks, std.sys.Net, std.sys.Dns, std.sys.Poll, std.sys.Clock, std.sys.Stdio } {
    std.tasks.for_n_unordered(hosts.len(), 32) { i =>
        try {
            let _ = poll_macs(hosts[i])?
        } catch {
            err => std.sys.Stdio.eprintln("${hosts[i]}: $err"),
        }
    }
}

fn poll_macs(host: str) -> u64 needs { std.sys.Net, std.sys.Dns, std.sys.Poll, std.sys.Clock } fails { snmp.errors.Error } {
    let cfg = snmp.client.Config.v2c(snmp.udp.resolve(host, 161)?, "public")
    cfg.options = snmp.client.Options { max_results: 500000, delay_ms: 20 }
    provide { snmp.transport.Transport.Live() } {
        let c = snmp.client.Client.open(cfg)?
        store_macs(mut c)?
    }
}
```

- Put `provide` in a function the worker calls, as in `poll_macs`. The compiler refuses it directly inside a parallel closure, and refuses to share one `Transport` between tasks.
- `main` provides `std.tasks.PoolTasks`. A worker blocks a thread while it waits for replies.
- `for_n_unordered` runs at most 64 at once, whatever limit you pass. Separate `fork`s go higher (100 is tested).
- Handle errors inside the worker, so one dead device doesn't stop the rest.
- Never poll one device from two workers. Pacing is per `Client`.
- Clients for one device, such as one per community, can take turns on one `Transport.Live()`. In `v0.1.0-alpha.8` and earlier, give each its own, or a late reply to one can break the next.

## Read results

- `Row.index` holds the instance arcs, and `Cell.column` the full column OID. Rows can be sparse, so match cells by column, not by position.
- Decode index arcs with `row.index.arcs`. For ARP they are ifIndex and then four IPv4 octets; for `DOT1D_TP_FDB`, six MAC octets.
- Accessors return `Option`: `as_str`, `as_bytes`, `as_i64`, `as_u64`, `as_oid`, `as_ip`, `as_mac`. `as_str` is `.None` for bytes that are not UTF-8.
- `format_ip` takes 4 bytes (IPv4) or 16 (IPv6, `v0.1.0-alpha.8` or later); other lengths come back as hex. `as_ip` is IPv4 only, so read an IPv6 address with `as_bytes`.
- Copy a value out of a varbind or cell with `snmp.mock.clone_value(v)`.
- A GET of a missing object succeeds with `.NoSuchObject` or `.NoSuchInstance`. Check with `snmp.value.is_exception`.

## Options

Set the fields you need in `Options { .. }`; the rest keep these defaults.

| Field | Default | Meaning |
|---|---|---|
| `timeout_ms` | 2000 | Wait for the first reply |
| `retries` | 2 | Retransmissions after a timeout |
| `backoff` | 2 | Multiplies the wait after each timeout. `1` keeps it fixed |
| `max_timeout_ms` | 10000 | Longest wait `backoff` may reach |
| `delay_ms` | 0 | Quiet time before each request |
| `use_bulk` | true | GETBULK. `false` forces GETNEXT |
| `max_rep` | 25 | Values per GETBULK, shared across the columns of a table walk |
| `max_results` | 10000 | A walk fails with `TooManyResults` past this many values |

An unreachable device takes 2 + 4 + 8 = 14 seconds to fail with the defaults. For reachability sweeps, use `retries: 0` or `backoff: 1`.

## Large or busy devices

- **Raise `max_results`.** It counts values, not rows: 5,000 MACs with 3 columns are 15,000. It protects this process, not the device. A `walk*` call that passes it returns nothing, so set it well above what you expect.
- **Set `delay_ms`** (10 to 50 is a reasonable start) to limit device CPU.
- **Reuse the client** for every walk of a device. SNMPv3 discovery and key derivation then happen once.
- **For slow agents,** raise `timeout_ms` and lower `max_rep`.
- **Do not add your own retry or resize loop.** Walks already ask for less after `tooBig` and repeated timeouts, and use GETNEXT when GETBULK is rejected.
- Poll MAC, ARP, and route tables less often than interface counters, and avoid walking `.1` on production devices.

## Errors

Everything fails with `snmp.errors.Error`. Variants worth handling:

- `.Timeout`: unreachable, filtered, or, on v2c, usually a wrong community. Agents don't answer those.
- `.TooManyResults`: raise `max_results`.
- `.Auth`, `.Priv`: wrong SNMPv3 credentials or level. Do not retry.
- `.WalkLoop`: the agent returned OIDs out of order. Do not retry.
- `.Snmp`: the agent's own error-status.

## Test without a device

`Transport.Memory` answers from a list of varbinds and never sleeps:

```blood
namespace app

test "if_names lists interfaces" {
    let mib: Vec<snmp.pdu.Varbind> = []
    mib.push(snmp.pdu.Varbind { oid: snmp.oid.parse("1.3.6.1.2.1.31.1.1.1.1.7")?, value: .OctetString(std.bytes.of_str("xe-0/0/1")) })
    let agent = Shared.new_mutex(snmp.transport.Agent.from_mib(move mib))
    let got = try {
        provide { snmp.transport.Transport.Memory(agent.share()) } {
            let c = snmp.client.Client.open(snmp.client.Config.v2c(std.sys.SocketAddr.localhost(161), "public"))?
            if_names(mut c)?
        }
    }
    Shared.release_mutex(move agent)
    let names = got?
    assert names.len() == 1
    assert names[0] == "7 xe-0/0/1"
}
```

Keep the MIB in OID order, or call `snmp.transport.sort_mib(mut mib)`. Release the agent before `got?`, so a failure doesn't leak it. To simulate faults, set fields on the `Agent` first: `never_reply`, `drop_left`, `drop_over_bytes`, `too_big_over`, `reject_bulk`. `snmp.mock.system_mib()` is a ready-made `system` group.

## Security

Blood's `std.crypto` is unaudited, so do not rely on SNMPv3 here to protect production traffic. SNMPv2c communities travel in clear text. Never log communities or passphrases.
