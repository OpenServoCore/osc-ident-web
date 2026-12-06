# osc-ident-web

osc-ident-web runs the [osc-ident](https://github.com/OpenServoCore/osc-ident) identification in a browser. It drives an osc-adapter over WebUSB from a dedicated worker and hands the run folder back to the page as files. It builds to the npm package `@openservocore/client-ident`, which the run screen of [osc-web](https://github.com/OpenServoCore/osc-web) loads.

## Getting started

Build the npm package with nightly Rust and [wasm-pack](https://github.com/rustwasm/wasm-pack):

```sh
wasm-pack build --target web --out-dir pkg
```

A Rust crate that uses the bindings directly adds this to its `Cargo.toml`:

```toml
osc-ident-web = { git = "https://github.com/OpenServoCore/osc-ident-web", branch = "main" }
```

The `fake` feature, on by default, builds in one simulated servo, so the run screen and its tests run with no hardware.

## License

osc-ident-web is licensed under either the [Apache License, Version 2.0](LICENSE-APACHE) or the [MIT license](LICENSE-MIT) at your option.
