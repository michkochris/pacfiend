# pacfiend

**Clean-room GNU GPLv3 Arch Linux package manager and root-capable package builder.**  
Pure C89 static `musl` core · Optional C++20 FFI layer · Standalone binary & `omnivault` applet

---

## Project Status & Name Reservation

This repository establishes the `pacfiend` project namespace, architectural specification, and development roadmap ahead of the initial source drop.

`pacfiend` is an active systems engineering project, not a parked name. It continues a direct lineage of clean-room C89 package management utilities already built and maintained by the author:

* **`busybox_apt`** (C89, GPLv2) — Native BusyBox APT package manager applet.
* **`busybox_pacman`** (C89, GPLv2) — Native BusyBox Pacman package manager applet.
* **`runepkg`** (C89 / C++20 FFI, GPLv3) — Bare-metal Debian-ecosystem tooling and rescue package manager.
* **`util_dvf`** (C89, GPLv3) — Clean-room RPM/Fedora package tooling, initiated after `busybox_dnf` proved impractical under BusyBox's constraints.
* **`arch-utils`** & **`omnivault`** (C89 / C++20 FFI, GPLv3) — Zero-dependency archive utilities and unified multi-call userland.

`pacfiend` is the clean-room GPLv3 successor to `busybox_pacman`, rebuilt without GPLv2-only licensing limits or BusyBox's feature-stripping constraints.

---

## Purpose & Design Ethos

Standard Arch tooling enforces policy guardrails—most notably `makepkg` refusing to run as `root` (UID 0)—that get in the way of bare-metal recovery, chroot construction, containerless builds, and custom Linux From Scratch (LFS/CLFS) workflows.

`pacfiend` is built on three principles:

1. **Freedom from Policy Lockouts:** Packages can be built, packed, and installed as `root` or unprivileged users without artificial refusals. The operator controls the machine.
2. **Clean-Room GPLv3:** Written from scratch under the GNU General Public License v3 to guarantee source freedom and prevent hardware/corporate lock-in (Tivoization).
3. **Zero Feature Compromise:** Designed for full Arch package ecosystem compatibility (`.pkg.tar.zst` / `.pkg.tar.xz` / `.pkg.tar.gz`, ALPM database layout, and package creation) without stripping extended capabilities to chase minimal binary size.

---

## Architecture

### 1. Flat Source Layout & Zero-Collision C89 Core
All low-level source files live flat inside `pacfiend/` with zero `src/` directory nesting:

* **Strict C89 Compliance:** Compiled against `-std=c89 -Wall -Wextra -Wpedantic` with zero external runtime dependencies.
* **Namespace Isolation:** Every non-static symbol is prefixed with `pacfiend_`; all internal helpers are declared `static`.
* **Decoupled Engine / Entry Split:** Core logic resides in `pacfiend_*.c` engine units with a thin `pacfiend_main.c` wrapper, allowing the exact same source files to compile as a standalone binary or link cleanly into the `omnivault` multi-call monolith.

### 2. C++20 FFI Extension Layer & ABI Isolation
High-level tooling (advanced dependency graph resolution, repository orchestration, and build automation) is implemented in a clean C++20 FFI tier across a strict `extern "C"` boundary:

* **Static Rescue Target (`STATIC=1`):** Compiles the pure C89 core against static `musl` (`musl-gcc -static`), keeping the rescue binary completely isolated from host `glibc` and `libstdc++` ABI dependencies.
* **Full Host Target (`all`):** Pairs the C89 core with the C++20 FFI tier (`-std=c++20 -fno-exceptions -fno-rtti`) under Clang/LLD.

---

## Optimization & Build Pipeline

`pacfiend` follows the same dual-toolchain verification and aggressive optimization pipeline used across `omnivault`:

* **Verification:** Clean builds required under both `musl-gcc` (strict pedantic C89, static linking) and `clang` / `clang++` (`lld`).
* **Link-Time Optimization:** Cross-language Clang ThinLTO and Full LTO across the C89 / C++20 `extern "C"` boundary.
* **Codegen Hardening & Tuning:** `-fno-exceptions`, `-fno-rtti`, `-fno-semantic-interposition`, and `-fvectorize`.
* **Profile-Guided & Post-Link Passes:** Planned PGO (Profile-Guided Optimization) and LLVM BOLT passes once the core package-parsing and database benchmark corpus is frozen.

---

## Development Roadmap

* **Phase 1 — Flat C89 Skeleton & Archive Layer**
  * Establish flat `pacfiend/` layout, `Makefile` (`all` and `STATIC=1`), and `export_to_omnivault.sh` with Git dirty-tree guard.
  * Integrate clean-room archive/compression handling (`arch-utils` / embedded C89 codecs) for `.pkg.tar.*` inspection and extraction.
* **Phase 2 — ALPM Database & Root-Capable Operations**
  * Implement local database parsing/updates, file installation, conflict checks, and removal in pure C89.
  * Implement root-capable package creation (`makepkg`-style build/pack workflow without UID 0 blocks).
* **Phase 3 — C++20 FFI Layer & Sync Engine**
  * Add C++20 FFI modules for sync database queries, dependency resolution, and remote mirror fetching.
* **Phase 4 — `omnivault` Integration & Optimization**
  * Wire `omnivault_pacfiend_main(int argc, char **argv)` into the `omnivault` applet dispatch table.
  * Run ThinLTO/Full LTO, PGO, and static `musl` QEMU rescue verification.

---

## License

Copyright (C) 2026 Christopher Michko

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version**.

See the [LICENSE](LICENSE) file for the full text.
