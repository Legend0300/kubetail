---
title: Build the Windows binaries without Control Flow Guard
date: 2026-12-17
scope: repo
status: Accepted
---

# Build the Windows binaries without Control Flow Guard

## Context

[#2396](https://github.com/kubetail-org/kubetail/issues/2396) measured the MSI's two programs, the
host and the Local Server, on amd64 and arm64
([record](../security/2026-12-17-exploit-mitigations-of-the-windows-binaries.md)). Each has ASLR
with a 64-bit range and DEP. None has Control Flow Guard (`GUARD_CF`).

CFG has Windows check the target of each indirect call against a table the compiler writes, so a
corrupted function pointer cannot send the program into the middle of its code. It guards only
the code that was compiled with it.

The Local Server is Go, and Go's compiler has no CFG
([golang/go#41421](https://github.com/golang/go/issues/41421), open). The host is Rust on the stable
toolchain `src-tauri/rust-toolchain.toml` pins. Stable rustc's `-C control-flow-guard` instruments
the crates it compiles, but the standard library ships prebuilt without CFG, and rebuilding it with
CFG takes `-Z build-std`, which only a nightly toolchain accepts.

## Decision

Both programs are built without CFG. `scripts/check-windows-hardening.sh` does not check
`GUARD_CF`, and SUPPLY-43 in [supply-chain.md](../security-model/supply-chain.md) records it as
**By decision**.

## Alternatives considered

**`-C control-flow-guard` on stable, for the host alone.** It would guard the indirect calls of our
own crates and their dependencies, but not the standard library's, and the header's `GUARD_CF`
would claim the whole binary. The check would then pin a flag that overstates what it guards.

**A nightly toolchain with `-Z build-std`, for the host.** It would guard the standard library
too, but every release would ride an unstable compiler and an unstable cargo feature, against the
pin in `rust-toolchain.toml`.

**CFG for the Local Server.** No Go toolchain offers it.

## Consequences

A corrupted function pointer in either program is not stopped by CFG; ASLR and DEP still apply,
and the check pins them. Turning CFG on later is a build-flag change plus one line in the check,
with nothing in either program to undo. The check does not notice CFG being turned on, so whoever
turns it on adds it to the check.

## Revisit when

Stable Rust ships a CFG-instrumented standard library for the Windows targets, or stabilizes
`build-std`: then build the host with CFG and pin `GUARD_CF` for it. Or Go gains CFG
(golang/go#41421 closes): then do the same for the Local Server.
