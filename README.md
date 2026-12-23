# develOS

A community-driven operating system built collaboratively by developers and enthusiasts.

## Requirements

The kernel targets `x86_64-elf`, so you need a cross compiler. It must be GCC 14
or newer, because the build uses `-std=c23`.

macOS:

```
brew install x86_64-elf-gcc x86_64-elf-binutils nasm xorriso wget qemu
```

Debian:

```
sudo apt install build-essential gcc-x86-64-linux-gnu binutils-x86-64-linux-gnu \
                 nasm xorriso wget qemu-utils qemu-system-x86
```

Ubuntu 24.04 ships GCC 13 in `gcc-x86-64-linux-gnu`, which rejects `-std=c23`.
Use the GCC 14 package instead:

```
sudo apt install build-essential gcc-14-x86-64-linux-gnu binutils-x86-64-linux-gnu \
                 nasm xorriso wget qemu-utils qemu-system-x86
```

## Build and run

```
make clean
make fetchDeps
make disk
make
make run
```

On Linux, point `make` at the cross compiler:

```
make CC=x86_64-linux-gnu-gcc LD=x86_64-linux-gnu-ld       # Debian
make CC=x86_64-linux-gnu-gcc-14 LD=x86_64-linux-gnu-ld    # Ubuntu 24.04
```

`make clean` matters on a fresh clone. `build/` is committed, so make otherwise
finds the kernel up to date and compiles nothing. `make fetchDeps` only needs
running once. `make run` reads `dsk/disk.img`, so do not skip `make disk`.

You should get the Limine menu, then `develOS` in white on black.
