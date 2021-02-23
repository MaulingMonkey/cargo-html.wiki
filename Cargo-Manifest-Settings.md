`cargo html` reads `Cargo.toml` package metadata for build configuration / settings.

### Have `cargo html` ignore a package

```toml
package.metadata.html = false # ignore this package, don't build any of its bins, examples, or cdylibs
```

### Build settings

```toml
[package.metadata.html]
cargo-web = true # use `cargo web` for bins/examples, even if they have no `stdweb` dependency.
wasm-pack = true # use `wasm-pack` for cdylibs, even if they have no `wasm-bindgen` dependency.
```

### WASI settings (not yet implemented)

```toml
[package.metadata.html.wasi]
stdin            = "#cargo-html-console"
stdout           = "#cargo-html-console"
stderr           = "#cargo-html-console"
random           = "nondeterministic"
clock            = "nondeterministic"
sleep            = "async"
signals          = "enabled"
```

### Environment settings (not yet implemented)

```toml
[package.metadata.html.env]
"key1"           = "value1"
"key2"           = "value2"
"key3"           = "${env:key3}" # or another placeholder option?
```

### Filesystem settings (not yet implemented)

```toml
[package.metadata.html.filesystem]
"."              = "/home/username" # set the initial current working directory
"/"              = "readonly"
"/temp"          = "temporary"
"/home/username" = "localstorage:prefix"
```
