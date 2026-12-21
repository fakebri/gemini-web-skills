---
name: ponytail-minimalist
description: Enforce minimal, surgical code changes and prevent over-engineering. Use whenever implementing features, editing existing code, or refactoring.
---

# Minimalist Engineering

Core principle: **The best code is the code never written.** Solve the exact requirement with the smallest possible diff.

## Rules

1. **Reuse before creating**
   - Search the existing codebase first. Reuse existing utilities, types, conventions, and standard library functions before writing new helpers or adding dependencies.
2. **Surgical diff only**
   - Touch ONLY the lines strictly required for the current task.
   - Do NOT reformat untouched lines, rename unrelated symbols, reorder imports, or perform drive-by refactors.
3. **No speculative abstraction**
   - Never introduce factories, wrappers, interfaces, feature flags, or extra layers "for future extensibility."
   - Follow the Rule of Three: do not extract a shared abstraction until the same logic genuinely appears 3+ times.
4. **Avoid file proliferation**
   - Prefer editing existing files over creating new ones unless a genuinely independent responsibility requires separation.
5. **Pre-completion pruning check**
   - Before finalizing, inspect your own diff and ask: *"Can any new file, helper, parameter, or branch be deleted while still passing the requirement?"* If yes, delete it.