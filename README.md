# pacfiend

**High-grade clean-room GNU GPLv3 Arch Linux package manager and root-capable `crackpkg` package builder.**  
Pure ANSI C89 static `musl` core · Isolated Layer 0 `arch-utils` foundation · Optional C++20 FFI layer · Standalone binaries & `omnivault` integration

---

## Project Overview

`pacfiend` is a clean-room GNU GPLv3 Arch Linux package management suite paired with **`crackpkg`**, its root-capable package builder. Built atop an isolated Layer 0 `arch-utils` foundation (zero external compression or crypto dependencies), `pacfiend` and `crackpkg` compile cleanly into `_install/bin/` with zero symlinks.

`pacfiend` is part of a unified lineage of clean-room C89 systems software built and maintained by the author:

* **`busybox_apt`** (C89, GPLv2) — Native BusyBox APT package manager applet.
* **`busybox_pacman`** (C89, GPLv2) — Native BusyBox Pacman package manager applet.
* **`runepkg`** (C89 / C++20 FFI, GPLv3) — Bare-metal Debian-ecosystem tooling and rescue package manager.
* **`util_dvf`** (C89, GPLv3) — Clean-room RPM/Fedora package tooling.
* **`arch-utils`** & **`omnivault`** (C89 / C++20 FFI, GPLv3) — Zero-dependency Layer 0 foundation and unified multi-call userland.
* **`echelon`** (C89 / C++20, GPLv3) — Sovereign `/init` PID 1 supervisor with DAG scheduling and fault-tolerant A/B SHM recovery.
* **`ccc`** (C89 / C++20 FFI, GPLv3) — Clean C89 Compiler Collection (`ccc_c`, `ccc_cc`, `ccc_gcj`) built on Layer 0 `arch-utils`.

`pacfiend` is the clean-room GPLv3 successor to `busybox_pacman`, engineered without GPLv2-only licensing limits or BusyBox's feature-stripping constraints.

---

## Purpose & Design Ethos

Standard Arch tooling enforces policy guardrails—most notably `makepkg` refusing to run as `root` (UID 0)—that get in the way of bare-metal recovery, chroot construction, containerless builds, and custom Linux From Scratch (LFS/CLFS) workflows.

`pacfiend` & `crackpkg` are built on three principles:

1. **Freedom from Policy Lockouts (`crackpkg`):** Packages can be built, packed, and installed as `root` or unprivileged users without artificial UID 0 refusals. The operator controls the machine.
2. **Clean-Room GPLv3:** Written from scratch under the GNU General Public License v3 with zero external compression dependencies (`zlib`, `liblzma`, `libzstd` are never linked—all codecs come from clean-room Layer 0 `arch-utils`).
3. **Zero Feature Compromise:** Designed for full Arch/ALPM package ecosystem compatibility (`.pkg.tar.zst` / `.pkg.tar.xz` / `.pkg.tar.gz`, ALPM database layout, FSM transaction safety, and native package creation).

---

## Architecture

### 1. Flat Source Layout & Isolated Layer 0 Core
All `pacfiend` and `crackpkg` modules live flat inside `pacfiend/` with isolated Layer 0 `arch-utils` primitives staged cleanly under `pacfiend/layer0/`:

* **Package Manager Core (`pacfiend_*`):** `pacfiend_cli.c`, `pacfiend_config.c`, `pacfiend_db.c`, `pacfiend_fsm.c` — strict ANSI C89 CLI, configuration, ALPM database engine, and fail-closed transaction FSM.
* **Root-Capable Builder (`crackpkg_*`):** `crackpkg_cli.c`, `crackpkg_builder.c`, `crackpkg_pack.c` — root-capable package build and archive packing pipeline.
* **Isolated Layer 0 (`layer0/`):** Pure ANSI C89 codecs (DEFLATE/gzip, XZ, ZSTD), TAR/CPIO, TLS 1.3 / PQC, HTTP/1.1/2/3, resolver, and defensive security primitives from `arch-utils`.

### 2. C++20 FFI Extension Tier & ABI Isolation
High-level tooling (advanced dependency graph resolution, repository orchestration, and build automation) connects cleanly across a strict `extern "C"` boundary:

* **Static Rescue Target (`STATIC=1`):** Compiles the pure C89 core against static `musl` (`musl-gcc -static`), keeping rescue binaries completely isolated from host `glibc` and `libstdc++` ABI dependencies.
* **Full Host Target (`all`):** Builds `pacfiend` and `crackpkg` cleanly under GCC or Clang with full LTO/ThinLTO optimization.

---

## Quick Build

```bash
cd pacfiend
make clean-all
make all          # Builds _install/bin/pacfiend and _install/bin/crackpkg (zero symlinks)
make STATIC=1 all # Static musl bare-metal rescue build
```

---

## Optimization & Build Pipeline

`pacfiend` follows the same dual-toolchain verification and aggressive optimization pipeline used across `omnivault`:

* **Dual-Toolchain Verification:** Clean builds under both `gcc` / `musl-gcc` (strict pedantic C89, static linking) and `clang` / `clang++` (`lld`).
* **Link-Time Optimization:** Cross-language GCC LTO + IPA-PTA and Clang ThinLTO across the C89 / C++20 `extern "C"` boundary.
* **Codegen Hardening & Tuning:** `-fno-exceptions`, `-fno-rtti`, `-fno-semantic-interposition`, and `-fvectorize`.
* **Profile-Guided & Post-Link Passes:** PGO (Profile-Guided Optimization) and LLVM BOLT support aligned with the `omnivault` master pipeline.

---

## Active Roadmap

* **Core C89 Engine & `crackpkg`:** Flat `pacfiend/` layout, isolated `layer0/` `arch-utils` integration, `Makefile.pacfiend`, ALPM database/FSM core, and root-capable `crackpkg` builder (`_install/bin/pacfiend`, `_install/bin/crackpkg`).
* **Sync & Resolver Expansion:** Expanded ALPM sync database queries, multi-mirror downloading over Layer 0 `utility_net` / TLS 1.3, and C++20 FFI graph orchestration.
* **Verification & Tuning:** Static `musl` QEMU rescue verification, ThinLTO/Full LTO, PGO, and BOLT optimization passes.

---

## License

Copyright (C) 2026 Christopher Michko

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version**.

See the [LICENSE](LICENSE) file for the full text.
