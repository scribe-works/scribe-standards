---
name: std-layer-00-core
description: "Layer 0 core engineering standards: documentation segregation, clean root, git hygiene, and scope discipline."
layer: L4
---

# Core Engineering Standards (Layer 0)

## 1. Documentation Segregation & Clean Root
- **Root (Entrypoints only):** Keep the repository root clean (`README.md`, `CONTRIBUTING.md`, `LICENSE`, `.gitignore`). `CONTRIBUTING.md` acts as a lightweight human router to `spec/` and test commands.
- **`SKILL.md` (Agent Contract):** Dense, zero-fluff CLI/protocol specification optimized for LLM priors (`OS -> Manifest`, `-DryRun` invariants).
- **`spec/` or `docs/` (pick ONE, never both):** Keep `DESIGN_GUIDELINES.md`, schemas, and domain specs nested under `docs/` (when project documentation already exists) or `spec/`, so the root stays clean without duplicating directories.

## 2. Version Control & Hygiene
- Use atomic **Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).
- Use **SemVer** tags (`v0.1.0` for early milestones, `v1.0.0` for stable contract).
- Keep generated artifacts, local caches, and private workstation configs out of public repositories via `.gitignore`.
- Never commit secrets, tokens, or hardcoded personal machine paths into public code.

## 3. Scope Discipline
- Define explicit **architectural boundaries** ("what this project will NOT do") before scaling features.
- Override any rule from this layer locally if it harms the project, and log the friction upstream.