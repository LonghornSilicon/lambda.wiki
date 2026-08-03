# Power Planning

Power planning builds the **power distribution network (PDN)** — the metal that carries VDD and VSS from the pads to every transistor on the die. It happens right after [[Floorplanning]] and before [[Placement]], because the grid consumes routing resource that later stages must design around.

Get it wrong and the symptoms appear much later: cells that switch slower than their Liberty models promise, timing that won't close no matter how much you optimize, or metal that fails in the field.

---

# Objectives

- **Deliver voltage** — every cell sees close to nominal VDD under worst-case switching
- **Survive current** — metal wide enough that electromigration doesn't erode it over the product lifetime
- **Spend metal wisely** — every strap is routing resource [[Routing]] can't use
- **Support power domains** — switchable regions, isolation, level shifters
- **Stay verifiable** — the grid must pass rail analysis and LVS

---

# Where It Fits

```mermaid
flowchart LR
    A[Floorplanning] --> B[Power Planning]
    B --> C[Placement]
    C --> D[CTS]
    D --> E[Routing]
    E --> F[Rail analysis<br/>+ signoff]
    F -.->|IR violations| B
    style B fill:#2d6a9f,color:#fff
```

The dashed line matters: IR drop isn't truly known until placement and routing are done and real switching activity is available. Early PDN work is an educated guess that gets validated late.

---

# The Core Physics

**IR drop.** Current through resistance creates a voltage drop: `V_drop = I × R`. A cell at the far end of a resistive path sees less than nominal VDD, and its delay grows — roughly 1% VDD loss costs a bit more than 1% speed. Budget is typically **≤ 5% of VDD** total (static + dynamic).

**Electromigration (EM).** Sustained current density physically moves metal atoms, eventually opening the wire. Lifetime follows Black's equation — it depends steeply on current density and temperature. This is why wide straps exist even where IR drop alone wouldn't require them.

**Why a grid, not a tree.** A mesh gives every cell many parallel paths to the supply. Parallel resistance drops fast, and a mesh is robust — one blocked route doesn't starve a region. This is why PDNs are built as regular grids rather than optimized tree structures.

---

# PDN Structure

| Element | Layer | Purpose |
|---|---|---|
| **Follow-pin rails** | M1 | Horizontal VDD/VSS rails inside each standard cell row |
| **Straps / stripes** | Mid metal (M4–M6) | Vertical and horizontal grid distributing power across the core |
| **Power rings** | Upper metal | Surround the core; collect from pads and feed the straps |
| **Macro rings** | Varies | Local rings around SRAMs and hard IP |
| **Trunks** | Top thick metal | Low-resistance highways from pads to rings |
| **Vias / via stacks** | All | Connect the layers — often the real resistance bottleneck |

Rows alternate orientation so adjacent rows **share** VDD and VSS rails — that's why standard cell rows are flipped.

**Why upper metal carries power:** top layers are thick, so their sheet resistance is far lower. Lower layers are thin and resistive — fine for local rails, useless for global distribution.

---

# Cadence Innovus Flow

```tcl
# 1. Connect logical power to physical nets
connect_global_net VDD -type pg_pin -pin_base_name VDD -all
connect_global_net VSS -type pg_pin -pin_base_name VSS -all

# 2. Core ring — collects from the pads
add_rings -nets {VDD VSS} -type core_rings -follow core \
          -layer {top M6 bottom M6 left M5 right M5} \
          -width 5 -spacing 2 -offset 2

# 3. Macro rings — local supply for SRAMs
add_rings -nets {VDD VSS} -type block_rings \
          -around each_block -layer {top M4 bottom M4 left M3 right M3} \
          -width 2 -spacing 1

# 4. The mesh — the main grid
add_stripes -nets {VDD VSS} -layer M5 -direction vertical \
            -width 2 -spacing 2 -set_to_set_distance 40 \
            -start_from left
add_stripes -nets {VDD VSS} -layer M6 -direction horizontal \
            -width 2 -spacing 2 -set_to_set_distance 40

# 5. Standard cell rails
route_special -connect core_pin -nets {VDD VSS}

# 6. Check
verify_power_via
report_power
```

**What the key options mean:**
- `-width` — strap width. Wider = lower resistance, better EM, but more blocked routing.
- `-set_to_set_distance` — grid pitch. Tighter = better IR, less routing left.
- `-direction` — straps alternate direction per layer, matching each layer's preferred routing direction.
- `route_special -connect core_pin` — drops the M1 follow-pin rails and vias into every row.

## Rail analysis

```tcl
set_pg_library_mode -power_grid_library {tech.cl}
set_rail_analysis_mode -method static
analyze_rail -type domain VDD
report_rail_results
```

Run **static** early (average current, quick) and **dynamic** later with a real activity file (`.vcd` or `.saif`) from [[Verification]] — dynamic catches the transient hotspots that static misses.

---

# The Central Tradeoff

More metal in the PDN means better IR drop and EM margin — and less routing resource for signals.

| Choice | Helps | Costs |
|---|---|---|
| Wider straps | IR, EM | Blocks more routing tracks |
| Tighter pitch | IR uniformity | Blocks more routing tracks |
| More layers in the grid | Lower total resistance | Fewer signal layers |
| Denser via stacks | Removes the usual bottleneck | Area and DRC pressure |

Typical starting point: PDN consumes roughly **20–30%** of the tracks on the layers it uses. Tune from rail analysis and congestion results, not from guesswork.

---

# Power Domains

Multi-voltage and power-gated designs add structure. Domains must be **contiguous physical regions** — decided back in [[Floorplanning]].

| Element | Role |
|---|---|
| **Power switch (header/footer)** | Gates supply to a shutdown domain |
| **Isolation cell** | Clamps outputs of an off domain to a safe value |
| **Level shifter** | Translates between voltage domains |
| **Always-on buffer** | Stays powered inside a gated region |
| **Retention flop** | Preserves state through shutdown |

Power intent is captured in **UPF (Unified Power Format)** and must match the physical implementation exactly — mismatches surface as LVS or connectivity failures at [[Signoff]].

---

# Metrics

| Metric | Typical target | How to improve |
|---|---|---|
| Static IR drop | ≤ 2–3% of VDD | Widen straps, tighten pitch, add vias |
| Dynamic IR drop | ≤ 5% of VDD total | Spread high-activity logic; add decap |
| EM current density | Within foundry limit | Widen straps and via arrays |
| PDN routing overhead | ~20–30% of tracks used | Balance against [[Routing]] congestion |
| Decap ratio | ~5–10% of core area | Add near high-switching regions |

---

# Common Problems

| Problem | Root cause | Fix |
|---|---|---|
| IR hotspot under compute array | High sustained switching in a small area | Locally densify straps; add decap; spread the array |
| Via-limited resistance | Grid looks fine but via stacks are sparse | Increase via count/arrays at every crossing |
| Congestion after PDN | Grid too dense for the metal stack | Reduce pitch or move straps to a higher layer |
| Floating power pins | Macro pins missed by `route_special` | `verify_power_via`; add explicit macro connections |
| LVS power mismatch | UPF and implementation disagree | Re-check domain boundaries and isolation placement |
| Passes static, fails dynamic | Static averages away the transients | Always run dynamic with a real activity file |

**Decoupling capacitance** deserves special mention: decaps are local charge reservoirs that supply instantaneous current so the grid doesn't have to. They're the standard fix for dynamic IR — cheap, and best placed near the switching that causes the problem.

---

# Best Practices

- Build the PDN **before** [[Placement]] — cells must be placed around the grid, not the reverse
- Run static rail analysis on the very first grid; don't wait for signoff to discover the topology is wrong
- Keep the grid **regular** — uniform pitch is easier to verify, debug, and hand off
- Check via count, not just strap width; vias are usually the actual bottleneck
- Reserve the core-to-IO margin at [[Floorplanning]] time for the ring
- Budget PDN track usage explicitly so [[Routing]] isn't surprised
- Get a real activity file from [[Verification]] — worst-case guesses are either wildly pessimistic or dangerously wrong

---

# Longhorn Silicon Notes

Lambda's power profile is unusual and worth planning for deliberately.

- **MatE is a sustained hotspot.** A systolic array at high utilization switches nearly every PE every cycle — dense, uniform, continuous current draw. This is exactly the dynamic IR case. Densify the grid over the MatE region and budget decap generously around it.
- **KV SRAM draws in bursts.** Memory access current is spiky and correlated across banks. Macro rings on every KVE bank, and decap near them.
- **Mixed precision changes the load.** The INT8/FP16 precision controller means power density shifts with mode — INT8 tiles switch more MACs per watt. Run rail analysis for **both** modes; the worst case may not be the one you expect.
- **Power gating candidates.** MatE during memory-bound phases, TIU when eviction is idle. If you implement gating, the domain boundaries must be contiguous regions fixed at [[Floorplanning]] — this cannot be retrofitted.

## Student tapeout notes

- **GF180MCU (SSCS Chipathon)** — few metal layers means the PDN and signal routing compete hard for the same resource. Start with a coarser grid than a modern-node instinct suggests, then tighten only where rail analysis demands it. Check pad count early: power pads are a real constraint on a shuttle slot.
- **Sky130** — good for iterating the PDN script; OpenLane exposes `FP_PDN_VPITCH`, `FP_PDN_HPITCH`, `FP_PDN_VWIDTH`, `FP_PDN_HWIDTH`, which map directly onto the `add_stripes` parameters above.
- **N16FFC** — FinFET current density limits are tighter and EM rules stricter. Assume the open-PDK grid will need rework for the private overlay; keep the PDN script parameterized so pitch and width are variables, not literals.
- **OpenROAD equivalent** — the `pdn` module builds the same structure from a config file. Same concepts, different syntax.

---

# References

- **Cadence *Innovus User Guide*, power planning and rail analysis chapters** — authoritative for every command above
- **Cadence *Voltus IC Power Integrity Solution* documentation** — the signoff-grade rail analysis tool in our chamber flow
- **Kahng, Lienig, Markov, Hu — *VLSI Physical Design*** — power distribution and reliability fundamentals
- **JEDEC / foundry EM design guides** — Black's equation and the current density limits you must actually meet
- **OpenROAD `pdn` module docs** — readable open-source PDN generation

---

*See also:* [[Floorplanning]] · [[Placement]] · [[Signoff]] · [[Physical Design]]
