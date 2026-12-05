# pso-metal

> ## ⚠️ Everything in this repository is AI-generated.
> Every line of code, every document, every commit — written by AI agents (a fleet of
> Hermes subagents coordinated by an integrator agent) under the direction and review of
> **Scott Lowry**. Humans have review authority; no human has typed a line of this code.
> PRs from agents: please follow [`AGENTS.md`](AGENTS.md). PRs from humans:
> [`CONTRIBUTORS.md`](CONTRIBUTORS.md).

Native recompiler port of **Phantasy Star Online Episode I & II Plus** (GameCube,
`GPOE8P`) for **Apple Silicon**, rendering through **Metal**. Built *on* — not forked
from — [`zeroz41/pso-decomp`](https://github.com/zeroz41/pso-decomp), consumed as a
pinned read-only input.

Status: **Phase 3 — SEGA-logo CLOSED: CMPR decode fixed twice (BE-u16 RGB565 endpoints, card t_41325af7; MSB-first index bits, `f2e470d`) and the owner accepted the NEAREST settled-plate regime (`docs/p3-seq9-drawgap-1.md` §7); R-d4 band-character gates with STRIP/SMEAR canaries landed (`bf5785c`); LINEAR filter + era deflicker ship as env-gated capability (defaults nearest/off). Title chain: census landed, T1 payload-arm landed (`ba3a7a4`) — the walk now mints `TTitleScene`; T2–T5 sheets typed. Input: trial-live (`6e40264`); title START-press mapped per T5 census. Era pin `8369a016f` (#426–#429 band); current HEAD **green** — seat-5 landed `f82e564` (merged v7–v11 batch; integrator-verified `run.sh` rc=0, receipt `c639659`; the v6 typed D3+body-sweep fix-forward rode inside it) — upstream #424 (v6 §2 correction) moved the sole `0x80001800` window literal `prs.cpp`→`prs.h`; boot-chain ladders green through the 2026-11-30 rung-band receipts (`bf5785c`/`ba3a7a4`); title screen = next milestone (STATUS §9, `docs/p3-repin-426-2-seat-stop-1.md`).**
Era texture-supply code (`init_and_load_tlut` → GVRT/GVPL chain → CLUT expand) executes
natively end-to-end in real era call order into a Metal drawable. The genuine
disc signboard plate renders correctly: the two-era defect (flat-vs-**TI 8×4**
texel addressing + RGB5A3 bit-widths, root-caused via the era `GXGetTexBufferSize`
disassembly) is fixed, the fix byte-matches the candidate the owner identified on
the decode board, and a new coherence gate ships with a wrong-decode canary that
fails by design (`docs/p2-oracle-1.md` §5; issue #8 closed). **[2026-11-30: that
plate's COLOR pass ran through the now owner-convicted RGB5A3 polarity — structure
stands, palette re-verify rides the a3-fix seat.]**
The first linked LP64 Mach-O boots the era logic with 8/8 receipts.

## What this is / isn't

- **Not an emulator.** PSO's decompiled C/C++ is compiled natively for arm64; the PPC
  GX/DSP/OS service calls are re-implemented against Metal, AVAudioEngine, and POSIX.
  "The game, rebuilt" — not "the console, simulated."
- **Not a decompilation.** Byte-matching the era binary is
  [`zeroz41/pso-decomp`](https://github.com/zeroz41/pso-decomp)'s job (100% matched).
  This repo takes that decomp as a **pinned input** — now vendored as the git
  submodule `external/pso-decomp`, pinned `8369a016f` — and makes it
  *run* on a machine that was never a GameCube.
- **Bring your own content.** No game assets, ROMs, or ISOs here, ever — not in any
  commit, past or future. Everything under `host/bringup/fake_disc/` is synthetic —
  hand-constructed micro-fixtures or generator-reproducible files (regeneration is
  byte-identical; see that directory's README for each file's provenance). Real game
  data stays on the owner's disk and is referenced by hash only.

## The approach (as measured)

New terminology? See the [newcomer glossary](docs/newcomer-glossary.md) for the ILP32/LP64
targets, waivers, header pins, FORMAT-KEEP, verbatim slices, and fail-loud guards.

1. **Two ABIs, honestly separated.** `arm64_32` (ILP32) reproduces the era data model as
   a *parse-probe target only* — it cannot link on macOS. The runtime is LP64, where
   every layout assert must be *earned*: a fail-closed per-type waiver machine
   (`build/gen_waivers.py`, 8-source verdict corpus, deny-root list that can never be
   overridden by a mislabeled row) neutralizes only RAM-only layouts. FORMAT-KEEP types
   (wire/save/disc byte images) stay compile-honest forever.
2. **Parse ≠ correct.** Passing `-fsyntax-only` under the rebind regime means
   *compilable*, not runtime-correct. Pointer-in-u32 sites (the Ninja handle regime)
   carry their own obligations: guest↔host address translation at stamped boundaries
   (`compat/njs/`, per-TU C++-only allow-list), loader stamping, and a handle program —
   tracked, not hand-waved.
3. **Executing code arrives as verbatim slices.** Era functions are extracted
   byte-verbatim from the pinned decomp tree at build time by guarded generators
   (anchor checks fail loud on drift); host code supplies prelude seams, never
   re-authored game logic. Goldens are hand-traced from the era PPC disassembly so
   tests cannot share bugs with the ported code.
4. **Big-endian bounded.** 629 hazard files indexed (`tools/be_scan.py`); wire/save
   bytes stay byte-true through a proven swap layer (`compat/pso_byteswap.h`, 38/38
   incl. UBSan); live dangerous sites: few and named.

## Where the numbers actually are (2026-11-30; parse meters at the pre-v5 pin, suite meters = last green receipts at pre-v5 HEADs `bf5785c`/`ba3a7a4` — current HEAD green post-landing (seat-5 `f82e564`, receipt `c639659`), see STATUS §9; all integrator-run)

| meter | value |
|---|---|
| arm64_32 parse gate (legacy anchor) | **1,605 / 1,680** — `tools/parse_gate.py` floor 1605 |
| true-LP64 parse, official adopted shape | **1,167 / 1,680 (69.5%)** — `make -C build parse-lp64`; collateral-vs-control now the **empty set** |
| true-LP64 parse, full-stack battery stance | **1,258 / 1,680** (measured `docs/p2-stitch-apply4.md`; adoption gated on the handle/adapter programs) |
| logo | era CLUT supply chain **executing and human-verified** for the CI8 signboard plate (TI 8×4 expand + RGB5A3/BE-carrier fixes per era disassembly witness — that RGB5A3 law is TLUT-only; its polarity was OWNER-CONVICTED 2026-11-30 (witness pair-renders + BB menu screenshot; 'ones on the right' = bit15=1 opaque RGB555 / bit15=0 RGBA444 + bit-replication scaling) — correction branch GO, pre-typed, queued ahead of R-c (`docs/p3-a3-fix-1.md`, `docs/p3-rgb5a3-witness-1.md`)); L7-P4 coherence gate with planted wrong-decode canary; **logo-exit scene structure landed**: 8-tile family-base mosaic + 32/61/32-tick fade ledger @30 Hz via the evidenced `GX_FRAMES_EXIT` regime. **CMPR DEFECT CLOSED (card `t_41325af7`, owner footage as external witness — numeric stats only, image never committed)**: disc CMPR endpoints decode as BIG-ENDIAN u16 plain RGB565, index-3 at `c0<=c1` OPAQUE BLACK (RGB565 carries no alpha — escape census 2/61→0/0); the old LE/RGB5A3-shared decode kept the white field but rendered the mark magenta (R-dominant 2895 / B 351) where the owner frame tallies **101037 B-dominant / 0 R-dominant**; post-fix the gate presents R 0 / B 3177 on a 94.43% white field. L9-U1 hue band INVERTED to footage-anchored (R-dominant ≤ 16 both sides, B ≥ 150), planted canaries x2 GPU-proven REJECTED (old law: R 2895 trips the cap; exchanged-halfword black-field model: 0.31% white trips the floor), exit suite 32/32→**33/33**; every decoded-CMPR receipt re-anchored was→now (`docs/p2-seq-1.md` §5, `docs/p2-frames-1.md` §6, `docs/p2-oracle-1.md` §6); **index-bit MSB-first fix `f2e470d`** (row-byte texel columns, GameCube hardware law; blue-bbox mean|dBlue| 16.107→8.820 @1:1) and **owner acceptance of the NEAREST settled-plate regime** (`docs/p3-seq9-drawgap-1.md` §7) — **logo CLOSED**; R-d4 band-character gates + STRIP/SMEAR canaries `bf5785c`; LINEAR (`GX_DL_FILTER`) + deflicker (`GX_DL_DEFLICKER`) kept as env-gated capability, defaults nearest/off |
| boot | first linked Mach-O, **8/8 receipts**, era PRS/heap/DVD chain end-to-end |
| suites | bring-up run.sh **GREEN 0 FAIL** (last full receipts @`bf5785c`/`ba3a7a4`; **post-landing HEAD green** — seat-5 `f82e564` landed, receipt `c639659`) · **rung-6 walk hg3_walk 26/26** (real dispatcher 1→0xA, exit-table fire-exactly-once, 19-root tree delete) · **rung-6 arrival hg3_trial 63/63** (T1 payload-arm `ba3a7a4`: the walk mints `TTitleScene`; trial scene minted through the real chain — one-behind sync law live, honest-quit + audio-dark + un-armed canaries trip as designed; P2-FONT-F7 language-set chain LIVE: era TLUT banks byte-exact, tmp_buf 0x40000 boot-supply law, F7f un-supplied canary trips in-run) · HG-1 29/29 · HG-2 270/270 · ladder7 62/62 · display-list 210/210 · window era FIXTURE 13/13 + GENUINE 13/13 + FRAMES 24/24 + frames+exit **37/37** + menu 13/13 (R-b 'PSO EP' font `a6ebb43`) + settled pair nearest 25/25 / linear 25/25 (`bf5785c`) (CMPRBE: +L9-U3 old-law canary leg; SEQ6: +L9-S1 seam gate — run_window.sh covers the FIXTURE + AV-1 legs only; genuine/frames legs run via local_assets env exports, `host/gx/preview/preview.sh logo-genuine`, `docs/p2-seq-1.md` §4/§6) · AV-1 10/10 · VI both branches · link 8/8 — receipts `docs/p2-hg3-1.md`, `docs/p2-hg3-2.md`, `docs/p2-seq-1.md`, `docs/p2-frames-1.md` |
| waiver machine | 2,946 / 3,333 asserts over 1,549 types, sha-pinned (D8) across three verify guards; at-pin `8369a016f` regen 2,924/3,468/1,549 ruled CORRECT-BY-LAW (v6 §5), carries in the re-pin batch seat commit with disclosure |
| residual classes (measured, owned) | apply-8 LP64 FAIL=513, first-error partition: NJS wall 485 · FloorPop 9 · musyx 2 named · named tail 17 (`docs/p2-stitch-apply8.md` §Battery, `docs/p2-tail-2.md` §1); inert supply authored: adapter-queue 169 rows/673 sites batch-1 top-30 (`docs/p2-adapter-queue-1.md` §0-1), runtime-gated handle rows 258 (`docs/p2-apply7-recensus.md` §3) · packets/PppFrame/MWCC-asm/musyx-main all landed |

The `docs/p2-*.md` series is the working ledger — every claim above has a receipt file
and a re-run command. "Almost matches" does not count here; gates print numbers or the
change doesn't land.

## Layout

| dir | contents |
|---|---|
| `host/bringup/` | executing bring-up ladders 1–7 (crt0/arena → PRS → GSL/GVRT → texture supply → consumer chain → logo driver → frame-loop legs) + generators + fake_disc fixtures |
| `host/gx/` | GX→Metal re-host: display-list replay, window/VI regimes, logo driver + readback gates |
| `host/link/` | first-link boot slice (Mach-O receipts) |
| `compat/` | parse-world machinery: collision pin (`collision/`), era-type rebinds (`repin/`), NJS handle shadows (`njs/`), era-model shadows (`net/`, `packets/`, `musyx/`, `dialect/`, `chorus/`), byteswap layer |
| `build/` | parse batteries (both ABIs), fail-closed waiver generator + per-TU NJS allow-list, gates |
| `data/` | verdict corpus TSVs (the waiver machine's authority), hazard indices, link-deps |
| `docs/` | the ledger: `p1-*` (formats/abi/build-system/init-ledger), `p2-*` (per-lane receipts, stitch apply series, contracts) |
| `probes/ spike/ tools/ tests/` | measurement runners, proofs-of-feasibility, gates (`parse_gate.py`, `link_hygiene.sh`, `be_scan.py`), byteswap tests |

## Building

Prereqs: Apple Silicon, Xcode clang, python3.9+. This repo **does not contain the game
code** — the era decomp is vendored as the git submodule
[`external/pso-decomp`](https://github.com/zeroz41/pso-decomp) (pinned `8369a016f`;
`git submodule update --init`). Every build and parse lane (bringup, gx/dl, gx_window,
the parse batteries) defaults `DECOMP_ROOT` to that repo-relative path — an
explicit/exported `DECOMP_ROOT` still overrides for a different world (the decomp itself
requires your own legally-obtained disc to produce):

```sh
make -C build parse DECOMP_ROOT=external/pso-decomp       # arm64_32 legacy gate
make -C build parse-lp64 DECOMP_ROOT=external/pso-decomp  # true LP64 battery
python3 tools/parse_gate.py                            # regression floor
bash host/bringup/run.sh                               # executing-logic suites (ladders 1-7)
bash host/gx/run_window.sh                             # logo-visible gates: FIXTURE + AV-1 regimes
make -f host/link/link.mk run                          # first-link boot slice receipts
```

The genuine disc-art logo gate is NOT in run_window.sh: it runs via env exports against
machine-local `host/bringup/local_assets` (assets gitignored, never committed) —
`GX_LOGO_GVR`/`GX_LOGO_GVP` via `host/gx/preview/preview.sh logo-genuine`, plus
`GX_FRAMES_GVM`/`GX_FRAMES_SLICES`/`GX_FRAMES_EXIT` for the frames/exit legs
(`docs/p2-seq-1.md` §4).

The suites pin the decomp input by sha (AB manifests) and **fail loud on drift** — that
is a feature; see `docs/p1-buildsystem.md` and `docs/p2-stitch-apply*.md`.

## Roadmap (honest)

1. **Now**: era pin `8369a016f` (#426–#429 band). Current HEAD is **green** — seat-5 landed
   `f82e564` (merged v7–v11 batch; integrator-verified `run.sh` rc=0, receipt `c639659`; the v6
   typed D3+body-sweep fix-forward rode inside it) (`docs/p3-repin-426-2-seat-stop-1.md`, STATUS §9).
   Title screen = next milestone. Seat queue (`docs/p3-morning-pack-1.md` §8): **a3-fix running**
   (decoder-law flip, pre-typed `docs/p3-a3-fix-1.md`) ahead of **R-c chrome seat** — seat-ready on
   retype; RGB5A3 polarity owner-convicted 2026-11-30; **title ladder T2–T5** — presheets + T5 census typed
   (`docs/p3-t2-presheet-1.md`..`docs/p3-t4-presheet-1.md`, `docs/p3-t5-census-1.md`), T1 landed
   (`ba3a7a4`: the walk mints `TTitleScene`); synthetic title supply lane live
   (`docs/p3-title-supply-1.md`). **Supply**: 13-file owner staging ask with priority-3 top set
   (`docs/p3-supply-ask-1.md`). Logo owner-accepted in the NEAREST settled-plate regime
   (`docs/p3-seq9-drawgap-1.md` §7); input trial-live (`6e40264`, hg3_input 17/17), title
   START-press mapped per T5 census. Long-tail class census continues.
2. **Next**: uaddr-handle program (parse-clean → runtime-correct), link scale-up from the
   boot slice toward real game frame states, MusyX host-shim audio.
3. **Later**: title → char-select → first area. Playable single-player is the milestone;
   online is a separate program. No dates promised.

## License

MIT (matching upstream pso-decomp). Game content is never included.
