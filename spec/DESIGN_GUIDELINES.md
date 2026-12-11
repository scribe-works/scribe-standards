# Scribe Standards Design Guidelines

## 1. Philosophy: Bottom-Up, Not Top-Down
- **Zero Speculative Bureaucracy:** Only promote a rule into `layers/` after it has proven useful in real projects. Experimental rules belong in a private sandbox first.
- **No Straitjackets:** Project-specific requirements always override global standards.
- **Feedback Loop (Post-1.0.0 Flashback):** Once a project reaches `v1.0.0`, it operates autonomously using its local guidelines. Revisit `scribe-standards` only to log recurring friction (rule bugs) or sync upstream improvements.

## 2. Prompt-Scribe Compatibility (Composable Markdown)
- Every file in `layers/` must be self-contained and use clean, predictable Markdown heading hierarchy (`#` / `##` / `###`) so `prompt-scribe` can compose multiple layers into a single flat project `DESIGN_GUIDELINES.md` without structural collisions.
- Keep layer files concise: LLM context is finite. Avoid verbose examples where idiomatic rules suffice.

## 3. Repository Standards
- **Language & Encoding:** Public files in English, saved as **UTF-8 without BOM**.
- **Commits:** Atomic [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`).