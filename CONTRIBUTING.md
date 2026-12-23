# Contributing

This repository is private while the API settles. Keep changes focused and covered by tests.

## Setup

Blood **v0.0.19** is the pinned toolchain. Clang 16+ and `lld` are required on Linux.

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/install.sh
sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Checks

```sh
blood check
blood lint
blood test
blood build bsnmpwalk.main -o ./bin/bsnmpwalk
```

`blood lint` should report 0 findings. Do not commit `./bin/`, `.blood/`, or temporary `snmpd` configs.

## Layout

- `snmp/` — reusable library. Public modules, types, and functions need doc comments.
- `bsnmpwalk/` — demo CLI.
- `examples/` — library snippets for downstream packages.

The library must not depend on `bsnmpwalk`.

## Pull requests

Describe the user-visible change, the tests you ran, and any Blood toolchain caveats. SNMPv3 crypto changes should mention that `std.crypto` is unaudited.
