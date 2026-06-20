---
name: start-session
description: Starts or resumes a work session via YAML manifests (goals, progress, decisions) for long chats and cross-device continuity. Use when the user says start session, new session, resume session, reprise de session, session manifest, or wants to save or restore chat context.
---

# Start session

Persistent session memory lives in **YAML manifests** under `sessions/manifests/`.  
Read and update them instead of relying on chat history alone.

## Storage

| Item | Path |
|------|------|
| Manifests | `sessions/manifests/YYMMDD-{slug}.yaml` |
| Template | `.cursor/skills/start-session/manifest-template.yaml` |
| Slug | snake_case — e.g. `swift_xsd_validation` |
| Date prefix | session start date `YYMMDD` — e.g. `260620-swift_xsd_validation.yaml` |

**Cross-device**: commit and push manifests the user wants to resume elsewhere. Never store credentials in manifests.

## When to act

| Trigger | Action |
|---------|--------|
| User asks to start a session | Run **Initialize workflow** |
| Significant progress or decision | Update manifest (progress, decisions, files) |
| Session winding down | Final update; set `status: paused` or `done` |
| User opens chat on another device | Read named manifest first, then continue from `progress.next` |
| Long session (> ~10 exchanges on same topic) | Proactively suggest a manifest checkpoint |

## Initialize workflow

**Do not create a manifest until context is clear.**

If the user did not provide enough context (goal, domain, or resume vs new), **ask clarifying questions** before writing any file. Minimum to collect:

1. **Goal** — what should this session achieve?
2. **Domain** — which area of the repo? (e.g. `tests/Swift`, `tests/Amazon.com`)
3. **New or resume** — fresh session or continue an existing manifest?

Optional if useful: related docs, first task, git branch.

Once answers are clear:

1. Set `{slug}` from topic (snake_case)
2. Set `YYMMDD` from today's date
3. Copy `manifest-template.yaml` → `sessions/manifests/YYMMDD-{slug}.yaml`
4. Fill `meta.id` with `YYMMDD-{slug}` (full manifest id)
5. Fill `meta`, `goal`, `context`, `progress.next` (at minimum)
6. Set `resume_prompt` — one paragraph telling the next agent what to do first
7. Tell the user the manifest path and that they can commit it for cross-device resume

## Update workflow

1. Read the existing manifest
2. Patch only changed sections — do not rewrite the whole file
3. Bump `meta.updated` (ISO date `YYYY-MM-DD`)
4. Move items: `in_progress` → `done`, `next` → `in_progress` as work completes
5. Append new rows to `decisions` (never delete past decisions)

## Resume workflow

1. Read `sessions/manifests/YYMMDD-{slug}.yaml` (user provides id, slug, or path)
2. Follow `resume_prompt`
3. Confirm current `progress` with the user in one sentence
4. Continue from `progress.in_progress` or first `progress.next` item

## Field rules

- **Language**: all manifest content in **English** (title, goal, decisions, progress, notes, resume_prompt).
- **goal**: one paragraph max — why this session exists
- **decisions**: immutable log; add, don't edit old entries
- **files.touched**: repo-relative paths only
- **notes**: blockers, open questions, learning points — no secrets
- **resume_prompt**: imperative, actionable — "Read X, run Y, then Z"

## Manifest status

| Status | Meaning |
|--------|------|
| `active` | Ongoing work |
| `paused` | Stopped mid-way; safe to resume |
| `done` | Goal reached; keep for reference |

## Example resume_prompt

```yaml
resume_prompt: |
  Read tests/Swift/scripts/validate_xsd.py and progress.next.
  Run swift_xsd_tests.robot, fix any failure, then add pacs.009 to MESSAGE_SPECS.
```

## Additional resources

- Blank template: [manifest-template.yaml](manifest-template.yaml)
