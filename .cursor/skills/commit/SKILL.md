---
name: commit
description: Draft git commit messages following the Conventional Commits specification (type, scope, imperative description, optional body/footer). Use when the user asks to commit, write a commit message, review staged changes for commit, or mentions conventional commits, changelog, or semantic versioning.
---

# Commit

Write commit messages that are readable by humans and parseable by tools (changelogs, semver bumps).

Spec reference: https://www.conventionalcommits.org/

## When to apply

- User asks to **commit**, **draft a commit message**, or **review changes before commit**
- User mentions **conventional commits**, **changelog**, or **semantic versioning**
- Pair with the user's git safety rules: analyze `git status`, `git diff`, and `git log` before committing; never commit unless explicitly asked

## Message structure

```
<type>(<scope>)!: <description>

[optional body]

[optional footer(s)]
```

| Part | Required | Rules |
|------|----------|-------|
| **type** | Yes | Intent of the change — see types below |
| **scope** | No | Noun in parentheses — module or area affected |
| **!** | No | Before `:` when the commit introduces a **breaking change** |
| **description** | Yes | Short summary in **imperative mood** (`add`, not `adds`/`added`) |
| **body** | No | What and why — separate from subject with a blank line |
| **footer** | No | Metadata after a blank line — e.g. `Fixes #123` |

### Types (use the most specific fit)

| Type | Use for |
|------|---------|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `test` | Adding or updating tests |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `style` | Formatting, whitespace — no logic change |
| `chore` | Maintenance, deps, tooling — no src/test logic change |
| `build` | Build system or external dependencies |
| `ci` | CI/CD configuration |

Do not invent custom types unless the user requests them.

### Scopes for this repo

Prefer a scope when the change is localized:

| Scope | Area |
|-------|------|
| `swift` | `tests/Swift/` — MX messages, XSD, scripts |
| `amazon` | `tests/Amazon.com/` |
| `docs` | `Doc/` — glossaire, SWIFT docs |
| `sessions` | `sessions/manifests/` |
| `deps` | `requirements.txt`, Python packages |
| `ci` | GitHub Actions, automation |
| `agent` | `AGENT.md`, `.cursor/` skills and rules |

Omit scope when the change spans multiple areas or is repo-wide.

## Workflow

1. Run in parallel: `git status`, `git diff` (staged + unstaged), `git log -5 --format="%s"`
2. Identify **one logical change** per commit — split if unrelated changes are mixed
3. Pick **type** and **scope** from the tables above
4. Write **description** ≤ 72 chars, imperative, no trailing period
5. Add **body** only when the why is not obvious from the diff
6. Add **footer** only when referencing an issue (`Fixes #42`) or breaking-change notes
7. Present the draft to the user; commit only when explicitly requested

## Quality checks

- [ ] Subject line explains **what** changed, not **how** you feel about it
- [ ] Imperative mood: `add XSD validation`, not `added XSD validation`
- [ ] No vague subjects: avoid `update`, `fix stuff`, `wip`, `changes`
- [ ] Type matches the diff (docs change → `docs`, not `feat`)
- [ ] Breaking change marked with `!` and explained in body or footer

## Anti-patterns (observed in this repo)

| Avoid | Use instead |
|-------|-------------|
| `XML schema addition` | `feat(swift): add ISO 20022 XSD schemas` |
| `Agent behavior definition` | `docs(agent): define agent behavior in AGENT.md` |
| `Recommanded workspace extention addition` | `chore: add recommended VS Code extensions` |
| Long descriptive sentences | Short imperative subject ≤ 72 chars |
| `addition`, `creation`, `definition` | `add`, `create`, `define` |
| Missing type prefix | Always start with `type:` or `type(scope):` |

## Semver mapping (for releases)

When generating changelogs or bumping versions:

| Commits since last release | Version bump |
|----------------------------|--------------|
| `fix`, `perf`, etc. | PATCH (1.0.**x**) |
| `feat` (no breaking) | MINOR (1.**x**.0) |
| Any commit with `!` or `BREAKING CHANGE:` footer | MAJOR (**x**.0.0) |

## Subject-line examples (this repo)

```
feat(swift): add pacs008 XSD validation suite
fix(swift): reject invalid BIC in generated XML samples
docs(glossaire): add ISO 20022 MX terminology entries
test(swift): cover missing EndToEndId non-conforme case
chore(deps): add xmlschema to requirements
refactor(swift): extract message builder from generate script
```

## Full message examples

**Simple (most commits):**
```
docs(agent): document Swift test folder layout in AGENT.md
```

**With body:**
```
feat(swift): generate conforme and non-conforme pacs008 samples

Add message_builder.py and generate_xml.py to produce XSD-valid
and intentionally invalid XML for Robot Framework suites.
```

**Breaking change:**
```
feat(swift)!: rename generated XML output directories

Move conforme/ and non_conforme/ under data/generated/.
Update swift_xml_tests.robot paths accordingly.

BREAKING CHANGE: existing hardcoded paths in suites must be updated.
```

**With issue reference:**
```
fix(swift): handle missing MsgId in XSD validation errors

Fixes #12
```
