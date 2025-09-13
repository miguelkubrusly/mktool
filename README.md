# README.md

# mktool

A personal **Python toolkit** — **modular**, **strongly typed**, and **plugin-extensible**.

> Status: **draft/planning** (no implementation yet).

## Objectives

- Provide a single CLI for daily utilities.
- Grow through **plugins**, keeping the core minimal and stable.
- Enforce **type contracts** and clear naming (English internally, PT-BR aliases in CLI).

## Initial Scope (high level)

- File operations, format conversions, date/time parsing, API requests, CLI aliases (PT-BR).

## Installation / Usage

```bash
# coming soon
pipx install mktool
mk --help
```

## Design Principles

- **Types first** (no public `Any`); descriptive errors instead of silent fallbacks.
- **Clear boundaries** between core, adapters, and CLI.
- **Plugins via entry points**, versioned by “major” contract.
- **Optional extras** for heavy dependencies.
- **Linux first**, with future MacOS/Windows support.

## Commit Convention

We follow the **Conventional Commits 1.0.0 spec** with small extensions:

- Optional gitmoji prefix.
- Generic scopes only (`core`, `cli`, `file`, `net`, `timebox`, …).
- Title max 50 chars, body lines max 72 chars.
- Breaking changes MUST use `!` or a `BREAKING CHANGE:` footer.

Examples:
```bash
:sparkles: feat(cli): add pt-BR alias resolution
fix(core): correct config loader default path
chore!: drop Python 3.11 support

BREAKING CHANGE: mktool now requires Python 3.12+
```

## Naming & Language

- **Official language**: English (package, modules, functions).
- **CLI aliases**: PT-BR commands for convenience (e.g., `mk file list` ↔ `mk arquivo listar`).

## License

MIT
