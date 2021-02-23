`cargo html` reads `Cargo.toml` package metadata for build configuration / settings.

### Have `cargo html` ignore a package

```toml
package.metadata.html = false # `cargo html` should ignore this package, and not build any of its bins, examples, or cdylibs
```

### Build settings

```toml
[package.metadata.html]
cargo-web = true # forces `cargo html` to use `cargo web` for bins/examples, even if they have no `stdweb` dependency.
wasm-pack = true # forces `cargo html` to use `wasm-pack` for cdylibs, even if they have no `wasm-bindgen` dependency.
```