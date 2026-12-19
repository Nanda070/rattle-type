# rattle-type

A typing-speed trainer for the terminal, written in [Rattle](https://github.com/anthropics/rattle) (Rust dialect, no proofs).

## Features

- shows 5 phrases one after another;
- counts mistakes by Levenshtein distance: a skipped letter is one mistake, not the whole rest of the line;
- shows accuracy, time and speed in words per minute (a word is 5 correct characters);
- prints the average speed at the end. `q` quits.

Example:

```text
[1/5] a rattlesnake shakes its tail when you get too close
> a rattlesnake shakes its tail when you get too close
mistakes: 0, accuracy: 100.0%, speed: 42 wpm, time: 14.9 s
```

## Run on Windows (with rustc)

Rattle itself only supports x86-64 Linux. The code is close enough to Rust that plain `rustc` (1.85 or newer) builds it once the `#![dialect(Rust)]` line is removed. In PowerShell, from the repository root:

```powershell
New-Item -ItemType Directory -Force build | Out-Null; Get-Content -Encoding UTF8 src/main.rt | Where-Object { $_ -ne '#![dialect(Rust)]' } | Set-Content -Encoding UTF8 build/main.rs; rustc --edition 2024 -O build/main.rs -o build/rattle-type.exe; if ($?) { ./build/rattle-type.exe }
```

## Run on Linux (with rustc)

```bash
mkdir -p build && grep -v '^#!\[dialect(Rust)\]' src/main.rt > build/main.rs && rustc --edition 2024 -O build/main.rs -o build/rattle-type && build/rattle-type
```

## Tests

```bash
mkdir -p build && grep -v '^#!\[dialect(Rust)\]' src/main.rt > build/main.rs && rustc --edition 2024 --test build/main.rs -o build/tests && build/tests
```

## Build with Rattle

**The program has not been checked with this build yet.** You need x86-64 Linux and the compiler built from the Rattle repository (`./bootstrap.sh`, several hours). Copy `src/main.rt` into the `rattle/` folder as `rattle_type.rt` and run from there:

```bash
bazel build --output_groups=code //library/{core,os,access,heap,global,alloc,std}
build/rattle build --unproved --crate-name rattle_type --output build/rattle_type \
    --library-crates core,os,access,heap,global,alloc,std \
    $(for c in core os access heap global alloc std; do echo $c=bazel-bin/library/$c/$c.rti; done) \
    rattle_type=rattle_type.rt,core,std
build/rattle_type
```
