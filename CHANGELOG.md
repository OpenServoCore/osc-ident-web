# Changelog

## Unreleased

- The identification run in the browser over WebUSB, in a dedicated worker (`worker.js`, driven by `host.js`), built as the npm package `@openservocore/client-ident`. The run's files are handed to the page as they are written. Its `fake` feature, on by default, runs against one simulated servo.
