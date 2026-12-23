# blood-snmp

Pure-Blood SNMPv2c client library (`snmp`) and `bsnmpwalk`, a small walk/get CLI.

The library has no C/FFI and no `net-snmp` dependency. Phase 1 is read-only SNMPv2c: `GET`, `GETNEXT`, `GETBULK`, and `walk`.

Pinned toolchain: **Blood 0.0.19**. Blood is pre-alpha; APIs can change before 1.0.

## Layout

```text
workspace.blood
snmp/          reusable library
bsnmpwalk/     demo CLI
```

Blood packages keep sources at the package root (`blood new --lib`), not under `src/`.

## Build and test

```sh
# Blood 0.0.19+, Clang 16+, and lld on Linux
export PATH="$HOME/.blood/bin:$PATH"

blood check
blood lint
blood test
blood build bsnmpwalk.main -o ./bin/bsnmpwalk
```

`blood test` includes OID/BER/PDU unit tests, fake-transport client tests, and live UDP loopback tests against an in-process mock SNMPv2c responder.

## Use `snmp` as a dependency

During development, add the library by path:

```sh
blood pkg add ../blood-snmp/snmp
```

After a Git tag exists:

```sh
blood pkg add github:OWNER/blood-snmp@v0.1.0 --path snmp
```

Example client (live UDP):

```blood
let target = snmp.udp.resolve("127.0.0.1", 161)?
let root = snmp.oid.parse("1.3.6.1.2.1.1")?
provide { snmp.transport.Transport.Live() } {
    let c = snmp.client.Client.new(target, "public", snmp.client.Options.default())
    let walked = snmp.client.walk(mut c, root)?
    for vb in walked.varbinds {
        // vb.oid, vb.value
    }
}
```

`Client` methods need the `snmp.transport.Transport` service. Tests can `provide { snmp.transport.Transport.Memory(agent) }` with an in-memory MIB.

Walk policy:

- Default walk uses `GETBULK` (`max_rep` 25).
- On `tooBig`, the client retries with a smaller repetition count, then falls back to `GETNEXT`.
- If the agent errors on `GETBULK`, the walk falls back to `GETNEXT`.
- The walk stops when an OID leaves the subtree, on `EndOfMibView`, or on an empty response.
- Every returned OID must be strictly greater than the previous one. A non-monotonic agent fails with `WalkLoop`.

## `bsnmpwalk`

```sh
./bin/bsnmpwalk -c public 127.0.0.1
./bin/bsnmpwalk -c public -p 161 --no-bulk 127.0.0.1 1.3.6.1.2.1
./bin/bsnmpwalk --get 127.0.0.1 1.3.6.1.2.1.1.5.0
./bin/bsnmpwalk --json 127.0.0.1
```

| Flag | Default | Meaning |
|---|---|---|
| `-c`, `--community` | `public` | SNMPv2c community |
| `-v`, `--snmp-version` | `2c` | SNMP version (`2c` only) |
| `-p`, `--port` | `161` | UDP port |
| `-t`, `--timeout` | `2000` | Per-request timeout in milliseconds |
| `-r`, `--retries` | `2` | Retransmissions after a timeout |
| `--max-rep` | `25` | `GETBULK` max-repetitions |
| `--bulk` | on | Use `GETBULK` walking |
| `--no-bulk` | off | Force `GETNEXT` walking |
| `--get` | off | Single `GET` of the given OID |
| `--json` | off | JSON output |
| `-h`, `--help` / `--version` | | Help and program version |
| `<host> [root-oid]` | root `1.3.6.1.2.1.1` | Target and optional root OID |

Text output is `net-snmp`-familiar:

```text
.1.3.6.1.2.1.1.1.0 = STRING: "MockOS 1.0"
.1.3.6.1.2.1.1.3.0 = Timeticks: (123456) 0:20:34.56
```

A summary line goes to stderr. Exit status is `0` on success and `1` on failure. `-h` exits `0`.

`--version` prints the program version. SNMP version is `-v` / `--snmp-version`, because Blood's CLI derive reserves `--version`.

## Limitations

- SNMPv2c only. SNMPv3 USM is Phase 2.
- Read-only: no `SET`, traps, or informs.
- Community strings travel in clear text. Do not log them.
- One request at a time per client.
- Receive timeouts use a non-blocking socket plus `std.sys.Poll`; Blood 0.0.19 has no public `SO_RCVTIMEO` setter.

## License

Undecided. Keep this repository private until a license is chosen.
