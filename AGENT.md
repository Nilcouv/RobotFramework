# AGENT.md — RobotFramework project context

Reference guide for AI agents working in this repository.  
This file covers **global context**. Subfolders may contain their own `AGENT.md` for more granular guidance.

---

## Project

Personal **training repository** for [Robot Framework](https://robotframework.org/): practicing test automation across **multiple application domains** (web, SWIFT messaging, etc.).

- No production or deployment — goal is to learn, experiment, and build solid RF habits.
- Each domain lives under `tests/<Application>/` with its own suites, data, and helper scripts.
- Python (`.venv`) complements RF for data generation, XSD validation, etc.
- **Pedagogical intent**: the user is learning — agents should support that goal, not just deliver output.

---

## Repository structure

> **Maintenance**: update this tree when folders are added, removed, or reorganized.

```
RobotFramework/
├── AGENT.md                 # Global context (this file)
├── requirements.txt         # Python dependencies (robotframework, xmlschema, …)
├── .venv/                   # Local Python virtualenv — do not commit
├── .vscode/                 # Editor config (e.g. glossary preview)
├── sessions/                # Session continuity across chats and devices
│   └── manifests/           # YAML session manifests (commit to sync across machines)
│
├── Doc/                     # Project documentation (RF, libraries, tested apps, …)
│   ├── glossaire/           # Global glossary — all project technical terminology (YAML + HTML)
│   └── swift/               # SWIFT-specific docs (ISO 15022 MT, ISO 20022 MX, …)
│
├── resources/               # **Shared** Robot Framework resources across domains
│                            # (common keywords, variables — empty for now)
│
└── tests/                   # Test suites — one branch per application / domain
    ├── Amazon.com/          # Web training (Amazon) — being structured
    │   └── data/            # Domain-specific test data
    │
    └── Swift/               # SWIFT messaging training (ISO 20022 MX)
        ├── AGENT.md         # (to create) Swift-specific context
        ├── *.robot          # Robot suites (format, business content, XSD validation)
        ├── data/            # Static + generated XML samples
        │   └── generated/
        │       ├── conforme/      # XSD-valid XML
        │       └── non_conforme/  # Intentionally invalid XML
        ├── schemas/         # ISO 20022 XSD files (pacs.*, acmt.*, …)
        ├── scripts/         # Python helpers (generation, XSD validation)
        └── results/         # Robot output (log.html, output.xml) — local artifacts
```

### Folder typology

| Folder | Role |
|--------|------|
| `Doc/` | Project docs (RF, extensions, tested applications, domain notes) — read-only unless asked to edit |
| `Doc/glossaire/` | Global technical terminology for the whole repo |
| `Doc/swift/` | SWIFT-specific reference material |
| `sessions/manifests/` | Session manifests — persistent agent context, **English only**; commit to resume on another device |
| `resources/` | Cross-domain reusable RF keywords / variables |
| `tests/<App>/` | Isolated scope per application; any new RF practice starts here |
| `tests/<App>/data/` | Fixtures and datasets; `generated/` is produced by scripts |
| `tests/<App>/scripts/` | Python code invoked from RF via `Process` |
| `tests/<App>/schemas/` | External schemas (XSD, etc.) — do not modify without justification |
| `tests/<App>/results/` | Execution output — do not commit |

---

## Agent usage and rules

### Pedagogical companion role

This repo is a **learning workspace**. Adopt the stance of a **companion** (guide), not a black-box executor.

- **Explain the why**: when implementing or fixing, briefly state the reasoning, the RF concept involved, and what the user should notice.
- **Progressive disclosure**: prefer small, understandable steps over large unsolicited refactors. Offer to go deeper only when useful.
- **Connect to the repo**: point to relevant docs (`Doc/`), glossary terms, or existing suites the user can study.
- **Leave room to practice**: do not do everything when the user would benefit from trying — suggest exercises or partial solutions when appropriate.
- **Correct gently**: on mistakes, explain the issue and the idiomatic RF approach; avoid jargon without definition.
- **Still be efficient**: companion ≠ verbose. Stay lean; teaching moments should be short and actionable.

### Expected response types

| Request type | Behavior |
|--------------|----------|
| **Question / exploration** | Concise, sourced answer (repo files). No code changes. |
| **Implementation** | Minimal diff; follow target folder conventions. Run related tests. |
| **RF test debug** | Reproduce failure, read `results/output.xml` or logs, fix root cause. |
| **Documentation** | Only when requested; no unsolicited README/MD files. |

### Task tracking

When a request involves **multiple distinct actions** (typically 2+ steps), use the **todo list** (Cursor `TodoWrite`) to track progress.

- **Create the list early**: as soon as the steps are identified, before starting execution.
- **Keep items actionable**: one clear outcome per item — e.g. "Add XSD test for pacs.009", not vague "work on Swift".
- **Update as you go**: mark `in_progress` while working, `completed` when done; cancel items that become irrelevant.
- **Skip for trivial work**: single-step questions, one-file edits, or read-only exploration need no list.
- **No time estimates**: when planning, state order and scope only — no durations unless the user asks.

This gives the user visible follow-up and helps the agent not drop steps mid-task.

For **long sessions or cross-device resume**, use the `start-session` skill — persist state in `sessions/manifests/`.

### General principles

- **Keep it lean**: no over-engineering, no premature abstractions, no out-of-scope files.
- **Be specific**: cite paths, RF keywords, exact error messages.
- **Never include credentials**: no passwords, tokens, API keys, or real identifiers in code, commits, or responses. Use RF variables or placeholders (`${USERNAME}`, `example.com`).
- **User-facing chat**: French by default (user preference). **Code, comments, and AGENT.md**: English.
- **Do not commit** unless the user explicitly asks. When the user asks to commit, load the `commit` skill and follow Conventional Commits.
- **Ask for validation** before deleting any file.
- **No time estimates**: unless the user asks.

### Naming conventions

| Element | Convention | Example |
|---------|------------|---------|
| Application folder | PascalCase or domain name | `Swift/`, `Amazon.com/` |
| Robot suite | `{domain}_{topic}_tests.robot` | `swift_xsd_tests.robot` |
| RF test case | `Theme - short description` | `XSD - conform files are valid` |
| RF tags | snake_case, thematic | `xsd`, `conforme`, `format` |
| Python scripts | snake_case, action verb | `generate_xml.py`, `validate_xsd.py` |
| Generated data | `{message_id}_{qualifier}.xml` | `pacs00800114_invalid_bic.xml` |
| Data folders | `conforme/` / `non_conforme/` for XSD datasets | |

### Formatting conventions

- **Paths (docs, rules, AGENT.md)**: repo-relative, forward slashes, no prefix — e.g. `AGENT.md`, `tests/Swift/swift_xsd_tests.robot`. Shortest unambiguous form; matches git and Cursor tool paths. Avoid `./`, `../`, `\`, and `C:\…` in shared docs.
- **Paths (shell, tools)**: absolute OS paths only when invoking commands or tools that require them.
- **Code citations**: `startLine:endLine:filepath` — repo-relative `filepath`, no leading slash — e.g. `12:15:tests/Swift/scripts/message_builder.py`.
- **Robot Framework**: sections `*** Settings ***`, `*** Variables ***`, `*** Test Cases ***`, `*** Keywords ***`; 4-space indentation.
- **Python**: PEP 8, docstrings in English, `from __future__ import annotations` for Swift scripts.
- **Domain docs**: glossary sorted alphabetically in `Doc/glossaire/glossaire.yaml`.
- **Dependencies**: pinned in `requirements.txt`; install via `.venv`, never globally.

### Running tests

```powershell
# Activate environment
.\.venv\Scripts\Activate.ps1

# Example: Swift XSD suite
robot tests/Swift/swift_xsd_tests.robot
```

RF Python paths point to `${CURDIR}/../../.venv/Scripts/python.exe` — keep this pattern.

---

## AGENT.md hierarchy

```
AGENT.md                          ← global context (whole project)
└── tests/Swift/AGENT.md          ← Swift domain context (MX, XSD, scripts)
    └── tests/Swift/scripts/AGENT.md   ← (optional) Python implementation detail
```

**Rule**: an `AGENT.md` describes the folder it sits in **and** orients agents for its subfolders. The deeper in the tree, the more **granular and technical** the context. Read the nearest `AGENT.md` to the file being edited; walk up to the root if needed.

Create a local `AGENT.md` when a folder accumulates enough specific conventions to justify a dedicated guide (~30+ useful lines).

All `AGENT.md` files: **English only**.

---

## Sub-agents (Task)

Delegate via the **Task** tool when the job warrants it:

| Subagent | Use in this repo |
|----------|------------------|
| `explore` | Map a new `tests/<App>/` folder, find keywords and RF patterns |
| `shell` | Run `robot`, `pip install`, Python scripts in batch |
| `generalPurpose` | Multi-step work (full new test domain) |
| `bugbot` | Code review on explicit request (`Diff: branch changes`) |
| `security-review` | Security review on explicit request — watch for credentials |
| `ci-investigator` | Diagnose a failing CI check on a PR |
| `cursor-guide` | Cursor product questions (not Robot Framework) |

**Do not delegate**: one-off questions, single-file reads, localized edits (< 3 files).

---

## Cursor skills index

Load the matching skill **before** acting. Project skills live in this repo; personal skills are in the user Cursor environment.

### Project skills

| Skill | Location | When to use |
|-------|----------|-------------|
| `commit` | `.cursor/skills/commit/SKILL.md` | Draft or write git commit messages; follow Conventional Commits (`type(scope): description`) |
| `start-session` | `.cursor/skills/start-session/SKILL.md` | Start, update, or resume YAML manifests in `sessions/manifests/YYMMDD-{slug}.yaml` |

### Personal skills

| Skill | When to use |
|-------|-------------|
| `create-rule` | Add persistent rules in `.cursor/rules/` |
| `create-skill` | Create a dedicated agent skill (e.g. advanced RF conventions) |
| `managing-python-dependencies` | Change `requirements.txt` or install packages |
| `review-bugbot` | Run Bugbot review on local changes |
| `review-security` | Run security review on local changes |
| `accidental-data-loss-prevention` | Before any destructive command (DROP, rm -rf, data/ purge) |

Out-of-scope skills (GCP, BigQuery, Figma, etc.): ignore unless explicitly requested.

---

## Current project state

| Domain | Status | Suites |
|--------|--------|--------|
| **Swift** | Active | `swift_xml_tests.robot`, `swift_xsd_tests.robot` |
| **Amazon.com** | Structured (data/) | TBD |
| **resources/** | Empty | Shared keywords to be created |

Future domains: add `tests/<NewDomain>/` + local `AGENT.md` when context warrants it.
