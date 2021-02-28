# Footguns

* `curl-sys` (and thus `wasm-pack`) doesn't like `target-feature=+crt-static` (will fail to link malloc etc.)

# Local Paths

* `%USERPROFILE%\.rustup\toolchains\stable-x86_64-pc-windows-msvc\lib\rustlib\x86_64-pc-windows-msvc\bin\rust-lld.exe`
* `%LOCALAPPDATA%\.wasm-pack\wasm-opt-171374efd61df962\wasm-opt.exe`
* `%LOCALAPPDATA%\.wasm-pack\wasm-bindgen-*\wasm-bindgen[-test-runner].exe`

# rust-lang/rust

* [compiler/rustc_target/src/spec/wasm32_base.rs](https://github.com/rust-lang/rust/blob/3f5aee2d5241139d808f4fdece0026603489afd1/compiler/rustc_target/src/spec/wasm32_base.rs)
* [compiler/rustc_codegen_ssa/src/back/linker.rs](https://github.com/rust-lang/rust/blob/3f5aee2d5241139d808f4fdece0026603489afd1/compiler/rustc_codegen_ssa/src/back/linker.rs)
* [library/std/src/sys/wasm/alloc.rs](https://github.com/rust-lang/rust/blob/3f5aee2d5241139d808f4fdece0026603489afd1/library/std/src/sys/wasm/alloc.rs)
* rust-lang/rust/[src/ci/docker/host-x86_64/dist-various-2/build-wasi-toolchain.sh](https://github.com/rust-lang/rust/blob/019610754363d1d92a8d0f364d2c0909d6f53dfd/src/ci/docker/host-x86_64/dist-various-2/build-wasi-toolchain.sh)

# WASM exports of note

* `__data_end`
* `__heap_base` (could this be modified at runtime before calling into wasm?)

# References

* [wasmtime's js-polyfill/wasi.js](https://github.com/bytecodealliance/wasmtime/blob/polyfill/wasmtime-wasi/js-polyfill/wasi.js)
* [Rust 🦀 and WebAssembly 🕸](https://rustwasm.github.io/docs/book/)
* [WebAssembly/binaryen](https://github.com/WebAssembly/binaryen)
    * [asyncify](https://kripken.github.io/blog/wasm/2019/07/16/asyncify.html)
    * [src/passes/Asyncify.cpp](https://github.com/WebAssembly/binaryen/blob/6371cf63687c3f638b599e086ca668c04a26cbbb/src/passes/Asyncify.cpp#L17)
* [cargo-wasi/wasm-opt](https://bytecodealliance.github.io/cargo-wasi/wasm-opt.html)
* [rustwasm/boook/game-of-life/code-size](https://rustwasm.github.io/book/game-of-life/code-size.html)
* [(rustwasm) Memory Model in WebAssembly](https://sendilkumarn.com/blog/rustwasm-memory-model/)
* [rustwasm/team#81](https://github.com/rustwasm/team/issues/81) What should the memory layout look like for wasm modules?
* [Multithreading Rust and Wasm](https://rustwasm.github.io/2018/10/24/multithreading-rust-and-wasm.html)
* [rust-lang/rust#79997](https://github.com/rust-lang/rust/pull/79997) Add a -Zwasi-exec-model codegen option for emitting WASI reactors
* [WebAssembly Linear Memory](https://wasmbyexample.dev/examples/webassembly-linear-memory/webassembly-linear-memory.rust.en-us.html)

Other projects / semi-unrelated:

* [assemblyscript.org/memory](https://www.assemblyscript.org/memory.html#importing-memory)
* [wasi-fs-access](https://github.com/GoogleChromeLabs/wasi-fs-access)
* [WebAssembly shell](https://rreverser.com/webassembly-shell-with-a-real-filesystem-access-in-a-browser/)

# Memory Models

### LLD Default

* static data
* small stack (growing down)
* heap daa

### Rust Default?

* 1 MiB main thread stack (growing down)
* static data
* heap data (growing up)

# Command line options for `wasm-ld`

* `--global-base=<value>` is of particular note for memory model (ab)use

```
--allow-undefined-file=<value>
                        Allow symbols listed in <file> to be undefined in linked binary
--allow-undefined      Allow undefined symbols in linked binary
--check-features       Check feature compatibility of linked objects (default)
--color-diagnostics=<value>
                        Use colors in diagnostics; one of 'always', 'never', 'auto'
--color-diagnostics    Use colors in diagnostics
--compress-relocations Compress the relocation targets in the code section.
--demangle             Demangle symbol names
--emit-relocs          Generate relocations in output
--entry <entry>        Name of entry point symbol
--error-limit=<value>  Maximum number of errors to emit before stopping (0 = no limit)
--experimental-pic     Enable Experimental PIC
--export-all           Export all symbols (normally combined with --no-gc-sections)
--export-dynamic       Put symbols in the dynamic symbol table
--export-table         Export function table to the environment
--export=<value>       Force a symbol to be exported
-E                     Alias for --export-dynamic
--fatal-warnings       Treat warnings as errors
--features=<value>     Comma-separated used features, inferred from input objects by default.
--gc-sections          Enable garbage collection of unused sections
--global-base=<value>  Where to start to place global data
--growable-table       Remove maximum size from function table, allowing table to grow
--help                 Print option help
--import-memory        Import memory from the environment
--import-table         Import function table from the environment
--initial-memory=<value>
                        Initial size of the linear memory
--lto-O<opt-level>     Optimization level for LTO
--lto-partitions=<value>
                        Number of LTO codegen partitions
-L <dir>               Add a directory to the library search path
-l <libName>           Root name of library to use
--max-memory=<value>   Maximum size of the linear memory
--merge-data-segments  Enable merging data segments
--mllvm <value>        Options to pass to LLVM
-m <value>             Set target emulation
--no-check-features    Ignore feature compatibility of linked objects
--no-color-diagnostics Do not use colors in diagnostics
--no-demangle          Do not demangle symbol names
--no-entry             Do not output any entry point
--no-export-dynamic    Do not put symbols in the dynamic symbol table (default)
--no-gc-sections       Disable garbage collection of unused sections
--no-merge-data-segments
                        Disable merging data segments
--no-pie               Do not create a position independent executable (default)
--no-print-gc-sections Do not list removed unused sections
--no-whole-archive     Do not force load of all members in a static library (default)
-O <value>             Optimize output file size
-o <path>              Path to file to write output
--pie                  Create a position independent executable
--print-gc-sections    List removed unused sections
--relocatable          Create relocatable object file
--reproduce=<value>    Dump linker invocation and input files for debugging
--rsp-quoting=[posix,windows]
                        Quoting style for response files
--shared-memory        Use shared linear memory
--shared               Build a shared object
--stack-first          Place stack at start of linear memory rather than after data
--strip-all            Strip all symbols
--strip-debug          Strip debugging information
-S                     Alias for --strip-debug
-s                     Alias for --strip-all
--thinlto-cache-dir=<value>
                        Path to ThinLTO cached object file directory
--thinlto-cache-policy=<value>
                        Pruning policy for the ThinLTO cache
--thinlto-jobs=<value> Number of ThinLTO jobs. Default to --threads=
--threads=<value>      Number of threads. '1' disables multi-threading. By default all available hardware threads are used
--trace-symbol=<value> Trace references to symbols
--trace                Print the names of the input files
-t                     Alias for --trace
--undefined=<value>    Force undefined symbol during linking
--verbose              Verbose mode
--version              Display the version number and exit
-v                     Display the version number
--whole-archive        Force load of all members in a static library
--wrap=<symbol>=<symbol>
                        Use wrapper functions for symbol
-y <value>             Alias for --trace-symbol
-z <option>            Linker option extensions
```
