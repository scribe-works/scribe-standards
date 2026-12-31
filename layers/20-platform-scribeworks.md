---
name: std-layer-20-platform-scribeworks
description: "Layer 2 ScribeWorks platform contract: ecosystem separation (envscribe, prompt-scribe, scribe-standards), CLI-first mutations, and DevDrive zone semantics."
layer: L4
---

# ScribeWorks Ecosystem Contract (Layer 2 - Optional)

## 1. Ecosystem Separation
- **`envscribe`:** OS environment, DevDrive topology (`Tools`, `Cache`, `Vault`), Junctions, EnvVars.
- **`prompt-scribe`:** Composable Markdown/Jinja assembler for agent instructions and layered guidelines.
- **`scribe-standards`:** Layered engineering rules and project templates.

## 2. CLI & Agent Conventions
- Provide `SKILL.md` for every ecosystem tool and keep it synchronized with CLI changes.
- Prefer CLI-first deterministic mutations over manual config editing by AI agents.
- Respect `DEVDRIVE_STANDARD.md` zone semantics when storing tools, caches, and projects on Windows workstations.