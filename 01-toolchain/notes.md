# hello-shared — notes

## Toolchain
Bootlin `aarch64--glibc--stable-2026.08-1` (GCC 15.3.0), prefix `aarch64-linux-`.
Its `bin/` directory is added to PATH, and the prefix is selected with `CROSS_COMPILE`.
The Makefile uses `$(CROSS_COMPILE)gcc`, so no host gcc is hardcoded.

## Build command
    export PATH=$PWD/aarch64--glibc--stable-2026.08-1/bin:$PATH
    export CROSS_COMPILE=aarch64-linux-
    make clean && make

## Runtime loader choice: $ORIGIN rpath
`hello` is linked with `-Wl,-rpath,'$ORIGIN'`. readelf shows `RPATH [$ORIGIN]`.
At runtime the dynamic loader replaces `$ORIGIN` with the directory that contains
the executable, so `libmessage.so` is found when both files are in the same folder.
No absolute host path is stored, and no LD_LIBRARY_PATH is needed.

Build time and run time are separate steps:
- Build time: `-L. -lmessage` lets the linker find the library and records `NEEDED libmessage.so`.
- Run time: `RPATH [$ORIGIN]` tells the loader where to look for it.

## Linkage findings (readelf)
- `hello` has `NEEDED libmessage.so` and `NEEDED libc.so.6`.
- `print_message` is `UND` (undefined) in `hello` and defined in `libmessage.so` (section 11).
- `libmessage.so` needs `libc.so.6`. The output routine is `puts@GLIBC_2.17`:
  GCC replaced `printf("...\n")` with `puts()` because there are no format arguments.

## Questions
**Which option produces position-independent code, and why?**
`-fPIC`. A shared library can be loaded at a different address in every process,
so its code must not depend on fixed absolute addresses.

**Why does compiling on my PC not mean it runs on my PC?**
The cross-compiler produces AArch64 machine code and links it against the target's
C library and loader (`/lib/ld-linux-aarch64.so.1`). My x86_64 CPU cannot execute
ARM64 instructions, so `./hello` on the PC fails with "Exec format error".

## Problems solved
- `make: Nothing to be done for 'all'` after switching toolchain: make only compares
  file timestamps, not the compiler, so I ran `make clean` before building.
- The Bootlin prefix is `aarch64-linux-`, not `aarch64-linux-gnu-`; set via CROSS_COMPILE.
- The Bootlin linker writes `RPATH` (not `RUNPATH`); both work for this use case.

## Optional hardware run
Target: STM32MP257F-DK (Cortex-A35, aarch64), OpenSTLinux, root filesystem over NFS.
`hello` and `libmessage.so` were copied into the same directory (`/home/hello-shared`)
and run there. The loader found the library via `RPATH [$ORIGIN]`, with no LD_LIBRARY_PATH.
Output is in `target.log`:

    $ ./hello
    Hello from a shared library!
