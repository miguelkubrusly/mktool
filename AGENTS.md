# AGENTS.md

## 🎯 Non-Negotiable Principles

`mktool` must be **precise, strongly typed, and robust**.  
Robustness does **not** mean dozens of fallbacks or vague heuristics. It means:

- **Strong typing** — no public API without explicit types.
- **Descriptive errors** — each exception must clearly state cause and context.
- **Simplicity** — less magic, fewer layers, no silent workarounds.
- **Well-crafted tests** — confirm contracts, not “lucky guesses”.

## 📐 Code Style

- Every **public function** must have a **PEP-257 docstring**:
  - Short summary.
  - Parameters and types.
  - Return value and raised exceptions.
- **Comments**: keep minimal. Code must be self-explanatory.
- **Naming**:
  - Avoid obscure acronyms.
  - Only allow **universally obvious abbreviations**: `pd` (pandas), `np` (numpy), `df`, `str`, `dir`.
  - Otherwise, prefer mid-length or even long names if it improves clarity.

## 🧩 Typing

- **Mandatory type hints** for all public functions and methods.
- Use **semantic aliases** (`FilePath`, `DirPath`, `DateStr`) from `core.typingx`.
- Return `Result[T,E]` or raise **specific exceptions** — no fragile mixed values.
- Prefer **immutable dataclasses** (`frozen=True, slots=True`) for data models.
- Use **Protocols** for extensibility instead of heavy inheritance.

## ⚖️ Philosophy

- **Precision > convenience**: never hide errors with silent defaults.
- **Clarity > brevity**: longer names are better than cryptic acronyms.
- **Tests > assumptions**: robustness comes from contracts, not patches.
- **Stability > speed**: a small, solid base is better than a fragile feature set.

---

This document is **mandatory**: contributions not aligned with these principles must be revised before merging.

## 🗂 Commit Message Convention

Commits in `mktool` MUST follow the **[Conventional Commits 1.0.0 specification](https://www.conventionalcommits.org/en/v1.0.0/)**:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Extensions for mktool
- A **gitmoji** MAY be used as a prefix (`:sparkles: feat(core): add typingx aliases`).
- Scopes SHOULD be generic (e.g. `core`, `cli`, `file`, `convert`).
- The **title MUST NOT exceed 50 characters**.
- The body MAY be used, but each line MUST NOT exceed 72 characters.
- `BREAKING CHANGE` footer MUST be uppercase, as per spec.

### Enforcement
- A `.githooks/commit-msg` hook validates messages locally.
- CI will also validate all commits before merge.
- Bots/agents (e.g. gitmind) MUST comply with the same rules.
