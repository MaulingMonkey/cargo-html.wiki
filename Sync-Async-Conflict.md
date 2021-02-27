JavaScript `Promise`s may wish to call back into Rust code via closures while said Rust code is paused on blocking I/O via asyncifiers.  This causes issues.  There are a few solutions:

### signal handlers

* Con: Signals have all kinds of difficult edge cases.
* Pro: These wouldn't be "arbitrary time" signals, but "when paused on I/O anyways" signals.
* Con: Stack state might be FUBAR?

### defer until `some::api::process_javascript_events()`

* Pro: Straightforwardish?
* Con: How to hack up wasm-bindgen-futures to allow this?
* Con: DataView s might have changed between the closure call and the Rust dispatch

### greenish threads

* Con: One thread spinlocking could hang the DOM thread unless asyncifier adds timeouts.

### ban blocking I/O

* Con: `wasm32-wasi` main thread model starts to break down - can I skip stdlib cleanup after main?

### ban async callbacks

* ???
