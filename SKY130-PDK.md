# SKY130 PDK

Reference for the SkyWater SKY130 open-source PDK as it applies to our [[Physical Design]] flow. Source of truth is the upstream documentation at [skywater-pdk.readthedocs.io](https://skywater-pdk.readthedocs.io/en/main/index.html); this page summarizes what a designer needs before starting [[Floorplanning]]. The companion page for our other target process is [[GF180MCU PDK]].

---

# 1. Introduction

SKY130 is a mature 180nm–130nm hybrid process developed by Cypress Semiconductor and now offered as a foundry technology by SkyWater. It is the 8th generation SONOS technology node at 130nm, released as an open-source PDK under Apache 2.0 and maintained at [google/skywater-pdk](https://github.com/google/skywater-pdk).

The process name decodes as:

| Element | Meaning |
|---|---|
| `p` (penta) | 5 levels of metal |
| `i` | Inductor or inductor-capable |
| `r` | Poly resistor |
| `s` | SONOS shrunken cell |
| `10R` | Supports 10V regulated supply |

> **Status: experimental preview / alpha.** The upstream docs are explicit that while the underlying process has shipped commercial volume, the *open-source* PDK is not intended for production. It is meant for test chips and initial design verification, and that is not guaranteed either.

## Versioning

Every library carries its own version, formatted `vX.Y.Z-AAA-gHHHH`, recoverable with `git describe` in the library repository:

| Field | Meaning |
|---|---|
| `X` | Milestone: **0** = alpha (not fully qualified), **1** = beta (qualified, not hardware verified), **2** = production (qualified and hardware verified) |
| `Y` / `Z` | Major / minor release |
| `AAA` | Commit count since the tag |
| `gHHHH` | Commit short hash |

Every standard cell library currently sits at `v0.x` — milestone 0, alpha. Pin the version per library; they do not move together.

## Library naming

```text
<process>_<source>_<type>[_<name>]

sky130 _ fd _ sc _ hd
   │     │    │    └── library name: high density
   │     │    └─────── type: sc = digital standard cells
   │     └──────────── source: fd = SkyWater foundry
   └────────────────── process — always sky130
```

Sources: `fd` (SkyWater foundry), `ef` (Efabless), `osu` (Oklahoma State). Types: `pr` (primitives), `sc` (standard cells), `bd` (build space), `io` (IO and periphery), `xx` (miscellaneous).

> **Docs errata:** the naming table gives `bd` for build space, but the actual libraries — and the rest of the documentation — use `sp` (`sky130_fd_sp_sram`, `sky130_fd_sp_flash`). GF180MCU's naming page has the same inconsistency in the opposite direction: it documents `sp` and ships `gf180mcu_fd_bd_sram`. Do not derive a library name from the naming table alone.

## Process basics

| Parameter | Value |
|---|---|
| Drawn grid | 0.005 µm |
| Metal levels | 5 (`li1`, `met1` – `met5`) plus local interconnect |
| Core supply | 1.8V nominal |
| High-voltage domain | 3.3V nominal (5.5V characterized) |
| Available devices | 1.8V / 3.0V / 5.0V FETs, native and low-VT / high-VT variants, 10V–20V drain-extended devices |

Note the local interconnect layer (`li1`) below `met1`. It has no analogue in GF180 and is a real resource for intra-cell and short local routing, but its sheet resistance is roughly 100× `met1` — see section 4.5.

---

# 2. Digital Libraries

SKY130 ships **seven** foundry standard cell libraries, distinguished by drive/leakage tradeoff rather than by track height alone. Unlike GF180MCU's two libraries, these do *not* share a cell list — cell counts, function sets, and available drive strengths differ per library.

| Library | Focus | Site | Height | Pitch | Families | Cells | Corners | Nominal |
|---|---|---|---|---|---|---|---|---|
| `sky130_fd_sc_hd` | High density | `unithd` | 2.72 µm | 0.46 µm | 163 | 437 | 16 | `tt_025C_1v80` |
| `sky130_fd_sc_hdll` | High density, low leakage | `unithd` | 2.72 µm | 0.46 µm | 112 | 332 | 11 | `tt_025C_1v80` |
| `sky130_fd_sc_hs` | High speed | `unit` | 3.33 µm | 0.48 µm | 150 | 390 | 21 | `tt_025C_1v80` |
| `sky130_fd_sc_ms` | Medium speed | `unit` | 3.33 µm | 0.48 µm | 151 | 390 | 17 | `tt_025C_1v80` |
| `sky130_fd_sc_ls` | Low speed | `unit` | 3.33 µm | 0.48 µm | 154 | 397 | 19 | `tt_025C_1v80` |
| `sky130_fd_sc_lp` | Low power | `unit` | 3.33 µm | 0.48 µm | 186 | 733 | 14 | *none* |
| `sky130_fd_sc_hvl` | High-voltage level shifters | `unithv` | 4.07 µm | 0.48 µm | 56 | 69 | 57 | `tt_025C_3v30` |

Counts are from the library repositories (`cells/` subdirectories and per-cell `.lef` files), not from the documentation, which does not publish them.

> **The docs list only five.** The libraries page names `hd`, `hdll`, `hs`, `ls`, and `ms`. `lp` and `hvl` are released and populated in the repository but absent from that page. Do not treat the documentation list as the inventory.

Each library also defines a **double-height site** (`unithddbl`, `unitdbl`, `unithvdbl`) for taller cells within the same rows.

## Shared characteristics

**Views per cell**

| Format | Use |
|---|---|
| `.lef` / `.magic.lef` | Abstract for place and route |
| `.gds` | Layout |
| `.cdl` / `.spice` | Netlists for LVS and simulation |
| `.v` | Simulation — `functional`, `behavioral`, `blackbox`, `symbol`, `specify`, each with a `.pp` power-pin variant |
| `.lib.json` | Timing and power, one per corner |
| `.netlist.tsv`, `.svg` | Netlist table and rendered symbol/schematic |

> **Timing ships as JSON, not Liberty.** The source repositories carry `.lib.json` per corner; Liberty `.lib` files are *generated* from that JSON by the PDK build. If you are consuming the raw repos rather than a packaged distribution, you have a build step before STA.

**Corner naming** follows `<process>_<temp>_<voltage>`, e.g. `ss_n40C_1v28`, `ff_100C_1v95`, `tt_025C_1v80`. Extra suffixes appear on some corners:

| Suffix | Meaning |
|---|---|
| `_ccsnoise` | Includes CCS noise data |
| `_pwrlkg` | Includes power/leakage data |
| `_lv1v80`, `_lowhv1v65` | Secondary supply operating point (`hvl` dual-rail cells) |
| `hvss_lvff`, `hvff_lvss` | Split process corner across the HV and LV domains (`hvl`) |

**Cell naming**

```text
sky130_fd_sc_hd__dfxtp_2
                  │     └── drive strength
                  └──────── function
```

---

## 2.1 High Density — `hd`

The default for area-driven digital. 2.72 µm rows on the `unithd` site with a 0.46 µm pitch, the shortest and narrowest of the set. 163 families / 437 cells, the second-largest inventory.

16 corners spanning 1.28V – 1.95V at -40 °C and 100 °C, including `_ccsnoise` variants at `ff_n40C_1v95` and `ss_n40C_1v60`. This is the library with the widest tool support in the open-source flow and the one to start from unless you have a specific reason not to.

## 2.2 High Density Low Leakage — `hdll`

Same `unithd` site and 2.72 µm row height as `hd`, so the two are row-compatible, but a **smaller function set** — 112 families / 332 cells against 163 / 437. Trades speed for static power.

11 corners, the sparsest coverage of the 1.8V libraries. Because it shares rows with `hd`, `hdll` is the natural source for leakage-driven swaps in a design otherwise built from `hd` — but confirm the cell you want exists before planning around it.

## 2.3 High Speed — `hs`

3.33 µm rows on the `unit` site, 0.48 µm pitch. 150 families / 390 cells.

21 corners — the broadest voltage sweep of any 1.8V library, with `tt_025C` characterized at 1.20, 1.35, 1.44, 1.50, 1.62, 1.68, 1.80, 1.89, and 2.10V, plus 150 °C points. If a block needs voltage-scaling studies, this is the only library with the corner grid to support them.

## 2.4 Medium Speed — `ms`

3.33 µm `unit` rows. 151 families / 390 cells — effectively the same inventory as `hs` at a different speed/power point. 17 corners, including `_pwrlkg` variants at `ff_085C_1v95`, `ff_100C_1v95`, and `ff_n40C_1v95`.

## 2.5 Low Speed — `ls`

3.33 µm `unit` rows. 154 families / 397 cells, 19 corners. Some corners carry `dest`/`ka` suffixes denoting alternate well-bias conditions.

## 2.6 Low Power — `lp`

3.33 µm `unit` rows. **186 families / 733 cells** — by far the largest library, roughly 4 cells per family against ~2.5 elsewhere, meaning a much finer drive-strength ladder.

> **`lp` has no typical corner.** The repository ships 14 corners, all `ff` or `ss` — there is no `tt` liberty at all. Voltage points are also unusual: 1.55, 1.56, 1.60, 1.65, 1.76, 1.95, 2.05, and 3.15V. Any flow that defaults to a `tt` view for placement or synthesis will fail on this library until you pick an explicit corner.

## 2.7 High Voltage Level — `hvl`

The level-shifter and high-voltage-interface library. 4.07 µm rows on the `unithv` site — the tallest — and only 56 families / 69 cells, because it is an interface library rather than a general-purpose one.

Nominal corner is `tt_025C_3v30`, not 1.8V. It carries **57 corners**, more than the other six libraries combined, because its cells straddle two supplies and each corner must specify both:

- Single-rail: `ss_100C_1v65`, `tt_025C_3v30`, `ff_n40C_5v50`, up to 5.50V
- Dual-rail: `tt_025C_3v30_lv1v80`, `ff_100C_5v50_lowhv1v65_lv1v95` — the `lv`/`lowhv` suffixes give the low-voltage domain operating point
- Split-process: `hvss_lvff_*` and `hvff_lvss_*`, where the HV and LV domains sit at opposite process corners simultaneously

Those split corners are the ones that matter. A level shifter can be functionally correct at every same-corner PVT point and still fail when the two domains skew apart, so a design crossing supplies must sign off on `hvss_lvff` and `hvff_lvss`, not just `ss`/`tt`/`ff`.

---

## Choosing between them

- **Do not mix libraries with different sites in a block.** `hd`/`hdll` (2.72 µm) and the `unit` group (3.33 µm) and `hvl` (4.07 µm) define incompatible rows. `hd` and `hdll` *are* mutually compatible, as are `hs`/`ms`/`ls`/`lp` among themselves.
- **Start with `hd`.** Densest, best-supported, complete corner set.
- **`hdll`** for leakage-driven swaps inside an `hd` design.
- **`hs`** when you need voltage scaling data or raw speed and can afford 22% taller rows.
- **`hvl`** only at supply boundaries — it is not a general logic library.
- The tech LEF, the corner set, and the extraction rules must all come from the same library.

---

# 3. IPs / Macros

This is where SKY130 differs most sharply from [[GF180MCU PDK]]: the foundry IO library is real, and there is **no foundry SRAM macro at all**.

---

## 3.1 I/O Library

`sky130_fd_io` — SkyWater-provided IO and periphery cells, currently at v0.2.1.

> The upstream **Known Issues** page still says this library "is currently empty, only a placeholder is currently provided." That is stale — the repository ships GDS, LEF, Verilog, and documentation for the full set. Check the repo, not the issues page.

### Contents

| Group | Cells |
|---|---|
| GPIO | `top_gpiov2`, `top_gpio_ovtv2` |
| Special IO | `top_sio`, `top_sio_macro`, `top_refgen`, `top_refgen_new` |
| Power / ground pads | `top_power_hvc_wpad`, `top_power_hvc_wpadv2`, `top_power_lvc_wpad`, `top_ground_hvc_wpad`, `top_ground_lvc_wpad` |
| Reset | `top_xres4v2` |
| Overlays | `corner_bus_overlay`, `overlay_gpiov2`, and `overlay_{vccd,vdda,vddio,vssa,vssd,vssio}_{hvc,lvc}` |

The library also includes the ESD clamps, diodes, and trigger circuits needed to close an IO ring, plus test pads, analog pads, and VDDIO/VDDD power detectors.

### Buffer variants

| Cell | Distinguishing feature |
|---|---|
| `gpio` | Base GPIO; single-ended input configurable for LVTTL or CMOS/I2C |
| `gpiov2` | Better electrical performance; Rx handles 1.8V signaling when the IO supply is not 1.8V |
| `gpio_ovtv2` | Fully I2C compliant, over-voltage tolerant, selectable trip point with reference generator |
| `sio` | Regulated high output level, differential input buffer, hot-swap and over-voltage tolerant |

All buffers configure as input, output, or bidirectional, and support multiple drive modes: open drain high/low, strong/weak pull up/down, and High-Z.

### Design metrics

| Parameter | Value |
|---|---|
| Supply operating range | 1.71V – 5.5V continuous |
| Output Fmax | 33 MHz (active and deep sleep) |
| Single-ended input Fmax | 66 MHz |
| Power domains | 5 |
| Power modes | Active, Hibernate, Deep Sleep, Stop |
| Simulation temperature | -40 °C to 100 °C |
| Simulated IO / analog supply | 1.65V – 5.5V |
| Simulated LV digital supply | 1.60V – 1.95V |
| VDDD / VDDIO detector trip point | 0.7V – 1.5V |

`sio` differential input buffer, by supply:

| | 2.0V | 3.3V | 5.0V |
|---|---|---|---|
| Quiescent current | 0.23 mA | 0.25 mA | 0.27 mA |
| ICC @ Fmax | 0.35 mA | 0.40 mA | 0.50 mA |
| Voltage trip point | Vinref ±200 mV | | |

**33 MHz output is the number to design to.** It is well below the frequency the core logic can reach, so any off-chip interface needs its rate budgeted against the pad, not the core — see [[Design Constraints]].

The low-power modes are a genuine feature and a genuine hazard: Hibernate latches the previous state, Deep Sleep still allows I2C traffic, and Stop retains IO state when the LV supply is gone. Each implies pad control signals that must be driven from an always-on domain.

---

## 3.2 Memory

**There is no foundry SRAM macro in SKY130.** The documentation lists two build space libraries:

| Library | Status |
|---|---|
| `sky130_fd_sp_sram` | Placeholder — contents to be released at a future date |
| `sky130_fd_sp_flash` | Placeholder — contents to be released at a future date |

Neither is present in the PDK's `libraries/` directory. Build space libraries are intended to be consumed by memory compilers and built into larger macros, with relaxed design rules for higher density — but the components are not published.

This is a hard planning constraint and the single biggest difference from GF180MCU, which ships four ready-to-place single-port macros. On SKY130 any on-chip memory has to come from a generator (OpenRAM and similar produce SKY130 macros) or be built from standard cell flops, and either path puts the timing, area, and verification burden on us rather than on the foundry.

---

## 3.3 Primitives and third-party libraries

| Library | Notes |
|---|---|
| `sky130_fd_pr` | Foundry primitive devices — the main device library |
| `sky130_fd_pr_reram` | ReRAM devices |
| `sky130_fd_pr_rf` | **Reference only** — new designs should use `rf2` |
| `sky130_fd_pr_rf2` | Current RF device library |
| `sky130_ef_io` | Efabless IO cells — listed as a placeholder |
| `sky130_osu_sc` | Oklahoma State standard cells — empty placeholder |

---

# 4. Physical Verification

The SKY130 design rules are published as a browsable rule set rather than a single design manual: background, masks, criteria and assumptions, layer definitions, a summary of key periphery rules, the full periphery rules indexed by layer, WLCSP rules, high-voltage rules, antenna rules, RC extraction, device details, and error messages.

Two structural things to know before reading any of it.

**Rules are tagged by process flow.** Individual rules carry flags — `AL`, `CU`, `RR`, `NC`, `P`, `A` — marking which mask set or check class they apply to. The aluminium and copper BEOL flows have *different* width, spacing, density, and slotting rules for the same layer. A rule that looks contradictory is usually two flows in one table.

**Some rules cannot be checked automatically.** The verification section states plainly that certain design rules are not verifiable with the supplied decks, are marked as such in the rule documentation, and must be manually verified. As with GF180, a clean DRC run is necessary but not sufficient.

---

## 4.1 Layout ground rules

| Rule | Value |
|---|---|
| Drawn grid | 0.005 µm |
| Approximate scale factor for R32 data | 0.3 |

---

## 4.2 BEOL geometry

Minimum width, spacing, and area by layer:

| Layer | Width | Space | Min area |
|---|---|---|---|
| `li1` | 0.17 µm | 0.17 µm | 0.0561 µm² |
| `met1` | 0.14 µm | 0.14 µm | 0.083 µm² |
| `met2` | 0.14 µm | 0.14 µm | 0.0676 µm² |
| `met3` | 0.30 µm | 0.30 µm | 0.240 µm² |
| `met4` | 0.30 µm | 0.30 µm | 0.240 µm² |
| `met5` | 1.60 µm | 1.60 µm | — |

Cut layers:

| Layer | Size |
|---|---|
| `licon` | 0.17 µm |
| `mcon` | 0.17 µm |
| `via` | 0.15 µm (AL) / 0.18 µm (CU) |
| `via2` | 0.20 µm (PLM) / 0.28 µm (TNV) / 0.80 µm (S8TM) |
| `via3` | 0.20 µm |
| `via4` | 0.80 µm |

`met3` CD depends on the metal-3 mask option: 0.30 µm for PLM, 0.36 µm for TLM, 0.80 µm for S8TM. The summary tables and the per-layer rules quote different numbers for this reason, not because one is wrong.

`li1` carries an unusual constraint: **maximum length-to-width ratio of 10** for LI without a `licon` or `mcon` (`li.2`). Long unstrapped LI runs are illegal regardless of how much room there is.

The jump from `met2` (0.14 µm) to `met3` (0.30 µm) and again to `met5` (1.60 µm) is steep. Treat `met1`/`met2` as signal layers, `met3`/`met4` as the coarse grid, and `met5` as power only.

---

## 4.3 Density and slotting

Two separate regimes, depending on flow:

| Check | Rule | Limit | Window | Step |
|---|---|---|---|---|
| Min oxide pattern density (AL/RR) | `m1.pd.1` – `m1.pd.2b` | ≥ 70% | 700 µm | 70 µm |
| Max pattern density (CU) | `m1.13` – `m1.14a` | ≤ 77% | 50 µm | 25 µm |

The same pair applies to `met2`, `met3`, and `met4` (`m2.pd.1`/`m2.13`, and so on). For `met4` the max-density check excludes areas overlapping `pdm`.

The minimum-density check has an additional trigger condition: it flags when an entire 700 × 700 µm window is covered by waffle-drop *and* density in that window is below 70%.

**Slotting:**

| Rule | Constraint |
|---|---|
| `m1.12` / `m2.12` / `m3.12` | Add slots and remove vias/contacts if the metal is wider than 3.2 µm |
| `m1.11` / `m2.11` / `m3.11` | Max width after slotting: 4.0 µm |
| `m4.11` | Max `met4` width: 10.0 µm |

A 3.2 µm slotting threshold is aggressive by the standards of a 130nm PDN. Wide straps will need slots, and the vias must come out of the slotted regions — plan the strap pitch in [[Power Planning]] around this rather than discovering it at [[Signoff]].

---

## 4.4 Antenna rules

The ratio checked is the **Etch Gate Area Ratio**:

```text
EGAR = (EA / A_gate) − K × AntennaDiode_area − diode_bonus
```

where `EA` is the etched area — contact/via area for horizontal checks, sidewall area (perimeter × final layer thickness) for vertical checks. The layout must satisfy `EGAR ≤ MAX_EGAR`. The diode bonus applies once any diode is present, regardless of its size.

| Rule | Check | Orientation | FLT | MAX_EGAR | K | Diode bonus |
|---|---|---|---|---|---|---|
| `poly.1` | Poly perimeter / gate | Vertical | 0.180 | 50 | — | — |
| `licon.1` | Licon area / gate | Horizontal | — | 3 | — | — |
| `li.1` | LI perimeter / gate | Vertical | 0.100 | 75 | 450 | — |
| `mcon.1` | Mcon area / gate | Horizontal | — | 3 | 18 | — |
| `met1.1` | Met1 perimeter / gate | Vertical | 0.350 | 400 | 400 | 2200 |
| `via.1` | Via area / gate | Horizontal | — | 6 | 36 | — |
| `met2.1` | Met2 perimeter / gate | Vertical | 0.350 | 400 | 400 | 2200 |
| `pad.1` | Via2 area / gate | Horizontal | — | 6 | 36 | — |
| `indm.1` | Met3 perimeter / gate | Vertical | 4.000 | 400 | 400 | 2200 |

Translated into practical limits for a 1 µm² gate:

| Structure | Without diode | With a 1 µm² diode |
|---|---|---|
| Max poly length | 135 µm | n/a |
| Max licon count | 103 | n/a |
| Max LI length | 370 µm | 2620 µm |
| Max mcon count | 103 | 726 |
| Max met1 length | 570 µm | 4280 µm |
| Max via count | 266 | 1866 |
| Max met2 length | 570 µm | 4280 µm |
| Max pad via count | 4 | 29 |
| Max met3 length | 45 µm | 370 µm |

Two consequences worth internalizing. **Poly and licon cannot be fixed with a diode** — there is no K or bonus for them, so those violations must be fixed geometrically. And **met3 is the tight one**: 45 µm without a diode against 570 µm on met2, because of its 4.0 µm final layer thickness. A long met3 run over a gate is the violation you will actually hit.

Two special devices are defined:

- `pAntennaShort` — a p+ tap contact shorting to substrate ground. Antenna rules are **not checked** for features connected to one.
- `AntennaDiode` — a reverse-biased diode whose leakage discharges the interconnect.

Neither is subject to LVS and **neither may appear in the schematic**. That is the opposite of the usual convention and will produce LVS mismatches if you netlist them.

---

## 4.5 Parasitics

Sheet resistances and per-cut resistances used by extraction:

| Layer | Resistance |
|---|---|
| Poly | 48.2 Ω/sq |
| Local interconnect (`li1`) | 12.8 Ω/sq |
| `met1` / `met2` | 0.125 Ω/sq |
| `met3` / `met4` | 0.047 Ω/sq |
| `met5` | 0.029 Ω/sq |
| N-diffusion / P-diffusion | 120 / 197 Ω/sq |
| Nwell | 1700 Ω/sq |

| Cut | Resistance |
|---|---|
| `licon` | 15 Ω |
| `mcon` | **152 Ω** |
| `via` | 4.5 Ω |
| `via2` / `via3` | 3.41 Ω |
| `via4` | 0.38 Ω |

Two numbers dominate everything else here. **`li1` is ~100× the sheet resistance of `met1`** — usable for local connections, ruinous for anything long. And **`mcon` is 152 Ω per cut**, an order of magnitude worse than `licon` and 30× worse than `via`. Every `li1`→`met1` transition costs real delay; single `mcon` connections on a timing-critical or current-carrying net should be doubled up.

Extraction rules also note that no capacitance is extracted from contacts, and that gate-to-diff capacitance between poly and diff is not extracted.

---

## 4.6 Tooling status

| Deck | Tool | Status |
|---|---|---|
| DRC | Magic | Ready (techfile, hand-written) |
| DRC | Mentor Calibre | In progress — SVRF decks generated from documentation |
| LVS | Magic | Ready |
| LVS | Netgen | Ready |
| LVS | Mentor Calibre | In progress |
| PEX | Magic / KLayout / Calibre | Documented as sections, pages are stubs |
| GDS generation | Magic | Ready |
| LEF abstracts | Magic | Ready — generated from GDS |
| Liberty | — | Ready — generated from JSON |
| Cadence Virtuoso | — | Missing OpenAccess views, PCells, seal ring, SKILL scripts |

The upstream `verification/drc/*`, `verification/lvs/*`, `verification/pex/*`, `digital/openroad`, and `digital/innovus` pages are all TODO stubs. The decks exist and work — Magic and Netgen are the supported path — but the documentation for driving them does not. Budget for that.

Known gaps called out upstream: Virtuoso support requires files not yet released (available from SkyWater under NDA), and Calibre decks are likewise unreleased.

---

# References

- [SkyWater SKY130 PDK documentation](https://skywater-pdk.readthedocs.io/en/main/index.html)
- [Libraries and naming](https://skywater-pdk.readthedocs.io/en/main/contents/libraries.html)
- [Process background](https://skywater-pdk.readthedocs.io/en/main/rules/background.html)
- [Periphery design rules](https://skywater-pdk.readthedocs.io/en/main/rules/periphery.html)
- [Antenna rules](https://skywater-pdk.readthedocs.io/en/main/rules/antenna.html)
- [Parasitic extraction](https://skywater-pdk.readthedocs.io/en/main/rules/rcx.html)
- [Known issues](https://skywater-pdk.readthedocs.io/en/main/known_issues.html)
- [PDK repository](https://github.com/google/skywater-pdk)
- [[GF180MCU PDK]] — the other target process
