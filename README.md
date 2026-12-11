# Scribe Standards

**Scribe Standards** is a modular, layered engineering rulebook and project-scaffolding specification used across standalone projects and the **ScribeWorks** ecosystem.

## Layer Architecture
Rules are composed from general to specific (compiled into project-local guidelines via `prompt-scribe` or manually):
1. **`layers/00-core.md`** — Universal engineering hygiene (Git, versioning, `README` vs `SKILL.md`, scope boundaries).
2. **`layers/10-software.md` / `10-hardware.md`** — Domain rules (Software CLI/tests vs PCB/Firmware/CNC safety & artifacts).
3. **`layers/20-platform-scribeworks.md`** — Optional ecosystem contract for ScribeWorks tools (`envscribe`, `prompt-scribe`).

## Core Principle
Standards evolve **bottom-up** from real project friction. If a rule slows down a specific project, override it locally and log feedback back to this repository.