**NOTE WELL:**  This is currently for master branch, and may not be fully published to crates.io yet.

| `wasi_snapshot_preview1`                                                                                                      | state     |
| ----------------------------------------------------------------------------------------------------------------------------- | --------- |
| [`args_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#args_get)                                  | ✅
| [`args_sizes_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#args_sizes_get)                      | ✅
| [`environ_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#environ_get)                            | ✅
| [`environ_sizes_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#environ_sizes_get)                | ✅
| [`clock_res_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#clock_res_get)                        | ✔️ assumes 1ms precision, basic `Date` clocks, no process/thread time clocks.
| [`clock_time_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#clock_time_get)                      | ✔️ assumes 1ms precision, basic `Date` clocks, no process/thread time clocks.
| [`fd_advise`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_advise)                                | ✅
| [`fd_allocate`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_allocate)                            | ✔️ files pre-allocate memory
| [`fd_close`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_close)                                  | ✅
| [`fd_datasync`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_datasync)                            | ✔️ stubs: no filesystem persistence
| [`fd_fdstat_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_fdstat_get)                        | ✅
| [`fd_fdstat_set_flags`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_fdstat_set_flags)            | ✅
| [`fd_fdstat_set_rights`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_fdstat_set_rights)          | ✅
| [`fd_filestat_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_filestat_get)                    | ✅
| [`fd_filestat_set_size`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_filestat_set_size)          | ✅
| [`fd_filestat_set_times`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_filestat_set_times)        | ✅ could maybe use a force-epoch mode for builds?
| [`fd_pread`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_pread)                                  | ✅
| [`fd_prestat_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_prestat_get)                      | ✅
| [`fd_prestat_dir_name`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_prestat_dir_name)            | ✅
| [`fd_pwrite`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_pwrite)                                | ✅
| [`fd_read`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_read)                                    | ✅
| [`fd_readdir`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_readdir)                              | ✅
| [`fd_renumber`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_renumber)                            | ✅
| [`fd_seek`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_seek)                                    | ✅
| [`fd_sync`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_sync)                                    | ✔️ stubs: no filesystem persistence
| [`fd_tell`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_tell)                                    | ✅
| [`fd_write`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#fd_write)                                  | ✅
| [`path_create_directory`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_create_directory)        | ✅
| [`path_filestat_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_filestat_get)                | ✔️ awkward dir impl might not check perms right?
| [`path_filestat_set_times`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_filestat_set_times)    | ✔️ awkward dir impl might not check perms right?
| [`path_link`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_link)                                | ❌ basic syscall
| [`path_open`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_open)                                | ✅
| [`path_readlink`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_readlink)                        | ❌ basic syscall
| [`path_remove_directory`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_remove_directory)        | ✅
| [`path_rename`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_rename)                            | ✅
| [`path_symlink`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_symlink)                          | ❌ basic syscall
| [`path_unlink_file`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#path_unlink_file)                  | ✅
| [`poll_oneoff`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#poll_oneoff)                            | ⚠️ sleep only, no I/O
| [`proc_exit`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#proc_exit)                                | ✅
| [`proc_raise`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#proc_raise)                              | ✅
| [`sched_yield`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#sched_yield)                            | ✅
| [`random_get`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#random_get)                              | ✅
| [`sock_recv`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#sock_recv)                                | ✔️ basic syscall, but no socket implementations
| [`sock_send`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#sock_send)                                | ✔️ basic syscall, but no socket implementations
| [`sock_shutdown`](https://github.com/WebAssembly/WASI/blob/main/phases/snapshot/docs.md#sock_shutdown)                        | ✔️ basic syscall, but no socket implementations

| ?     | Legend    |
| ----- | --------- |
| ✅    | Complete
| ✔️    | Partial but sane
| ⚠️    | Partial and less sane
| ❌    | NYI
