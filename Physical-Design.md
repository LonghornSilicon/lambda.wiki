# Physical Design

The Physical Design team is responsible for transforming the verified RTL into a manufacturable GDSII while meeting performance, power, area (PPA), and signoff requirements.

---

# Documentation

- [[Design Constraints]]
- [[Floorplanning]]
- [[Power Planning]]
- [[Placement]]
- [[Clock Tree Synthesis]]
- [[Routing]]
- [[Timing Closure]]
- [[Signoff]]
- [[Tapeout Checklist]]
- [[GF180MCU PDK]]
- [[SKY130 PDK]]

---

# Objectives

- Achieve timing closure at the target frequency
- Minimize area and power
- Meet all DRC/LVS requirements
- Produce tapeout-ready GDSII

---

# Flow Overview

```text
RTL
 ↓
Synthesis (Genus)
 ↓
Floorplanning
 ↓
Power Planning
 ↓
Placement
 ↓
Clock Tree Synthesis (CTS)
 ↓
Routing
 ↓
Post-Route Optimization
 ↓
Static Timing Analysis
 ↓
Physical Verification
 ↓
Tapeout (GDSII)
```

