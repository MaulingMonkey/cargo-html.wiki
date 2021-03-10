### Build Tools

[`cargo wasi`](https://github.com/bytecodealliance/cargo-wasi)
* Pro:  `fn main() { ... }`
* Pro:  WASI!
* Con:  I can't figure out how to get wasm_bindgen support.

[`cargo web`](https://github.com/koute/cargo-web) / [`stdweb`](https://github.com/koute/stdweb)
* Pro:  `fn main() { ... }` for `wasm32-unknown-unknown` builds
* Pro:  `stdweb::js! { ... }` macro is neato
* Con:  unmaintained
* Con:  undefined behavior breaks on rustc 1.48+

[`wasm-pack`](https://github.com/rustwasm/wasm-pack)
* Pro:  [`wasm-bindgen`](https://github.com/rustwasm/wasm-bindgen) support
* Pro:  main-ish `#[wasm_bindgen(start)]` support
* Con:  no `fn main() { ... }` support
* Con:  emoji spam and a focus on nodejs packaging, awkward to adapt for the web

### Terminals

[`xterm.js`](https://github.com/xtermjs/xterm.js)
* Pro:  Better input support (IMEs, mobile screen keyboards, pastes, etc.)
* Pro:  Better, more thorough ANSI escape code handling
* Con:  Slightly more restrictive color handling customization
* Con:  More awkward line-based output for e.g. line-wrapped modes
* Con:  `MIT` only, whereas builtin is `MIT OR Apache-2.0`

I should seriously consider contributing improvements to xterm.js, instead of rolling my own.

### WASI Runtimes

[wasmer-js](https://github.com/wasmerio/wasmer-js) is an alternative browser implementation of WASI
* Pro:  contains a much more mature and tested browser implementation of WASI
* Con:  reads of stdin require `window.prompt`s / don't (ab)use asyncification
