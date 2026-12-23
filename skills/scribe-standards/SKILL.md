---
name: scribe-standards
description: Apply modular engineering standards and project scaffolding rules when initializing a new project, composing project guidelines, or auditing repository hygiene.
---

# Scribe Standards Agent Protocol

## Precedence (Override Order)
1. **Project-local rules** (highest priority — never break the project to satisfy a generic rule).
2. **Platform contract** (`layers/20-platform-scribeworks.md`, only for ScribeWorks ecosystem projects).
3. **Domain layer** (`layers/10-software.md` or `layers/10-hardware.md`, or both for hybrid devices).
4. **Core layer** (`layers/00-core.md`).

## Project Lifecycle Pipeline
1. **Bootstrap (Pre-1.0.0):**
   - Compose relevant `layers/*.md` into a single flat project `DESIGN_GUIDELINES.md` (via `prompt-scribe` if configured, or manually).
   - Keep `dist/` ignored if pre-compiled bundles are generated locally.
   - If the project requires OS/DevDrive environment setup (tools, caches, EnvVars), configure them via `envscribe` (`skills/envscribe/SKILL.md`).
2. **Autonomous Operation (Post-1.0.0):**
   - Rely on the project's local `DESIGN_GUIDELINES.md` and `SKILL.md` without pulling all upstream layers into context.
3. **Flashback & Rule Friction:**
   - If a standard rule blocks progress, override it in the project and record a friction note/issue for `scribe-standards` so systemic bad rules are pruned.
4. **Periodic Revision (Evolution):**
   - When a growing project hits a new domain or stage not covered at bootstrap, diff relevant upstream `layers/*.md` against the local `DESIGN_GUIDELINES.md` and cherry-pick only what resolves real friction.