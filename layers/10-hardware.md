---
name: std-layer-10-hardware
description: "Layer 1 hardware/hybrid domain standards: schematics, PCB, firmware, CAD layout, and bring-up documentation."
layer: L4
---

# Hardware & Hybrid Domain Standards (Layer 1)

## 1. Repository Layout
Separate concerns cleanly for PCB, Firmware, and Mechanical CAD:
- `hardware/` — Schematics, PCB layout, BOM, Gerber/Pick-and-Place outputs.
- `firmware/` — Embedded source code (e.g., ESP32, MCU) and build configs.
- `mech/` — CAD sources, STEP, DXF, 3D-print/CNC toolpaths.
- `docs/` — Calculations, pinouts, bring-up checklists, test logs.

## 2. Bring-Up & Safety Invariants
- **ERC / DRC Gate:** Never export manufacturing files (Gerber/BOM) with unresolved ERC/DRC errors.
- **Power & High-Energy Bring-Up:** Document current-limited bench power settings, cold-switching constraints (e.g., unpowered bus/PCIe switching), and closed-loop motor/actuator limits (FOC/BLDC) before first power-on.
- **Revision Tagging:** Tie hardware revisions (`revA`, `revB`) explicitly to frozen schematics, BOM, and compatible firmware tags.