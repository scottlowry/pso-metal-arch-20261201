# Newcomer glossary

This page defines the terms used in the [README approach](../README.md#the-approach-as-measured),
[`docs/STATUS.md`](STATUS.md), and the build receipts. It is a map to the mechanisms, not a
replacement for their detailed evidence.

## ABIs and layout

### ILP32 probe

The `arm64_32` parse target reproduces the era data model: integers, longs, and pointers are
32 bits for this measurement. Its target is
`arm64_32-apple-watchos7.0`; it is **parse-only and cannot link on macOS**. A passing parse
therefore says that the source can be compiled in that probe regime, not that a program runs.
See [the two targets](../build/README.md#the-two-targets-do-not-conflate) and the
[build-system explanation](p1-buildsystem.md#4-parse-target-vs-link-target).

### LP64 runtime

The native Apple-silicon runtime target is LP64: longs and pointers are 64 bits. The boot and
runtime slices link as `arm64-apple-macos12.0` objects. LP64 can change struct offsets and
pointer-bearing layouts, so the ILP32 pass set is not a substitute for LP64 evidence. Parse
success still does not prove runtime correctness; linking and executing the relevant slice are
separate gates. See [the two targets](../build/README.md#the-two-targets-do-not-conflate).

### Layout assert

A `LAYOUT_ASSERT` checks a type size or field offset at compile time. These assertions are the
first line of defence against silently changing the era layout. Under LP64, a failure does not
automatically mean that a wire or file format changed: some RAM-only runtime objects have
different host pointers or padding. Each exception therefore needs an explicit verdict.

### Layout waiver

A waiver is a generated, narrowly scoped exception that neutralizes selected layout asserts for
types classified `RUNTIME-WAIVE`. [`build/gen_waivers.py`](../build/gen_waivers.py) reads
[`data/assert-verdicts.tsv`](../data/assert-verdicts.tsv) and generates
[`build/waivers/pso_assert_waivers.h`](../build/waivers/pso_assert_waivers.h). Unknown assert
names fail compilation, conflicting verdicts stay fail-closed, and a waiver never proves that a
layout is runtime-correct by itself. Read the [waiver safety contract](p1-buildsystem.md#3-fail-closed-assert-waivers).

### FORMAT-KEEP

`FORMAT-KEEP` marks types whose bytes cross a save, network-packet, disc-image, or other
external-format boundary. Their sizes and offsets must remain byte-honest; the generator gives
this classification absolute precedence and the format-root deny list prevents those roots
from being waived. Host-only layout convenience cannot override this rule. The generator
documents the guard in [`build/gen_waivers.py`](../build/gen_waivers.py), and the save and
network inventories are recorded in [`p1-format-saves.md`](p1-format-saves.md) and
[`p1-format-net-disc.md`](p1-format-net-disc.md).

## Source and change control

### Pinned decomp input / era pin

The game decompilation is a separate, read-only source tree consumed at a specific Git commit,
also called the era pin. In this repository it is represented by the `external/pso-decomp`
gitlink. Generators and parse receipts cite that commit so source drift cannot silently change
what a gate measured. See [Building](../README.md#building).

### Waiver header pin

The **header pin** is the SHA-256 recorded in
[`host/bringup/waiver-header.sha256`](../host/bringup/waiver-header.sha256) for the generated
`pso_assert_waivers.h`. Build and link guards compare the generated header with this authority;
an unexpected mismatch stops the build so stale or unreviewed waivers cannot certify a new tree.
This is distinct from the decomp era pin. Changing the waiver header requires regenerating it,
re-pinning its hash deliberately, and rerunning every downstream verification guard, as required
by [`AGENTS.md`](../AGENTS.md).

### Verbatim slice

A verbatim slice is an era function or body extracted from the pinned decomp by a guarded
generator rather than reimplemented by hand. Anchors check that the expected source is still
present; host code supplies preludes and platform seams. Generated slice files under
`host/*/gen/` must not be edited manually. See [`CONTRIBUTORS.md`](../CONTRIBUTORS.md#the-rules-that-make-a-contribution-landable)
and [`AGENTS.md`](../AGENTS.md#2-the-hard-boundaries-do-not-cross-ask-a-human-first).

## Verification

### Fail-loud guard

A fail-loud guard stops with a non-zero result or a hard compile error when an anchor, hash,
input shape, generated file, or required fixture does not match. It must not turn that mismatch
into a successful skip. For a new guard, reviewers expect a planted bad input or negative
canary demonstrating that the check can actually reject bad state. See
[`AGENTS.md` §1](../AGENTS.md#1-ground-truth-always) and
[`CONTRIBUTORS.md`](../CONTRIBUTORS.md#the-rules-that-make-a-contribution-landable).

### Receipt

A receipt is a dated document recording a command, the source pin, the observed result, and the
limits of that evidence. Counts from different targets or commits are not interchangeable. In
particular, a parse count, a linked-binary result, and an executed test suite answer different
questions. Start with [`docs/STATUS.md`](STATUS.md), then follow its citation for the specific
[`p2-*.md`](.) or [`p3-*.md`](.) receipt.
