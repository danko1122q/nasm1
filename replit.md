# NASM - Netwide Assembler (Trimmed Core)

## Overview

This is a **trimmed-down version of NASM (Netwide Assembler) 3.02rc3**, stripped to contain only the core assembler. All non-essential parts have been removed to make it suitable for porting to a hobby OS.

## What Was Removed

The following non-essential components have been deleted:
- `disasm/` - ndisasm disassembler (separate program, not needed for assembling)
- `doc/` - all documentation source
- `test/` - test suite
- `contrib/` - contributed extras
- `editors/` - editor syntax files (vim, emacs, VSCode)
- `nsis/` - Windows NSIS installer scripts
- `win/` - Windows resource files
- `travis/` - CI configuration
- `Mkfiles/` - platform-specific makefiles (DOS, Windows, OS/2, MSVC, Watcom)

## Core Components Kept

| Directory | Purpose |
|-----------|---------|
| `asm/` | Core assembler (parser, preprocessor, code generator) |
| `common/` | Shared utilities |
| `nasmlib/` | NASM internal library (hash tables, memory, strings, etc.) |
| `include/` | Header files |
| `output/` | Output format backends (ELF, COFF, binary, Mach-O, IEEE, etc.) |
| `x86/` | x86 instruction tables and register definitions |
| `stdlib/` | Portable stdlib replacements |
| `zlib/` | Bundled zlib for compressed output formats |
| `macros/` | Standard macro library |
| `config/` | Build configuration |
| `perllib/` | Perl helper libraries (used for build-time code generation) |
| `misc/` | Build helper tools |
| `autoconf/` | Autoconf macros |

## Build System

NASM uses a standard **autoconf/make** build system.

### Build Steps

```bash
# First time only (if building from git):
sh autogen.sh

# Configure (auto-detects the platform):
sh configure

# Build the nasm binary:
make nasm

# Optional: strip debug symbols
make strip
```

### Workflow

The project has a "Build NASM" console workflow configured that runs:
```
make -j4 nasm && ./nasm --version
```

## Usage

After building, the `nasm` binary is in the project root:

```bash
./nasm -f elf64 hello.asm -o hello.o
./nasm -f bin boot.asm -o boot.bin
./nasm --help
```

## Output Formats Supported

- `bin` - flat binary (useful for bootloaders/hobby OS kernels)
- `elf32`, `elf64` - ELF object files (Linux)
- `coff`, `win32`, `win64` - COFF/PE object files
- `macho32`, `macho64` - Mach-O (macOS)
- `aout` - a.out format
- `as86` - as86 format
- And more via `./nasm -hf`

## Porting Notes

For porting to a hobby OS, the most relevant pieces are:
- `asm/` - the main assembler pipeline
- `output/outbin.c` - flat binary output (for raw OS images)
- `output/outelf.c` - ELF output (if your OS uses ELF)
- `macros/` - standard macros (can be trimmed to just what you need)

## Dependencies

- GCC (C23 or C17 or C11 or C99 compatible)
- GNU Make
- Perl (for regenerating auto-generated source files from `.dat` and `.pl` scripts)
- autoconf/automake (only if modifying `configure.ac`)
