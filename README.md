# blood-snmp

Pure-Blood SNMP client library (`snmp`) and `bsnmpwalk`, a small walk/get CLI.

The library has no C/FFI and no `net-snmp` dependency. It supports read-only SNMPv2c and SNMPv3 USM: `GET`, `GETNEXT`, `GETBULK`, and `walk`.

Pinned toolchain: **Blood 0.0.19**. Blood is pre-alpha; APIs can change before 1.0.

**Crypto disclaimer:** Blood's `std.crypto` is early pre-alpha and unaudited. SNMPv3 authentication and privacy in this library are not for production security use until that changes. AES-128-CFB uses a pure-Blood AES-128 block encrypt because Blood 0.0.19 does not export a public raw AES block or CFB mode.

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

`blood test` includes OID/BER/PDU unit tests, USM key-localization and AES-CFB vectors, SNMPv3 BER/Report tests, fake-transport client tests, and live UDP loopback tests against an in-process mock responder.

## Use `snmp` as a dependency

During development, add the library by path:

```sh
blood pkg add ../blood-snmp/snmp
```

After a Git tag exists:

```sh
blood pkg add github:OWNER/blood-snmp@v0.1.0 --path snmp
```

Example SNMPv2c client (live UDP):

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

Example SNMPv3 `authPriv` client:

```blood
let target = snmp.udp.resolve("127.0.0.1", 161)?
provide { snmp.transport.Transport.Live() } {
    let c = snmp.client.Client.v3(
        target,
        "v3authprivsha",
        .AuthPriv,
        .Sha1,
        "authpass1234",
        .Aes128,
        "privpass1234",
        "",
        snmp.client.Options.default(),
    )
    let oid = snmp.oid.parse("1.3.6.1.2.1.1.5.0")?
    let oids: Vec<snmp.oid.Oid> = []
    oids.push(oid)
    let vbs = snmp.client.get(mut c, oids)?
}
```

`Client` methods need the `snmp.transport.Transport` service. Tests can `provide { snmp.transport.Transport.Memory(agent) }` with an in-memory MIB.

Walk policy:

- Default walk uses `GETBULK` (`max_rep` 25).
- On `tooBig`, the client retries with a smaller repetition count, then falls back to `GETNEXT`.
- If the agent errors on `GETBULK`, the walk falls back to `GETNEXT`.
- The walk stops when an OID leaves the subtree, on `EndOfMibView`, or on an empty response.
- Every returned OID must be strictly greater than the previous one. A non-monotonic agent fails with `WalkLoop`.

SNMPv3 USM:

- The first v3 request is an engine-discovery probe (`noAuthNoPriv`, empty engine ID).
- `usmStatsUnknownEngineIDs` Reports supply `engineID`, boots, and time.
- `usmStatsNotInTimeWindows` Reports resynchronize boots/time and retry.
- Security levels: `noAuthNoPriv`, `authNoPriv`, `authPriv`.
- Authentication: HMAC-MD5-96, HMAC-SHA-1-96, HMAC-SHA-256-192.
- Privacy: AES-128-CFB (RFC 3826).

## `bsnmpwalk`

```sh
./bin/bsnmpwalk -c public 127.0.0.1
./bin/bsnmpwalk -c public -p 161 --no-bulk 127.0.0.1 1.3.6.1.2.1
./bin/bsnmpwalk --get 127.0.0.1 1.3.6.1.2.1.1.5.0
./bin/bsnmpwalk --json 127.0.0.1

# SNMPv3
./bin/bsnmpwalk -v 3 -u v3noauth -l noAuthNoPriv -p 1161 127.0.0.1
./bin/bsnmpwalk -v 3 -u v3authsha -l authNoPriv -a SHA -A authpass1234 -p 1161 127.0.0.1 --get 1.3.6.1.2.1.1.5.0
./bin/bsnmpwalk -v 3 -u v3authprivsha -l authPriv -a SHA -A authpass1234 -x AES -X privpass1234 -p 1161 127.0.0.1
./bin/bsnmpwalk -v 3 -u v3authpriv256 -l authPriv -a SHA-256 -A authpass1234 -x AES -X privpass1234 -p 1161 127.0.0.1
```

Passphrases can also come from `SNMP_AUTH_PASS` and `SNMP_PRIV_PASS` when `-A` / `-X` are omitted.

| Flag | Default | Meaning |
|---|---|---|
| `-c`, `--community` | `public` | SNMPv2c community |
| `-v`, `--snmp-version` | `2c` | SNMP version (`2c` or `3`) |
| `-p`, `--port` | `161` | UDP port |
| `-t`, `--timeout` | `2000` | Per-request timeout in milliseconds |
| `-r`, `--retries` | `2` | Retransmissions after a timeout |
| `--max-rep` | `25` | `GETBULK` max-repetitions |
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
| `<host> [root-oid]` | root `1.3.6.1.2.1.1` | Target and optional root OID |

Text output is `net-snmp`-familiar:

```text
.1.3.6.1.2.1.1.1.0 = STRING: "MockOS 1.0"
.1.3.6.1.2.1.1.3.0 = Timeticks: (123456) 0:20:34.56
```

A summary line goes to stderr. Exit status is `0` on success and `1` on failure. `-h` exits `0`.

`--version` prints the program version. SNMP version is `-v` / `--snmp-version`, because Blood's CLI derive reserves `--version`.

## Limitations

- Read-only: no `SET`, traps, or informs.
- SNMPv3 privacy is AES-128 only. DES is not implemented.
- Community strings and `noAuthNoPriv` payloads travel without encryption. Do not log secrets.
- One request at a time per client.
- Receive timeouts use a non-blocking socket plus `std.sys.Poll`; Blood 0.0.19 has no public `SO_RCVTIMEO` setter.
- Blood 0.0.19 `std.crypto` publishes HMAC-SHA1/SHA-256 and MD5, but not HMAC-MD5 or raw AES. This library builds HMAC-MD5 from MD5 and implements AES-128-CFB in pure Blood.

## License

Undecided. Keep this repository private until a license is chosen.
