# CONTRIBUTING.md

Thanks for contributing to **mktool**!

---

## Commit Messages

We strictly follow **[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**.

### Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### mktool Extensions

- **Gitmoji** prefix MAY be used (`:bug: fix(core): correct parser`).
- **Scopes** SHOULD be generic (`core`, `cli`, `file`, `convert`, `net`, `timebox`).
- **Title** max 50 characters.
- **Body** optional, but each line max 72 characters.
- **Breaking changes** MUST be marked with `!` or a `BREAKING CHANGE:` footer.

### Examples

✅ Good:
```
:sparkles: feat(cli): add pt-BR alias resolution
fix(core): correct config loader default path
chore!: drop Python 3.11 support

BREAKING CHANGE: mktool now requires Python 3.12+
```

❌ Bad:
```
fix: really really really long line that breaks the 50 char limit
update stuff
```

---

## Local Hook

Activate the local commit-msg hook:

```bash
git config core.hooksPath .githooks
```

---

## Tests & Lint

- Run `ruff`, `mypy --strict`, and `pytest` before opening PRs.
- PRs failing type checks or commit convention will be blocked in CI.

