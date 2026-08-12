# GF180MCU PDK

Reference for the GlobalFoundries 180nm MCU open-source PDK as it applies to our [[Physical Design]] flow. Source of truth is the upstream documentation at [gf180mcu-pdk.readthedocs.io](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/Digital.html); this page summarizes what a designer needs before starting [[Floorplanning]].

---

# 1. Introduction

GF180MCU is GlobalFoundries' 0.18 µm 3.3V/5V(6V) MCU process, released as an open-source PDK under Apache 2.0 and maintained at [fossi-foundation/gf180mcu-pdk](https://github.com/fossi-foundation/gf180mcu-pdk). The upstream docs still carry an "experimental preview" banner, so treat databook numbers as authoritative but expect the documentation around them to move.

## What ships in the PDK

| Library | Contents |
|---|---|
| `gf180mcu_fd_pr` | Primitive devices — transistors, resistors, capacitors, diodes |
| `gf180mcu_fd_sc_mcu7t5v0` | 7-track digital standard cells |
| `gf180mcu_fd_sc_mcu9t5v0` | 9-track digital standard cells |
| `gf180mcu_fd_io` | IO and periphery cells |
| `gf180mcu_fd_bd_sram` / `gf180mcu_fd_ip_sram` | SRAM build space and hard macros |

Physical verification decks (DRC/LVS) ship alongside and are covered in [[Signoff]].

## Library naming

Every library follows the Google open-source PDK scheme:

```text
<process>_<source>_<type>[_<name>]

gf180mcu _ fd _ sc _ mcu7t5v0
   │       │    │       └── library name: 7-track, 5V devices
   │       │    └────────── type: sc = digital standard cells
   │       └─────────────── source: fd = foundry (GlobalFoundries)
   └─────────────────────── process
```

Other type codes you will see: `pr` (primitives), `io` (IO/periphery), `bd`/`ip` (build space and hard IP). Other source codes: `ef` (Efabless), `osu` (Oklahoma State).

## Metal stack options

Both standard cell libraries ship a matrix of technology LEFs rather than a single one. Pick the tech LEF matching the mask option the shuttle is running, and keep it consistent across [[Floorplanning]], [[Routing]], and extraction:

```text
gf180mcu_<N>LM_1TM_<thickness>_<7t|9t>_tech.lef
```

- `NLM` — number of metal layers: 2LM through 6LM
- `1TM` — one thick top metal
- thickness — top metal thickness: 6K, 9K, 11K, or 30K Å

Combinations available: 2LM/30K, 3LM/{6K,9K,11K,30K}, 4LM/{6K,9K,11K,30K}, 5LM/{9K,11K}, 6LM/9K.

---

# 2. Digital Libraries

Two standard cell libraries are provided. Both are built from 5V NMOS/PMOS devices on a 1P1M scheme, contain **the same 229 cells across 69 functional families**, and are characterized over the same 15 PVT corners. They differ only in row height — 7 tracks vs. 9 tracks — and in the timing/area that follows from it.

| | `gf180mcu_fd_sc_mcu7t5v0` | `gf180mcu_fd_sc_mcu9t5v0` |
|---|---|---|
| Tracks per cell | 7 | 9 |
| Cell height | 3.92 µm | 5.04 µm |
| Pin grid (V/H) | 0.56 µm | 0.56 µm |
| LEF site | `GF018hv5v_mcu_sc7` | `GF018hv5v_green_sc9` |
| Site size | 0.56 × 3.92 µm | 0.56 × 5.04 µm |
| Cell count | 229 | 229 |
| Relative area | 1.00× | 1.286× |

Cell height is exactly `tracks × 0.56 µm`, and for any given cell the two libraries have identical width — the 9-track version is only taller. That makes the area penalty a flat 9/7 = 1.286× across the whole library.

## Shared characteristics

**Physical**

| Parameter | Value |
|---|---|
| Process scheme (#Poly/#Metal) | 1P1M |
| Device type | 5V NMOS & 5V PMOS |
| Drawn gate length PMOS/NMOS | 0.50 / 0.60 µm |
| Layers of poly | 1 |
| Well option | Outside DNWELL |
| Layer grid | 0.005 µm |

**Electrical**

| Parameter | Value |
|---|---|
| Operating voltage | VDD = 1.62 – 5.5V |
| Operating temperature | -40 °C to 125 °C |
| Databook setup | TT, 5.00V, 25.0 °C |

**PVT characterization corners** — 15 corners, three voltage families × five P/T combinations. One `.lib` per corner ships in `liberty/`:

| Process | Temperature | VDD | PEX | Liberty file suffix |
|---|---|---|---|---|
| SS | -40 °C | 4.5V | Worst RC | `ss_n40C_4v50` |
| SS | 125 °C | 4.5V | Worst RC | `ss_125C_4v50` |
| TT | 25 °C | 5.0V | Typical RC | `tt_025C_5v00` |
| FF | -40 °C | 5.5V | Best RC | `ff_n40C_5v50` |
| FF | 125 °C | 5.5V | Best RC | `ff_125C_5v50` |
| SS | -40 °C | 3.0V | Worst RC | `ss_n40C_3v00` |
| SS | 125 °C | 3.0V | Worst RC | `ss_125C_3v00` |
| TT | 25 °C | 3.3V | Typical RC | `tt_025C_3v30` |
| FF | -40 °C | 3.6V | Best RC | `ff_n40C_3v60` |
| FF | 125 °C | 3.6V | Best RC | `ff_125C_3v60` |
| SS | -40 °C | 1.62V | Worst RC | `ss_n40C_1v62` |
| SS | 125 °C | 1.62V | Worst RC | `ss_125C_1v62` |
| TT | 25 °C | 1.8V | Typical RC | `tt_025C_1v80` |
| FF | -40 °C | 1.98V | Best RC | `ff_n40C_1v98` |
| FF | 125 °C | 1.98V | Best RC | `ff_125C_1v98` |

Pick the voltage family that matches the supply the block actually runs at, and set up MMMC views in [[Timing Closure]] accordingly. Do not mix the 5V and 1.8V families in one view.

**Views per cell**

| Format | Use |
|---|---|
| `.lib` / `.lib.json` | Timing and power, one per corner |
| `.lef` | Abstract for place and route |
| `.gds` | Layout for streamout and DRC |
| `.cdl` | Netlist for LVS |
| `.slib` | SPICE subcircuit |
| `.functional.v` / `.behavioral.v` | Simulation models (plus `.pp` power-pin variants) |

**Cell naming**

```text
gf180mcu_fd_sc_mcu7t5v0__dffrnq_2
                          │      └── drive strength
                          └───────── function
```

Sequential suffixes decode as: `n` before the function = negative-edge clock (`dffnq`), `r` = reset, `s` = set, trailing `n` on a control = active low, `q` = Q output only, leading `s` = scan (`sdffq`). So `dffrnq` is a positive-edge D flip-flop with active-low reset and a Q output; `sdffrsnq` is the scan version with active-low set and reset.

**Cell inventory** — identical in both libraries:

| Category | Cells | Drive strengths |
|---|---|---|
| Basic gates | `and2/3/4`, `or2/3/4`, `nand2/3/4`, `nor2/3/4`, `xor2/3`, `xnor2/3` | 1, 2, 4 |
| AOI / OAI | `aoi21`, `aoi211`, `aoi22`, `aoi221`, `aoi222`, `oai21`, `oai211`, `oai22`, `oai221`, `oai222`, `oai31`, `oai32`, `oai33` | 1, 2, 4 |
| Arithmetic | `addf`, `addh` | 1, 2, 4 |
| Multiplexers | `mux2`, `mux4` | 1, 2, 4 |
| Buffers / inverters | `buf`, `inv`, `clkbuf`, `clkinv` | 1, 2, 3, 4, 8, 12, 16, 20 |
| Tri-state | `bufz`, `invz` | 1, 2, 3, 4, 8, 12, 16 |
| Flip-flops | `dffq`, `dffnq`, `dffrnq`, `dffnrnq`, `dffsnq`, `dffnsnq`, `dffrsnq`, `dffnrsnq` | 1, 2, 4 |
| Scan flip-flops | `sdffq`, `sdffrnq`, `sdffsnq`, `sdffrsnq` | 1, 2, 4 |
| Latches | `latq`, `latrnq`, `latsnq`, `latrsnq` | 1, 2, 4 |
| Clock gating | `icgtn`, `icgtp` | 1, 2, 4 |
| Delay | `dlya`, `dlyb`, `dlyc`, `dlyd` | 1, 2, 4 |
| Fill / physical | `fill` (1–64), `fillcap` (4–64), `filltie`, `endcap`, `antenna`, `tieh`, `tiel`, `hold` | — |

`clkbuf` / `clkinv` are the balanced-rise/fall variants for [[Clock Tree Synthesis]]; `icgtp` (positive-edge) and `icgtn` (negative-edge) are the integrated clock-gating latches. `fill`, `fillcap`, `filltie`, and `endcap` are inserted during [[Placement]] and [[Routing]], not by synthesis.

---

## 2.1 7 Track Cells

`gf180mcu_fd_sc_mcu7t5v0` — the density-oriented library. 3.92 µm rows on the `GF018hv5v_mcu_sc7` site.

| Parameter | Value |
|---|---|
| Tracks per cell | 7 |
| Cell height | 3.92 µm |
| Vertical/horizontal pin grid | 0.56 µm |
| Process scheme | 1P1M |
| Device type | 5V NMOS & 5V PMOS |
| Drawn gate length PMOS/NMOS | 0.50 / 0.60 µm |
| Well option | Outside DNWELL |
| Layer grid | 0.005 µm |

**Maximum transition** — use the lesser of 20% of the clock period or the value below:

| Process | Temperature | VDD | Max transition |
|---|---|---|---|
| SS | -40 °C | 4.5V | 1.25 ns |
| SS | 125 °C | 4.5V | 1.75 ns |
| TT | 25 °C | 5.0V | 1.00 ns |
| FF | -40 °C | 5.5V | 0.65 ns |
| FF | 125 °C | 5.5V | 0.85 ns |
| SS | -40 °C | 3.0V | 2.75 ns |
| SS | 125 °C | 3.0V | 3.90 ns |
| TT | 25 °C | 3.3V | 2.15 ns |
| FF | -40 °C | 3.6V | 1.30 ns |
| FF | 125 °C | 3.6V | 1.85 ns |
| SS | -40 °C | 1.62V | 5.25 ns |
| SS | 125 °C | 1.62V | 6.25 ns |
| TT | 25 °C | 1.8V | 3.00 ns |
| FF | -40 °C | 1.98V | 1.70 ns |
| FF | 125 °C | 1.98V | 2.23 ns |

**Reference areas** (TT databook): `inv_1` 8.78 µm², `nand2_1` 10.98 µm², `mux2_1` 28.54 µm², `buf_4` 30.73 µm², `dffq_1` 63.66 µm².

Use it for area-dominated blocks, high flop counts, and anything where the row count drives die size. It is the default choice for our digital core.

---

## 2.2 9 Track Cells

`gf180mcu_fd_sc_mcu9t5v0` — the drive-oriented library. 5.04 µm rows on the `GF018hv5v_green_sc9` site. Same function set, same 15 corners, 28.6% more area per cell.

| Parameter | Value |
|---|---|
| Tracks per cell | 9 |
| Cell height | 5.04 µm |
| Vertical/horizontal pin grid | 0.56 µm |
| Process scheme | 1P1M |
| Device type | 5V NMOS & 5V PMOS |
| Drawn gate length PMOS/NMOS | 0.50 / 0.60 µm |
| Well option | Outside DNWELL |
| Layer grid | 0.005 µm |

**Maximum transition** — use the lesser of 20% of the clock period or the value below:

| Process | Temperature | VDD | Max transition |
|---|---|---|---|
| SS | -40 °C | 4.5V | 1.30 ns |
| SS | 125 °C | 4.5V | 1.80 ns |
| TT | 25 °C | 5.0V | 1.00 ns |
| FF | -40 °C | 5.5V | 0.70 ns |
| FF | 125 °C | 5.5V | 0.90 ns |
| SS | -40 °C | 3.0V | 2.00 ns |
| SS | 125 °C | 3.0V | 2.80 ns |
| TT | 25 °C | 3.3V | 1.50 ns |
| FF | -40 °C | 3.6V | 0.95 ns |
| FF | 125 °C | 3.6V | 1.30 ns |
| SS | -40 °C | 1.62V | 4.25 ns |
| SS | 125 °C | 1.62V | 5.00 ns |
| TT | 25 °C | 1.8V | 3.00 ns |
| FF | -40 °C | 1.98V | 1.50 ns |
| FF | 125 °C | 1.98V | 2.10 ns |

**Reference areas** (TT databook): `inv_1` 11.29 µm², `nand2_1` 14.11 µm², `mux2_1` 36.69 µm², `buf_4` 39.51 µm², `dffq_1` 79.03 µm².

Note the low-voltage max-transition limits are meaningfully tighter than 7t (2.00 ns vs. 2.75 ns at SS/-40 °C/3.0V), so a 9t block running at 3.3V or 1.8V needs more aggressive buffering to stay clean on max_tran in [[Timing Closure]].

Use it when a block is timing-limited rather than area-limited, drives long or heavily loaded nets, or needs headroom on the taller rows for power routing.

---

## Choosing between them

- **Do not mix libraries within a block.** The two use different LEF sites with different row heights, so rows cannot interleave. Multi-height flows would need explicit dual-site row planning in [[Floorplanning]] — out of scope for our flow.
- **Start with 7t.** The function set is identical, so a later switch is a re-synthesis and re-place, not an RTL change.
- **Move to 9t** only when 7t fails timing after [[Placement]] optimization and buffering, and the failure is drive-limited rather than routing-limited.
- Whichever you pick, the tech LEF, the `.lib` set, and the extraction rules must all be the same track variant and metal stack option.

---

# References

- [GF180MCU PDK — Digital Libraries](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/Digital.html)
- [7-track standard cells databook](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/standard_cells/gf180mcu_fd_sc_mcu7t5v0/index.html)
- [9-track standard cells databook](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/standard_cells/gf180mcu_fd_sc_mcu9t5v0/index.html)
- [PDK repository](https://github.com/fossi-foundation/gf180mcu-pdk)
- [Library naming scheme](https://gf180mcu-pdk.readthedocs.io/en/latest/open-source-pdks/naming.html)
