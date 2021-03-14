`cargo html` reads `Cargo.toml` package metadata for build configuration / settings.



# Override build settings (✔️ `master`, ✔️ crates.io)

```toml
[package.metadata.html]
cargo-web = true # use `cargo web` for bins/examples, even if they have no `stdweb` dependency.
wasm-pack = true # use `wasm-pack` for cdylibs, even if they have no `wasm-bindgen` dependency.
asyncify = false # don't asyncify `wasm32-wasi` binaries
```

Or have `cargo html` ignore a package outright:

```toml
package.metadata.html = false # ignore this package, don't build any of its bins, examples, or cdylibs
```



# HTML Templates (✔️ `master`, ⚠️ crates.io)

It's possible to customize the generated/wrapping HTML.

```toml
[package.metadata.html]
template = "basic"          # use https://github.com/MaulingMonkey/cargo-html/blob/master/template/html/basic.html
template = "console"        # use https://github.com/MaulingMonkey/cargo-html/blob/master/template/html/console.html
template = "some/file.html" # use a custom template (relative to this Cargo.toml, must end in ".html")
```

The exact placeholders are not 100% stabilized yet.  Currently they include:

* `{TARGET_NAME}` - replaced with e.g. `cargo-html`, `my-rust-bin`, etc. (extensionless)
* `{CONFIG}` - replaced with e.g. `debug` or `release`
* `<!-- STYLES -->` - replaced with a `<style>...</style>` tag supporting `cargo html`'s generated JavaScript
* `<!-- SCRIPTS -->` - replaced with a `<script>...</script>` tag containing `cargo html`'s generated JavaScript


# WASI settings (✔️ `master`, ✔️ crates.io)

Many/most/all of these settings only really apply to builds targeting WASI.

```toml
[package.metadata.html.wasi]
trap             = "fatal"
clock            = "nondeterministic"
# ...
```



## Environment

### `args` - override command line arguments
```toml
[package.metadata.html.wasi]
args = ["program_name.wasm", "arg1", "arg2"]
```

If not set, `document.location` will be used (e.g. `hello-world.html?a%20b%20c` 🢡 `["hello-world.html", "a", "b", "c"]`)

### `env` - environment variable settings
```toml
[package.metadata.html.wasi.env]
CARGO_HTML              = "1"
RUST_BACKTRACE          = "1"
```

Eventually, `${env:...}` style placeholders may be supported.  They are currently not, and behavior for trying to use them is unspecified.



## Determinism

### `determinism` - controls default behavior of several syscalls
* `"nondeterministic"`  - Allow program behavior to change between runs based on the state of the outside world (randomness, sleep, clocks, etc.)
* `"disabled"`          - Disable syscalls that might allow program behavior to change between runs.

### `sleep` - controls the `sched_yield` and `poll_oneoff` syscalls.
* `"nondeterministic"`  - Allow the program to sleep through asyncifier, or busy-wait if that's unavailable.
* `"busy-wait"`         - Check the time in a loop.
* `"skip"`              - Skip/ignore requests for the program to sleep.
* `"disabled"`          - Disable the syscalls.

### `clock` - controls `clock_*` and filesystem syscalls relating to time.
* `"nondeterministic"`  - Allow the program access to the real time.
* `"zero"`              - Pretend it's Jan 1, 1970, and that the program executes instantly.
* `"disabled"`          - Disable the syscalls.

### `random` - controls the `random_get` syscall.
*   `"nondeterministic"` - use [`Crypto.getRandomValues()`], asserting if it's unavailable.
*   `"insecure-nondeterministic"` - use [`Crypto.getRandomValues()`], or [`Math.random()`] as a fallback.
*   ~~`"insecure-deterministic"`~~ - use a hardcoded, fixed-seed PRNG of some sort.  Not yet implemented.
*   `"disabled"` - don't provide the syscall at all.

MDN recommends against using even [`Crypto.getRandomValues()`] to generate encryption keys - recommending [`SubtleCrypto.generateKey()`] instead.
See the linked MDN documentation for more details.

**⚠️ NOTE WELL:** WASI expects `random_get` implementations to provide "high-quality random data", and for the implementation to block if unable to provide it.
[`Math.random()`] does *not* provide cryptographically secure random numbers, so `"insecure-*"` arguably violate the WASI spec.
You might use them for offline replayable debugging sessions, and for terrible insecure single player web games, but you should *not* use them for secure communications!

**⚠️ NOTE WELL:** Rust's `HashMap`s will panic when they fail to randomize their seed if this is `"disabled"`!

[`Crypto.getRandomValues()`]:   https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues
[`Math.random()`]:              https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random
[`SubtleCrypto.generateKey()`]: https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/generateKey



## I/O

### Input: `stdin`

* `"tty"`       - Attach keyboard listeners to the DOM if possible
* `"badfd"`     - No file descriptor is opened, resulting in `ERRNO_BADFD` errors if read.
* `"prompt"`    - Use [`Window.prompt()`] whenever stdin is read, and has run out of input.

[`Window.prompt()`]:    https://developer.mozilla.org/en-US/docs/Web/API/Window/prompt

### Output: `stdout` / `stderr` / `trace_exit_0` / `trace_exit_n` / `trace_signal` / `trace_io_error`

* `undefined`       - Per `"tty"` if available, otherwise per `"null"`
* `"tty"`           - Insert HTML before `tty.input`
* `"badfd"`         - No file descriptor is opened, resulting in `ERRNO_BADFD` errors if written.
* `"null"`          - Writes are ignored, as if written to `/dev/null`.
* `"console-log"`   - Use [`console.log(...)`]
* `"console-error"` - Use [`console.error(...)`]

[`console.log(...)`]:   https://developer.mozilla.org/en-US/docs/Web/API/Console/log
[`console.error(...)`]: https://developer.mozilla.org/en-US/docs/Web/API/Console/error



## Misc

### `trap` - controls the behavior of `raise(SIGTRAP)`

* `"fatal"`             - Kill the process (fatal signal)
* `"soft-debugger"`     - Trigger `debugger`, and then return successfully.
* `"debugger"`          - Trigger `debugger`.  If this appeared to trigger a real debugger (>15ms pause), return successfully, otherwise kill the process.
* `"fatal-debugger"`    - Trigger `debugger`, and then kill the process.



# Filesystem settings (❌ `master`, ❌ crates.io)

```toml
[package.metadata.html.filesystem]
"/"              = "readonly"
"/temp"          = "temporary"
"/home/username" = "localstorage:prefix"
```
