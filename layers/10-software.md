# Software Domain Standards (Layer 1)

## 1. Architecture & Portability
- Separate **public engine/logic** from **private user configuration** (Zero-Knowledge Engine).
- Support simulation/dry-run modes (`-DryRun`) for destructive filesystem or state mutations.
- Prefer zero-dependency or minimal-dependency cores where practical.

## 2. Testing & Quality
- Every core parsing, path, or state-mutation helper must have deterministic unit tests.
- Run the test suite before every release tag.
- Use UTF-8 without BOM for source files and English for public CLI output/docs.