```javascript
        env: {
            // https://docs.rs/webplatform/0.4.2/src/webplatform/lib.rs.html#67
            emscripten_asm_const_int: function(s: ptr) {
                var n = 0;
                while (memory.read_u8(s, n) != 0) ++n;
                const text = memory.read_string(s, 0 as usize, n as usize);
                debugger;
                return eval(text) | 0;
            },
        },
```

* https://docs.rs/webplatform/0.4.2/src/webplatform/lib.rs.html#67

quicksilver w/ web-sys tries to invoke this with:

```javascript
Module.STDWEB_PRIVATE.from_js($0, (function(){return Array.from(navigator.getGamepads());})());
```