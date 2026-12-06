# osc-ident-web

[![CI](https://github.com/OpenServoCore/osc-ident-web/actions/workflows/ci.yml/badge.svg)](https://github.com/OpenServoCore/osc-ident-web/actions/workflows/ci.yml)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

osc-ident-web runs the identification of an [OpenServoCore](https://github.com/OpenServoCore) servo from a web page.

[osc-ident](https://github.com/OpenServoCore/osc-ident) measures a servo over its bus, computes the constants its control loops run on and installs them on the servo. osc-ident-web is the same run, built to WebAssembly. It drives the OSC USB adapter over WebUSB from a dedicated worker. The OSC USB adapter is a WCH-LinkE debug probe with the [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) firmware. osc-ident-web hands the run's files back to the page as the run writes them. The package is `@openservocore/client-ident`, and the run screen of [osc-web](https://github.com/OpenServoCore/osc-web) uses it.

## Highlights

- The command-line tool's whole run, its resume of a stopped run and its save of the accepted constants onto the servo, step for step, with the same rules and the same run folder of files.
- Runs in a dedicated worker, so the run keeps its timing while the tab is in the background.
- Every file of the run folder reaches the page as the run writes it, so the page can keep it and resume a stopped run.
- A simulated servo, so a page and its tests run with no hardware.
- As with the command-line tool, the steps that drive the motor are for servos with metal gears only. WebUSB needs a Chromium-based browser, such as Chrome or Edge.

## Getting started

The package is not on npm. It is built from a clone of this repository with the commands below. The build needs the Rust nightly toolchain, the `wasm32-unknown-unknown` target and [wasm-pack](https://github.com/rustwasm/wasm-pack) (`cargo install wasm-pack`). The repository's `rust-toolchain.toml` selects the nightly toolchain.

```sh
git clone https://github.com/OpenServoCore/osc-ident-web
cd osc-ident-web
rustup target add wasm32-unknown-unknown
wasm-pack build --target web --out-dir pkg
```

A page also needs [osc-client-web](https://github.com/OpenServoCore/osc-client-web) to connect to the adapter. osc-client-web is built the same way, from its own clone. The page takes both built packages as local path dependencies in its `package.json`. Each repository's own `package.json` points into its `pkg/` folder, so a dependency names the clone. In this example both clones are next to the app:

```json
"@openservocore/client": "file:../osc-client-web",
"@openservocore/client-ident": "file:../osc-ident-web"
```

Then `npm install` in the app links them.

The worker is a module with one line of content. In this example the module is `ident.worker.ts`:

```ts
import "@openservocore/client-ident/worker";
```

The page starts a worker on that module, in the form a bundler such as Vite understands, lends it the adapter and runs the identification of servo 1. The run reads a servo profile and a tuning policy. The page gives them as files, each with a path of its choice inside the run, and names the two paths in `nameplate` and `policy`. In [osc-ident's `testdata/mg90-d`](https://github.com/OpenServoCore/osc-ident/tree/main/testdata/mg90-d), `profile.json` is the profile of an MG90 servo and `default-policy.json` is the default policy. These two files work for the example.

```ts
import { IdentWorker } from "@openservocore/client-ident/host";

const ident = new IdentWorker(
  new Worker(new URL("./ident.worker.ts", import.meta.url), { type: "module" }),
);
await ident.ready;

// profileBytes and policyBytes: the contents of the two files, as Uint8Array.
const args = {
  id: 1,
  nameplate: "profiles/mg90-d.json", // path of the servo profile
  policy: "policies/default.json",
  files: [
    { path: "profiles/mg90-d.json", bytes: profileBytes },
    { path: "policies/default.json", bytes: policyBytes },
  ],
};

// `client` is the page's OscClient, connected as in osc-client-web's Getting started.
// It closes the adapter and lends it to the worker, which opens it again.
const device = await client.release();
try {
  const outcome = await ident.run(device, args, (progress) => console.log(progress));
  // Whether the run accepted a set of constants, the run folder and its files.
  console.log(outcome.accepted, outcome.root, outcome.files.length);
} finally {
  await client.reclaim();
  ident.close();
}
```

`ident.runFake(args, onProgress)` runs against the simulated servo instead, with no device.

A Rust crate built to WebAssembly that uses these bindings takes them from git:

```toml
[dependencies]
osc-ident-web = { git = "https://github.com/OpenServoCore/osc-ident-web", branch = "main" }
```

## Feature flags

| Feature | Default | What it adds |
|---|---|---|
| `fake` | on | `runFake`, `resumeFake` and `saveFake`, on one simulated servo at rest. The simulated servo runs no motor, so a run stops at its probe step. `wasm-pack build --target web --out-dir pkg -- --no-default-features` builds the package without it. |

## Concepts

**One owner for the adapter.** The page's client and the worker cannot share the adapter. The page's `OscClient.release()` closes the device and hands it over. The run opens the device and closes it again when it ends. Then `OscClient.reclaim()` takes it back. A run refuses a device that is still open. The page reclaims the device whether the run succeeds or throws.

**The run's files.** The run keeps its folder in memory, at paths such as `<uid>/<UTC time>/run.json`. Each write and move goes to the `onStore` callback, in order. The run settles only after the last callback has settled, so a page can mirror the folder into its own storage. The outcome also holds the whole folder.

**Stop and resume.** `stop()` stops the run in the same way that Ctrl-C stops the command-line tool. The current step stops between its measurements and ends with the torque off. A page closed in the middle of a run leaves the servo in the same state as a killed command-line run. Each motor drive ends when the servo's bus dead-man timer runs out. The values the run wrote stay unsaved until a reboot. `resume` continues a stopped run from its folder. `planResume` says what a resume would do, before anything is sent. A worker serves one run, so each run takes a new worker.

**Saving.** A run never saves on the servo. `save` installs the run's accepted final set. It backs up the servo's stored state, installs and checks the set, saves it and reads it back after a reboot.

## Further reading

- `host.d.ts` and `pkg/osc_ident_web.d.ts`, generated by the build: the worker's calls and every argument and outcome type, with their docs.
- [osc-ident](https://github.com/OpenServoCore/osc-ident): what each step measures, the servo profile and tuning policy, and the run folder.
- [osc-client-web](https://github.com/OpenServoCore/osc-client-web): the client that connects to the adapter and lends it.
- [osc-web](https://github.com/OpenServoCore/osc-web): a complete app with a run screen on this package.

## Contributing

There is no separate contributing guide. CI runs these checks on every pull request, with nightly Rust and the `wasm32-unknown-unknown` target, and they can be run locally first:

```sh
cargo fmt --all -- --check
cargo clippy --target wasm32-unknown-unknown --tests -- -D warnings
cargo clippy --tests -- -D warnings
cargo test
wasm-pack build --target web --out-dir pkg
wasm-pack test --node
node --test tests/*.test.mjs
```

The tests run over the simulated servo and need no hardware. `node --test` drives the worker and its page side over the built package, so it runs after `wasm-pack build`.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.

Unless stated otherwise, any contribution submitted for inclusion in this work is licensed as above, without any additional terms or conditions.
