# GF180MCU PDK

GF180MCU is GlobalFoundries' open-sourced 0.18 µm 3.3 V/(5 V)6 V MCU process. It is the PDK we harden Lambda on for the **SSCS Chipathon 2026 shuttle** — a real open-silicon tapeout of the decode-attention datapath (Q·Kᵀ → softmax → P·V, plus KVE, TIU, and the ACU precision gate).

**Read this first:** GF180 is a *proxy*, not the product target. The product target is TSMC 16 nm (N16FFC), under NDA. GF180 exists in our flow to prove the RTL closes through a complete open RTL→GDS signoff on real silicon rules. Do not port GF180 numbers forward as architecture claims — see [Where GF180 Sits](#where-gf180-sits).

Upstream documentation: **https://gf180mcu-pdk.readthedocs.io**

---

# Objectives

- **Provable closure** — a complete, reproducible RTL→GDS flow with DRC/LVS/antenna signoff anyone can re-run
- **Gate-level truth** — every block simulated as a hardened netlist against real GF180 cell models, not just RTL
- **Real macros** — hard SRAM in the KV store, not flip-flop register arrays pretending to be memory
- **Shuttle fit** — the whole design inside a fixed 2935 × 2935 µm die and a 21-pad budget

---

# Where It Fits

```mermaid
flowchart LR
    A[RTL<br/>SystemVerilog] --> B[LibreLane Classic<br/>per-macro]
    B --> C[GDS / LEF / lib / nl.v]
    C --> D[Gate-level cocotb<br/>vs gf180 cells]
    C --> E[LibreLane Chip flow<br/>workshop padring]
    E --> F[Magic DRC + Netgen LVS]
    style B fill:#2d6a9f,color:#fff
```

Before: verified RTL and [[Design Constraints]]. After: a per-macro view set that [[Floorplanning]] and [[Power Planning]] consume at the chip level, and a signoff record for [[Tapeout Checklist]].

---

# Where GF180 Sits

| PDK | Node | Role |
|---|---|---|
| **TSMC N16FFC** | 16 nm FinFET | Product target. NDA; separate private overlay on this same RTL |
| **GF180MCU** | 180 nm | **Near-term shuttle** — Chipathon 2026, real tapeout |
| Sky130 | 130 nm | Flagship dev proof; most block configs were signed off here first |
| ASAP7 | 7 nm FinFET | Research bracket, closest to 16 nm |

One RTL, four hardenings. The GF180 configs in each block were **ported from that block's Sky130 signoff** and re-timed — the Sky130 config is the place to look for the knobs (hold-slack margins, transition/fanout constraints) a block needed to close.

---

# Process at a Glance

| Property | Value | Note |
|---|---|---|
| Node | 0.18 µm, dual-gate | 3.3 V LV / 5 V or 6 V HV |
| Design grid | 0.005 µm | All geometry snaps here |
| Bends allowed | 90° and 45° only | Poly and metal |
| BEOL options | 2LM – 6LM | Our target: **5LM** (Metal1–Metal5) |
| MIM cap | Option A (between M3/M2) or B (TM/TM−1) | Separate PID; digital flow doesn't use it |
| Operating voltage | 1.62 – 5.5 V | Library characterized across the whole range |
| Operating temperature | −40 °C to 125 °C | |

## Metal level options

| Levels | Included | Top-metal rule |
|---|---|---|
| 6LM | M1–M5, MetalTop, Via1–Via5 | MetalTop |
| **5LM** | **M1–M5, Via1–Via4** | **Metal5 must comply with MetalTop rules** |
| 4LM | M1–M4, Via1–Via3 | Metal4 as MetalTop |
| 3LM | M1–M3, Via1–Via2 | Metal3 as MetalTop |
| 2LM | M1–M2, Via1 | Metal2 as MetalTop |

The top metal of whatever stack you pick inherits MetalTop rules — wider minimum widths and spacings than the metals below it. If you route power on Metal5 in a 5LM stack, its rules are *not* the same as Metal4's.

---

# Standard Cells

Two libraries, both 5 V:

| Library | Tracks | Cell height | Pin grid | Use |
|---|---|---|---|---|
| `gf180mcu_fd_sc_mcu7t5v0` | 7 | 3.92 µm | 0.56 µm | **Our default** — denser |
| `gf180mcu_fd_sc_mcu9t5v0` | 9 | 5.04 µm | 0.56 µm | Faster, ~29% taller rows |

Both cover the usual portfolio: AND/OR/NAND/NOR/XOR/XNOR (2–4 input), AOI/OAI complex gates, DFFs and latches with reset/set variants, muxes, tri-states, integrated clock gates (`icgtn`/`icgtp`), clock buffers, tie cells, antenna cells, fill and endcap.

## Two things that surprise people

**1. The cells are 1P1M.** Standard cells are drawn with one poly and **one metal layer** — everything above Metal1 is free for routing. That is unusually generous compared to modern nodes where M1/M2 are half-consumed by the cell.

**2. "180 nm" is not the transistor you're using.** The 5 V devices in `mcu7t5v0` have a **drawn gate length of 0.50 µm (PMOS) / 0.60 µm (NMOS)**. The node name refers to the LV device. This is why GF180 standard-cell logic is dramatically slower than Sky130's 130 nm library — it is not a tuning failure, it is the device. Budget for it in [[Design Constraints]] rather than fighting it in [[Timing Closure]].

## PVT corners

The library is characterized at three voltage families. The 5 V family is what our flow uses:

| Process | Temp | VDD | PEX |
|---|---|---|---|
| SS | −40 °C | 4.5 V | Worst RC |
| **SS** | **125 °C** | **4.5 V** | **Worst RC** ← the one that hurts |
| TT | 25 °C | 5.0 V | Typical RC |
| FF | −40 °C | 5.5 V | Best RC |
| FF | 125 °C | 5.5 V | Best RC |

The same five-corner pattern repeats for 3.3 V (3.0/3.3/3.6 V) and 1.8 V (1.62/1.8/1.98 V).

In LibreLane these appear as `ss_125C_4v50`, `tt_025C_5v00`, `ff_n40C_5v50` and friends, with `max_*`/`min_*` prefixes for the RC views. **`max_ss_125C_4v50` is where GF180 designs go to die** — see [Common Problems](#common-problems).

---

# I/O Library

`gf180mcu_fd_io` — 5 V wide-range inline non-CUP GPIO. Available for 3LM, 4LM, and 5LM stacks with several top-metal thicknesses.

| Item | Value |
|---|---|
| Pad cell size | ~350 µm tall × 75 µm wide |
| Corner cell | 355 × 355 µm |
| Bond pad opening | 60 × 60 µm |
| Fill/break cells | 0.1 µm to 10 µm wide |
| Cell types | `bi_t`, `bi_24t` (bidir), `in_c`, `in_s` (input), `asig_5p0` (analog), `dvdd`, `dvss`, corner, fill, breaker |

`gf180mcu_fd_io__fillnc` cannot stand alone — it must be paired with `filln` (n ≥ 2).

## Chipathon workshop slot

We do not build our own padring. We drop into the workshop slot of `Mauricio-xx/chipathon-2026-gf180mcu-padring`:

| Resource | Budget |
|---|---|
| Die | 2935 × 2935 µm |
| Core (workshop slot) | 2051 × 2051 µm = **4.21 mm²** |
| Input pads | 1 |
| Bidir pads | 20 |
| Analog pads | 60 (pass-through, unconnected at core level) |
| Supplies | clk, rst_n, 4× DVDD, 4× DVSS |

**The pad budget is the architectural constraint.** The decode datapath is 128 INT8 lanes wide for Q/K/V; 20 bidir pads cannot carry that. Tensors stream in and results stream out over a 4-wire SPI slave on `bidir[3:0]`; `bidir[19:4]` are observation. This is why `spi_loader.sv` exists.

The integration contract is: keep `chip_core.sv`'s **exact port list** (it is copied verbatim from the fork), add sources to `VERILOG_FILES`, merge hardened macros into `MACROS:` plus `PDN_MACRO_CONNECTIONS`, then `SLOT=workshop make librelane`.

---

# SRAM Macros

`gf180mcu_fd_ip_sram` provides four single-port synchronous macros:

| Macro | Organization |
|---|---|
| `gf180mcu_fd_ip_sram__sram64x8m8wm1` | 64 × 8 |
| `gf180mcu_fd_ip_sram__sram128x8m8wm1` | 128 × 8 |
| `gf180mcu_fd_ip_sram__sram256x8m8wm1` | 256 × 8 |
| **`gf180mcu_fd_ip_sram__sram512x8m8wm1`** | **512 × 8** — largest available |

Shared characteristics: 13.5 µm² 6T bitcell on the 5 V Green CMOS device, 5 V periphery, 1.62–5.5 V operating range, −40 to 125 °C, bit write mask, separate data-in/data-out ports, self-timed for power.

**Minimum 3 metal layers required (Metal1, Metal2, Metal3).** The macro's power pins land on **Metal3**, which drives a real floorplan decision — see below.

## What this means for a KV cache

512 × 8 bits = 512 bytes per macro. A real KV cache needs orders of magnitude more, so the KVE **tiles** macros behind a swappable `kv_sram` interface (`src/blocks/kve/pdk/gf180/kve_gf180_sram/`). Four macros are placed in the hardened `kve_store_gf180` config. There is no denser option in this PDK — capacity is bought in 512-byte increments of area.

Two hard-won integration details:

- **PDN must bridge Metal3 → Metal4.** The macro exposes Metal3 power pins; the core straps run on Metal4. The connection is an explicit clean Via3 in `pdn_cfg_sram.tcl`. Without it, LVS finds the macro floating.
- **One vendor maglef pin is sub-min-width.** The abstract view (not the GDS, which is signed off clean) has a Metal3 pin narrower than min width, which Magic flags. We keep a local widened copy used *only* as `MAGIC_DRC_MAGLEFS` — a DRC blackbox view. It is never used for LVS or connectivity.

---

# Toolchain

Everything runs in the chipathon container (`hpretl/iic-osic-tools`), which ships LibreLane, Yosys, OpenROAD, Magic, Netgen, KLayout, Icarus, and cocotb.

| Component | Version we pin |
|---|---|
| PDK variant | `gf180mcuD` (ciel `54435919…`) |
| LibreLane | 3.0.5 (`ghcr.io/librelane/librelane:3.0.5`) |
| Cell models for GL sim | `gf180mcu_fd_sc_mcu7t5v0.v` + `primitives.v` |
| Simulator | Icarus Verilog 12.0 |

The PDK variant letter encodes the metal stack. **Pin the variant** — the LibreLane version and PDK version must match or the Liberty corner names silently drift.

## Hardening a macro

Each block owns its GF180 config **block-major** at `<block>/pdk/gf180/librelane/<macro>.yaml`:

```bash
# By name — locates the config anywhere under the worktree
scripts/harden.sh mate_pv

# Or explicitly, from the repo root inside the container
librelane src/blocks/acu/mate/pdk/gf180/librelane/mate_pv.yaml
librelane src/blocks/kve/pdk/gf180/librelane/kve_store_gf180.yaml
```

Each run produces a reusable `GDS / LEF / Liberty / .nl.v` view set under `runs/<macro>/final/`. Collect them with `--save-views-to` for the chip-top `MACROS:` merge and for gate-level cocotb.

## Chip-level knobs that mattered

From `chip/pdk/gf180/librelane/config_coproc.yaml` — these are not defaults, each one was bought with a debug session:

```yaml
USE_SLANG: true                      # real SystemVerilog elaboration (packages, structs, generates)
SYNTH_HIERARCHY_MODE: keep           # see below — two independent reasons
PDN_CORE_VERTICAL_LAYER: Metal2
PDN_CORE_HORIZONTAL_LAYER: Metal3
PDN_VPITCH: 75
PDN_HPITCH: 75
PL_TARGET_DENSITY_PCT: 35            # start loose on a large fp16 datapath
GRT_ALLOW_CONGESTION: true
DRT_ANTENNA_REPAIR_ITERS: 10
substituting_steps:
  OpenROAD.ResizerTimingPostCTS: null   # see Common Problems
```

`SYNTH_HIERARCHY_MODE: keep` is load-bearing twice over. Flattened, Yosys' SAT resource-sharing (`SHARE`) pass never converges on the flat fp16 datapath. Separately, `flatten` renames or strips the padring's generate-loop pad instances (`dvdd_pads[i].pad`), which breaks OpenROAD's power global-connect and the manual macro placement. `keep` preserves every instance path; placement is still flat.

---

# Measured Signoff

Seven macros, LibreLane Classic, all re-timed for GF180. This is the record as of 2026-07-21 — the authoritative version lives in `chip/pdk/gf180/docs/gf180_gls_report.md`.

| Macro | Clock | Die µm² | Cells | Setup WS | Hold WS | DRC | LVS | Antenna | ~Fmax |
|---|---|---|---|---|---|---|---|---|---|
| `precision_controller` | 40 ns | 20 911 | 1 064 | +15.14 | +0.402 | 0 | 0 | 0 | ~40 MHz |
| `token_importance_unit` | 40 ns | 35 966 | 1 727 | +22.60 | +0.466 | 0 | 0 | 0 | ~58 MHz |
| `mate_pv` | 40 ns | 170 348 | 9 833 | +11.83 | +0.493 | 0 | 0 | 0 | ~36 MHz |
| `mate_pv_fp16` | 180 ns | 508 460 | 32 287 | +31.21 | +0.876 | 0 | 0 | 0 | ~6.7 MHz |
| `mate_qkt` | 200 ns | 904 834 | 61 255 | +50.82 | +0.863 | 0 | 0 | 0 | ~6.7 MHz |
| `vecu_softmax` | 260 ns | 1 638 550 | 111 253 | +60.9 (ss) | +0.418 | 0 | 0 | 0 | ~5.0 MHz |
| `kv_cache_engine` | 200 ns | 621 960 | 32 294 | +109.82 | +0.261 | 0 | 0 | 0 | ~11 MHz |

Setup and hold meet at **every corner including `ss_125C_4v50`**, TNS = 0. Magic DRC, Netgen LVS, and antenna are 0 across all seven. The one residual is slow-corner max-transition on the fp16 and register-array blocks.

Gate-level end-to-end (`make test-gls-e2e`) runs the full Q·Kᵀ → softmax → P·V datapath as hardened netlists against real Qwen stimulus: INT paths **bit-exact**, FP16 rel-err **1.7e-4** (tol 5e-3), softmax abs-err **2.1e-4**, closed-loop attention output rel-err **5.4e-4**.

## Two lessons worth generalizing

**Clocks do not port.** Every GF180 config started as a Sky130 period and had to be relaxed — in the fp16 blocks by 5–10×. Relax until Classic closes STA, then *record the achieved frequency*. A config carrying an unachievable inherited `CLOCK_PERIOD` wastes hours per run.

**Pipelining for timing is not pipelining for area.** `vecu_softmax` was rebalanced from a 3-stage feed-forward pipeline into a multi-cycle FSM executing one fp32 op per cycle. It closed ss at +60.9 ns on a *tighter* 260 ns clock at normal resize effort — a real win. It also came out **~10% larger** (1.64 mm² vs 1.49 mm²). The cell count is identical at 180 ns and 260 ns, which proves 1.64 mm² is the design's natural size, not resize bloat. The hypothesis that the old area was resize bloat was simply wrong. Record results like this honestly; the negative half is the useful half.

---

# Common Problems

| Problem | Root cause | Fix |
|---|---|---|
| Max-transition violations only at `max_ss_125C_4v50` | GF180's slow corner is *very* slow; min-size drivers that pass at tt/ff exceed it at ss | Driver up-sizing, tighter placement-time transition target, denser floorplan, multi-corner slew repair. Does not affect DRC/LVS or functional correctness |
| Post-CTS resizer cycles without converging | Over-buffering high-fanout fp16 nets at ~60% utilization — no room for the repair buffers | If timing is met trivially at the target clock, substitute `OpenROAD.ResizerTimingPostCTS: null`. Residual slew appears as a warning, not a signoff error |
| Yosys hangs in synthesis | `SHARE` (SAT resource sharing) on a flattened wide fp16 datapath | `SYNTH_HIERARCHY_MODE: keep` — synthesize per-module so SHARE stays bounded |
| `add_global_connections failed for dvdd_pads[0].pad/DVDD` | Flatten renamed the padring's generate-loop pad instances | `SYNTH_HIERARCHY_MODE: keep`; do not rely on `(* keep *)`, it does not survive slang → flatten |
| `No macro instance ... found` for id/logo macros | Post-flatten `opt_clean` strips port-less decorative cells | Either use `keep`, or strip the instantiations (they are cosmetic — `submit.sh` does this) |
| Magic DRC on a vendor SRAM abstract | Sub-min-width Metal3 pin in the maglef view (GDS itself is clean) | Local widened maglef used *only* as `MAGIC_DRC_MAGLEFS`; never for LVS |
| SRAM macro floating in LVS | Macro power pins are Metal3, straps are Metal4 | Explicit Via3 connection in `pdn_cfg_sram.tcl` + matching `PDN_MACRO_CONNECTIONS` |
| Design doesn't fit the shuttle core | 4.21 mm² is fixed and small; the full fp16 datapath exceeds it even minimized | Scope down to a coprocessor (what we did — KVE CQ-3 + TIU + precision gate, ~0.5 mm²) and let the host do the rest |
| Timing looks fine standalone, fails at chip level | Block closed at 180–260 ns; the padring clk is 40 ns | Raise chip `CLOCK_PERIOD` (we run 200 ns) or retime the block |

---

# Best Practices

- **Harden block-major.** Each block owns its config under `<block>/pdk/gf180/librelane/`; `chip/pdk/gf180/` holds integration only. `scripts/harden.sh <macro>` finds configs by name so nothing hardcodes paths.
- **Pin PDK and LibreLane versions together.** Corner names drift between them, and drifted corner names fail quietly.
- **Verify at the gate level, not just RTL.** A GDS that passes DRC/LVS and computes the wrong answer is a wasted shuttle slot. Every macro gets a cocotb run against its `.nl.v` compiled with the real cell models.
- **Use real macros before claiming coverage.** A KV store built from flip-flops at `SRAM_DEPTH=2` hardens fine and proves nothing about capacity. Say so in the status doc until real SRAM is placed.
- **Record achieved frequency, never the config's `CLOCK_PERIOD`.** The period is an input you relaxed until it closed; only the achieved number is a result.
- **Never invent numbers.** Area, power, Fmax, and accuracy come from a signoff run or a measurement, or they are marked TBD — per `docs/documentation_standard.md` §4.
- **Keep GF180 results labeled as GF180.** They are a closure proof on a 180 nm proxy, not a projection for N16FFC.

---

# References

| Resource | Link |
|---|---|
| PDK documentation | https://gf180mcu-pdk.readthedocs.io |
| Standard cells | [Digital → Standard Cells](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/standard_cells/standard_cells.html) |
| I/O library | [IPs → I/O](https://gf180mcu-pdk.readthedocs.io/en/latest/IPs/IO/gf180mcu_fd_io/datasheet.html) |
| SRAM macros | [IPs → SRAM](https://gf180mcu-pdk.readthedocs.io/en/latest/IPs/SRAM/sram.html) |
| Design rule manual | [Physical Verification](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_man.html) |
| PDK source | https://github.com/google/gf180mcu-pdk |
| Padring fork (integration target) | https://github.com/Mauricio-xx/chipathon-2026-gf180mcu-padring |

**In this repo:** `chip/pdk/gf180/README.md` (submission doc) · `chip/pdk/gf180/docs/build.md` (operational steps) · `chip/pdk/gf180/docs/gf180_gls_report.md` (measured signoff, authoritative) · `chip/pdk/gf180/PROVENANCE.md` (RTL sources)

> The upstream PDK documentation carries a standing "work in progress" warning. When a number here and a number there disagree, the readthedocs page wins for PDK facts and `gf180_gls_report.md` wins for our measurements.

---

*See also:* [[Design Constraints]] · [[Floorplanning]] · [[Power Planning]] · [[Timing Closure]] · [[Signoff]] · [[Tapeout Checklist]] · [[Physical Design]]
