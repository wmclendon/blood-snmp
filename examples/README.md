# Library examples

Most of these snippets are covered by `snmp/api_tests.blood` and `snmp/table_tests.blood`.

## SNMPv2c walk of `system`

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

## Streaming a large table

```blood
let table = snmp.tables.parse_root(snmp.tables.DOT1D_TP_FDB)?
let w = snmp.tables.TableWalker.new(c, snmp.tables.columns_from_table(table, [2, 3]))?
loop {
    let batch = snmp.tables.TableWalker.next(mut w, mut c)?
    if batch is .None {
        break
    }
    for row in batch.unwrap_or([]) {
        let mac = snmp.oid.format(row.index, false)
    }
}
```

## SNMPv3 authPriv GET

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

## Table index extraction

```blood
let column = snmp.oid.parse("1.3.6.1.2.1.2.2.1.2")?  // ifDescr
let instance = snmp.oid.parse("1.3.6.1.2.1.2.2.1.2.5")?
let idx = snmp.oid.index_arcs(column, instance)?  // [5]
```
