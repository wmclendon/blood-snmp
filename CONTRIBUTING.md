# Contributing

Keep changes focused and covered by tests.

## Setup

Blood **v0.0.30** is the pinned toolchain. Linux needs `lld` and Clang 16+ (18+ on arm64). macOS arm64 needs Apple Clang 17+ or upstream Clang 18+.

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh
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

CI runs the same commands on Linux x86-64 and macOS arm64 for every pull request.

`blood lint` should report 0 findings. Do not commit `./bin/`, `.blood/`, or temporary `snmpd` configs.

## Layout

- `snmp/` — reusable library. Public modules, types, and functions need doc comments.
- `bsnmpwalk/` — demo CLI.
- `examples/` — library snippets for downstream packages.

The library must not depend on `bsnmpwalk`.

## Pull requests

Describe the user-visible change, the tests you ran, and any Blood toolchain caveats. SNMPv3 crypto changes should mention that `std.crypto` is unaudited.
