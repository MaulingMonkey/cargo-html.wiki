# Freestanding install notes

```sh
# have Python 3.6+ installed and in path
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
emsdk install  1.39.20  # emscripten LLVM and rustc LLVM must "match"
emsdk activate 1.39.20  # https://github.com/emscripten-core/emscripten/issues/12551
```

# hello world imports/exports when compiled as wasm32-unknown-emscripten, after wasm-opt, without asyncify

```text
import {module: 'env', name: 'invoke_viiiii', kind: 'function'}
import {module: 'env', name: '__cxa_find_matching_catch_2', kind: 'function'}
import {module: 'env', name: 'getTempRet0', kind: 'function'}
import {module: 'env', name: '__resumeException', kind: 'function'}
import {module: 'env', name: 'invoke_iii', kind: 'function'}
import {module: 'env', name: 'invoke_ii', kind: 'function'}
import {module: 'env', name: 'invoke_viii', kind: 'function'}
import {module: 'env', name: 'invoke_vi', kind: 'function'}
import {module: 'env', name: 'invoke_vii', kind: 'function'}
import {module: 'env', name: 'invoke_viiiiii', kind: 'function'}
import {module: 'env', name: 'invoke_viiiiiii', kind: 'function'}
import {module: 'env', name: 'invoke_v', kind: 'function'}
import {module: 'env', name: 'invoke_i', kind: 'function'}
import {module: 'env', name: 'invoke_viiii', kind: 'function'}
import {module: 'env', name: 'invoke_iiiiii', kind: 'function'}
import {module: 'env', name: 'invoke_iiii', kind: 'function'}
import {module: 'env', name: 'pthread_mutexattr_destroy', kind: 'function'}
import {module: 'env', name: 'nanosleep', kind: 'function'}
import {module: 'env', name: 'pthread_condattr_init', kind: 'function'}
import {module: 'env', name: 'pthread_condattr_setclock', kind: 'function'}
import {module: 'env', name: 'pthread_condattr_destroy', kind: 'function'}
import {module: 'env', name: 'clock_gettime', kind: 'function'}
import {module: 'env', name: 'pthread_mutexattr_init', kind: 'function'}
import {module: 'env', name: 'pthread_mutexattr_settype', kind: 'function'}
import {module: 'env', name: 'pthread_rwlock_unlock', kind: 'function'}
import {module: 'env', name: 'pthread_rwlock_rdlock', kind: 'function'}
import {module: 'env', name: '__cxa_find_matching_catch_4', kind: 'function'}
import {module: 'env', name: 'llvm_eh_typeid_for', kind: 'function'}
import {module: 'env', name: 'abort', kind: 'function'}
import {module: 'env', name: '__cxa_begin_catch', kind: 'function'}
import {module: 'env', name: '__cxa_end_catch', kind: 'function'}
import {module: 'env', name: '__cxa_allocate_exception', kind: 'function'}
import {module: 'env', name: '__cxa_throw', kind: 'function'}
import {module: 'wasi_snapshot_preview1', name: 'fd_close', kind: 'function'}
import {module: 'env', name: '__sys_getdents64', kind: 'function'}
import {module: 'env', name: '__sys_open', kind: 'function'}
import {module: 'env', name: '__sys_fstat64', kind: 'function'}
import {module: 'env', name: '__sys_stat64', kind: 'function'}
import {module: 'env', name: '__sys_mkdir', kind: 'function'}
import {module: 'env', name: '__sys_rename', kind: 'function'}
import {module: 'env', name: '__sys_getcwd', kind: 'function'}
import {module: 'env', name: '__sys_read', kind: 'function'}
import {module: 'env', name: '__sys_rmdir', kind: 'function'}
import {module: 'env', name: '__sys_unlink', kind: 'function'}
import {module: 'wasi_snapshot_preview1', name: 'fd_write', kind: 'function'}
import {module: 'wasi_snapshot_preview1', name: 'environ_sizes_get', kind: 'function'}
import {module: 'wasi_snapshot_preview1', name: 'environ_get', kind: 'function'}
import {module: 'wasi_snapshot_preview1', name: 'fd_fdstat_get', kind: 'function'}
import {module: 'env', name: 'emscripten_resize_heap', kind: 'function'}
import {module: 'env', name: 'emscripten_memcpy_big', kind: 'function'}
import {module: 'env', name: '__cxa_uncaught_exceptions', kind: 'function'}
import {module: 'env', name: '__handle_stack_overflow', kind: 'function'}
import {module: 'env', name: 'setTempRet0', kind: 'function'}
import {module: 'env', name: 'invoke_viijj', kind: 'function'}
import {module: 'env', name: 'invoke_jiii', kind: 'function'}
import {module: 'env', name: 'invoke_jii', kind: 'function'}
import {module: 'env', name: 'invoke_jiiii', kind: 'function'}
import {module: 'env', name: 'invoke_vji', kind: 'function'}
import {module: 'env', name: 'invoke_jj', kind: 'function'}
import {module: 'env', name: 'invoke_jji', kind: 'function'}
import {module: 'env', name: 'invoke_vij', kind: 'function'}
import {module: 'env', name: 'invoke_ji', kind: 'function'}
import {module: 'env', name: 'invoke_iiji', kind: 'function'}
import {module: 'env', name: 'invoke_iijii', kind: 'function'}
import {module: 'env', name: 'invoke_iij', kind: 'function'}
import {module: 'env', name: 'invoke_ij', kind: 'function'}
import {module: 'env', name: 'invoke_viij', kind: 'function'}
import {module: 'env', name: 'invoke_vijj', kind: 'function'}
import {module: 'env', name: 'invoke_j', kind: 'function'}
import {module: 'env', name: '__gxx_personality_v0', kind: 'function'}
import {module: 'env', name: 'memory', kind: 'memory'}
import {module: 'env', name: 'table', kind: 'table'}
export {name: '__wasm_call_ctors', kind: 'function'}
export {name: 'main', kind: 'function'}
export {name: '__errno_location', kind: 'function'}
export {name: 'malloc', kind: 'function'}
export {name: 'free', kind: 'function'}
export {name: 'rust_eh_personality', kind: 'function'}
export {name: 'htonl', kind: 'function'}
export {name: 'htons', kind: 'function'}
export {name: 'ntohs', kind: 'function'}
```

# Quicksilver Notes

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