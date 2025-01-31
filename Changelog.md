# 0.2.x Series

### Breaking Changes

*   HTML is now generated to `target/cargo-html/{debug,release}/*.html` instead of `target/wasm32-{wasi,unknown-unknown}/{debug,release}/*.html`

### New Features

*   Virtual FileSystem
*   Most WASI syscalls implemented
*   Package manifest metadata driven build config

| version   | overview  |
| --------- | --------- |
| [`0.2.2`](https://github.com/MaulingMonkey/cargo-html/compare/v0.2.1...master)?  | Optimize rebuilds, better !async support, pre-seed wasi filesystem, style fixes, wasm-opt → binaryen, `wasm32-wasip1` support
| [`0.2.1`](https://github.com/MaulingMonkey/cargo-html/compare/v0.2.0...v0.2.1)   | Path sanitization, experimental xterm.js support, console styling, bump wasm-opt dependency from 99 → 100, html template support, manifest env vars
| [`0.2.0`](https://github.com/MaulingMonkey/cargo-html/compare/v0.1.5...v0.2.0)   | Virtual filesystem, args/env/clock syscalls, console colors, metadata driven config



# 0.1.x Series

| version   | overview  |
| --------- | --------- |
| [`0.1.5`](https://github.com/MaulingMonkey/cargo-html/compare/v0.1.4...v0.1.5)   | subcommands, more metadata support, bypass wasm-pack, `cargo web` support
| [`0.1.4`](https://github.com/MaulingMonkey/cargo-html/compare/v0.1.3...v0.1.4)   | minigames example, fixed FireFox (removed webworkers, added asyncify)
| [`0.1.3`](https://github.com/MaulingMonkey/cargo-html/compare/v0.1.2...v0.1.3)   | buffered `stdin`, remove unused console from wasm-pack template
| [`0.1.2`](https://github.com/MaulingMonkey/cargo-html/compare/v0.1.1...v0.1.2)   | typescript, metadata, `wasm-pack` support, syscalls: sleep, random
| [`0.1.1`](https://github.com/MaulingMonkey/cargo-html/compare/v0.1.0...v0.1.1)   | `stdin` reads
| [`0.1.0`](https://github.com/MaulingMonkey/cargo-html/commits/v0.1.0/)           | Basic proof of concept
