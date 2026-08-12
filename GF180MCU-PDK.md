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

# 3. IPs / Macros

Beyond the standard cells, the PDK ships two hard IP families: the `gf180mcu_fd_io` pad library and the `gf180mcu_fd_ip_sram` memory macros. Both are 5V Green-process designs characterized over the same three voltage families as the standard cells.

---

## 3.1 I/O Library

`gf180mcu_fd_io` — 5V wide-range inline non-CUP GPIO. The library covers bidirectional and input-only pads, analog signal pads, IO and core supply pads, and the corner/filler/breaker cells needed to close a padring.

### Technology options

| Parameter | Value |
|---|---|
| Metal stack | 3LM, 4LM, 5LM |
| Top metal thickness | 6 kÅ, 9 kÅ |
| Design grid | 0.005 µm |
| Bond pad | Non-CUP (pad opening 60 × 60 µm) |

The pad is non-CUP — no circuitry under the bond pad — because of a design manual restriction on 3LM. That restriction propagates to the 4LM and 5LM variants, so it applies whichever stack you pick.

Devices used: `nmos_6p0`, `pmos_6p0`, `pn_6p0`, `np_6p0`, `ppolyf_u`, `nmoscap_6p0`, `nmos_6p0_sab`, `pmos_6p0_sab`.

### Cell list

| Type | Cell | Description | Size (H × W, µm) |
|---|---|---|---|
| Bidirectional | `gf180mcu_fd_io__bi_t` | Programmable 4/8/12/16 mA tri-state output, fast/slow slew, pull-up/down, CMOS or Schmitt input | 350 × 75 |
| Bidirectional | `gf180mcu_fd_io__bi_24t` | Fixed 24 mA tri-state output, otherwise as `bi_t` | 350 × 75 |
| Input | `gf180mcu_fd_io__in_c` | CMOS input only, pull-up/down | 350 × 75 |
| Input | `gf180mcu_fd_io__in_s` | Schmitt trigger input only, pull-up/down | 350 × 75 |
| Analog | `gf180mcu_fd_io__asig_5p0` | 5V analog pad, double diode protection, 10 mA DC | 350 × 75 |
| Power | `gf180mcu_fd_io__dvdd` | Supply cell, 60 mA DC | 350 × 75 |
| Power | `gf180mcu_fd_io__dvss` | Ground cell, 60 mA DC | 350 × 75 |
| Corner | `gf180mcu_fd_io__cor` | Corner cell | 355 × 355 |
| Filler | `gf180mcu_fd_io__fillnc` | Filler for gaps under 1 µm | 350 × 0.1 |
| Filler | `gf180mcu_fd_io__fill1` / `fill5` / `fill10` | 1 / 5 / 10 µm fillers | 350 × 1/5/10 |
| Breaker | `gf180mcu_fd_io__brk2` / `brk5` | 2 / 5 µm breaker with VSS | 350 × 2/5 |

The 350 µm cell height includes the bonding pad.

> **`fillnc` cannot stand alone.** It must be paired with a `filln` cell where n ≥ 2. A padring that closes a sub-micron gap with a bare `fillnc` will fail.

### Control pins

`bi_t` and `bi_24t` are configured entirely from the core side:

| IE | OE | Behavior |
|---|---|---|
| 0 | 0 | Input and output disabled |
| 0 | 1 | Output enabled |
| 1 | 0 | Input enabled |
| 1 | 1 | **Disallowed** |

| PU | PD | Resistive pulling |
|---|---|---|
| 0 | 0 | Normal CMOS |
| 0 | 1 | Pull down |
| 1 | 0 | Pull up |
| 1 | 1 | Normal CMOS |

| PDRV1 | PDRV0 | Output drive | | CS | Input type | | SL | Output slew |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 4 mA | | 0 | CMOS buffer | | 0 | Fast |
| 0 | 1 | 8 mA | | 1 | Schmitt trigger | | 1 | Slow |
| 1 | 0 | 12 mA | | | | | | |
| 1 | 1 | 16 mA | | | | | | |

`PDRV0`/`PDRV1` exist only on `bi_t`; `bi_24t` is fixed at 24 mA. Note that `IE = OE = 1` is *disallowed*, not merely redundant — tie these off deliberately rather than letting synthesis pick.

Other pins: `A` (data from core), `Y` (data to core), `PAD` (bond pad), `DVDD`/`DVSS` (output driver supplies), `VDD`/`VSS` (pre-drive supplies). Analog pads expose `ASIG5V` and `PAD` only.

### Specifications

| Parameter | Min | Typ | Max | Unit |
|---|---|---|---|---|
| I/O DC supply voltage | 4.5 | 5 | 5.5 | V |
| Junction temperature | -40 | 25 | 125 | °C |

| Protection | Target |
|---|---|
| HBM | 2000 V |
| MM | 200 V |
| CDM | 500 V |
| Latch-up (JESD78B) | ±100 mA @ 25–125 °C |

**Output propagation delay** (A → PAD, DVDD 4.5–5.5V, -40 to 125 °C), max:

| Configuration | Cload | Max delay |
|---|---|---|
| 4 mA, slow slew | 30 pF | 12 ns |
| 4 mA, fast slew | 30 pF | 11 ns |
| 16 mA, slow slew | 30 pF | 10 ns |
| 16 mA, fast slew | 30 pF | 7 ns |
| 24 mA, slow slew | 50 pF | 10 ns |
| 24 mA, fast slew | 50 pF | 7 ns |

At 16 mA and fast slew, `bi_t` is rated for 100 MHz into 30 pF. In practice the 7–12 ns pad delay dominates any off-chip interface budget — account for it in [[Design Constraints]] rather than discovering it at [[Signoff]].

**Characterization corners** — 12 corners, note the different voltage points from the standard cells (2.97/3.63V and 2.25/2.75V rather than 3.0/3.6V and 1.62/1.98V):

| Process | DVDD | Temperature |
|---|---|---|
| SS | 4.5V | 125 °C |
| FF | 5.5V | -40 °C |
| TT | 5.0V | 25 °C |
| FF* | 5.5V | 125 °C |
| SS | 2.97V | 125 °C |
| FF | 3.63V | -40 °C |
| TT | 3.3V | 25 °C |
| FF* | 3.63V | 125 °C |
| SS | 2.25V | 125 °C |
| FF | 2.75V | -40 °C |
| TT | 2.5V | 25 °C |
| FF* | 2.75V | 125 °C |

`FF*` is the worst-case leakage corner.

---

## 3.2 SRAM Macros

`gf180mcu_fd_ip_sram` — four synchronous single-port macros, all 8 bits wide with a mux-8 architecture, built on a 13.5 µm² 6T bitcell in the 5V Green device with 5V periphery.

| Macro | Organization | Address | Width µm | Height µm | Area µm² |
|---|---|---|---|---|---|
| `gf180mcu_fd_ip_sram__sram64x8m8wm1` | 64 × 8 (64 B) | `A[5:0]` | 431.86 | 232.88 | 100 572 |
| `gf180mcu_fd_ip_sram__sram128x8m8wm1` | 128 × 8 (128 B) | `A[6:0]` | 431.86 | 268.88 | 116 119 |
| `gf180mcu_fd_ip_sram__sram256x8m8wm1` | 256 × 8 (256 B) | `A[7:0]` | 431.86 | 340.88 | 147 212 |
| `gf180mcu_fd_ip_sram__sram512x8m8wm1` | 512 × 8 (512 B) | `A[8:0]` | 431.86 | 484.88 | 209 400 |

All four are the same width; only height grows. 512 × 8 is the largest available — there is no denser option in this PDK, so capacity above 512 bytes is bought by tiling macros.

> **Docs bug:** all four datasheet pages list the address port as `A[6:0]`. Only the 128 × 8 macro is correct. The widths above come from the RTL in the IP repository (`cells/<macro>/<macro>.v`), which is authoritative.

### Shared features

- Operating voltage 1.62 – 5.50V, temperature -40 to 125 °C
- Bit write mask, separate data-in and data-out ports
- Self-timed operation to reduce power
- **Minimum 3 metal layers required: Metal1, Metal2, Metal3**

### Ports

| Signal | Direction | Function |
|---|---|---|
| `CLK` | in | Rising edge triggers the operation; all inputs latched on the rising edge |
| `CEN` | in | Memory enable, **active low**. High deactivates the macro but retains state. Must be high before the first running cycle |
| `A[n:0]` | in | Address |
| `GWEN` | in | Global write enable, active low. Low = write cycle, high = read cycle |
| `WEN[7:0]` | in | Bit write mask, active low. Selects which bits of `D` are written |
| `D[7:0]` | in | Data in |
| `Q[7:0]` | out | Data out |
| `VDD` / `VSS` | power | Supply and ground |

| CEN | GWEN | WEN | Mode |
|---|---|---|---|
| H | X | X | Standby — outputs hold |
| L | H | X | Read — `Q` driven from the addressed word |
| L | L | H | Write — outputs hold |
| L | L | L | Masked write — outputs hold |

Three active-low controls in a row (`CEN`, `GWEN`, `WEN`) is the usual source of first-bringup bugs. `CEN` high before the first cycle is a requirement, not a suggestion.

### Timing (5V family)

Min clock period and clock-to-Q, in ns:

| Macro | Tcyc @ TT 5.0V 25 °C | Tcyc worst | Clock→Q @ TT (Tah / Tal) | Clock→Q worst |
|---|---|---|---|---|
| 64 × 8 | 5.75 | 10.28 | 4.34 / 4.48 | 7.80 / 8.06 |
| 128 × 8 | 5.88 | 10.55 | 4.43 / 4.57 | 7.95 / 8.22 |
| 256 × 8 | 6.12 | 11.00 | 4.57 / 4.72 | 8.25 / 8.51 |
| 512 × 8 | 6.08 | 11.89 | 4.86 / 5.01 | 8.80 / 9.06 |

Worst case is SS 4.5V 125 °C except on the 512 × 8, whose databook row repeats 11.8901 in both the SS/-40 °C and FF/-40 °C columns — that looks like a transcription error upstream, so confirm against the `.lib` before budgeting against it. Either way, a ~10–12 ns access on the slow corner caps a single-cycle SRAM path around 85–100 MHz, well above where GF180 logic closes.

The 1.8V family is dramatically slower — clock-to-Q on the 512 × 8 runs 17–41 ns depending on corner, against 4.9–9.1 ns at 5V. Do not size a low-voltage design from the 5V numbers.

### Views and corners

Each macro ships `.v`, `.lef`, `.gds`, `.cdl`, plus 15 `.lib` files on exactly the same corner grid as the standard cells (`{ss,tt,ff}_{n40C,025C,125C}_{1v62…5v50}`), so memory and logic can share MMMC views in [[Timing Closure]] without re-deriving corners.

### Integration notes

- **Power pins land on Metal3.** If the core straps run on Metal4, the PDN must bridge Metal3 → Metal4 explicitly or LVS will report the macro floating.
- Macros are hard blocks: place them during [[Floorplanning]], not [[Placement]], and add halos plus routing blockages over the footprint.
- The `CLK` pin is a heavy load — 297 fF at 5V on the 512 × 8, roughly 90× a `dffq_1` clock pin. Budget for it in [[Clock Tree Synthesis]] rather than letting CTS discover it.

---

# References

- [GF180MCU PDK — Digital Libraries](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/Digital.html)
- [GF180MCU PDK — IPs / Macros](https://gf180mcu-pdk.readthedocs.io/en/latest/IPs/ips.html)
- [`gf180mcu_fd_io` datasheet](https://gf180mcu-pdk.readthedocs.io/en/latest/IPs/IO/gf180mcu_fd_io/index.html)
- [`gf180mcu_fd_ip_sram` datasheets](https://gf180mcu-pdk.readthedocs.io/en/latest/IPs/SRAM/gf180mcu_fd_ip_sram/index.html)
- [7-track standard cells databook](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/standard_cells/gf180mcu_fd_sc_mcu7t5v0/index.html)
- [9-track standard cells databook](https://gf180mcu-pdk.readthedocs.io/en/latest/digital/standard_cells/gf180mcu_fd_sc_mcu9t5v0/index.html)
- [PDK repository](https://github.com/fossi-foundation/gf180mcu-pdk)
- [Library naming scheme](https://gf180mcu-pdk.readthedocs.io/en/latest/open-source-pdks/naming.html)
