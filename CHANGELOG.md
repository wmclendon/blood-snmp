# Changelog

## Unreleased

- Pin the workspace toolchain to Blood v0.0.22.
- Drop a needless `engine_id` clone in SNMPv3 report handling so `blood lint` reports 0 findings.

## v0.1.0-alpha.1 — 2026-12-23

Initial alpha of the SNMPv2c and SNMPv3 USM client library and `bsnmpwalk` CLI.

- SNMPv2c client: GET, GETNEXT, GETBULK, walk, live UDP, and `bsnmpwalk`.
- SNMPv3 USM: discovery, time sync, `noAuthNoPriv` / `authNoPriv` / `authPriv`, HMAC-MD5-96, HMAC-SHA-1-96, HMAC-SHA-256-192, AES-128-CFB.
- Unified `Config` / `Client.open` across v2c and v3.
- OID prefix, suffix, and table-index helpers; typed `Value` accessors for string, bytes, int, u64, OID, IP, and MAC.
- Well-known table roots in `snmp.tables` (`system`, `ifTable`, `ifXTable`, `ipAddrTable`, ARP, FDB, LLDP, CDP).
- Hardening tests for malformed BER/SNMPv3 packets, bad auth digests, salt length, `notInTimeWindow` resync, and walk loops.

Blood `std.crypto` is pre-alpha and unaudited. SNMPv3 in this release is not for production security use.
