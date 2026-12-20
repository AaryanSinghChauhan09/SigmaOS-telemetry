# SigmaOS-telemetry

SigmaOS telemetry component — opt-in usage/diagnostics event collection primitives.

- **Category:** System
- **Engine:** telemetry
- **Language:** Rust

## Usage

```sh
cargo build && cargo test
```

Library crate (`src/lib.rs` only): event model and buffering for system telemetry.

## Build & Test

```sh
cargo build
cargo test
```

Tests follow AAA pattern (`tests/integration_test.rs`).

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
