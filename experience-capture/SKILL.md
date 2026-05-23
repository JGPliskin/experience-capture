---
name: experience-capture
description: Capture and reuse local engineering/artifact lessons. Use after user-found defects, repeated bugs, non-trivial tool/test failures, validation or rendering mismatches, encoding/data-type/cache/source-of-truth issues, or when the user says remember/record/复盘/记住/下次别再. Also use before substantial repo/artifact work when docs/experience exists to read matching patterns.
license: MIT
compatibility: Works with text-capable coding and artifact-generation agents that can read and write project files.
---

# Experience Capture

Build a small local memory loop for project mistakes. Incident notes are evidence; reusable patterns are the product.

## Two Entry Points

### 1. Before planning substantial work

Use this only when the current repo already has `docs/experience/`.

1. Read `docs/experience/README.md`.
2. Read only pattern files whose task signals match the current work.
3. Do not read every incident by default.
4. If the current task resembles a past failure, search `docs/experience/incidents/` for evidence.
5. If `docs/experience/` is absent, continue normally; do not initialize it during planning.

### 2. After notable issue or session end

Capture after any of these signals:

- The user catches or names a defect, or says remember/record/retrospective/"记住"/"记录一下"/"复盘"/"下次别再".
- The agent hit and resolved a non-trivial bug while coding, generating files, running tools, or validating artifacts.
- Tests, builds, renderers, desktop apps, package consumers, or manual QA expose a wrong assumption.
- Automated checks pass but the real consumer uses another source of truth, cache, workbook, encoding, format, or lifecycle step.
- A bug class repeats, even if each individual occurrence looks small.

Skip routine typos, formatting churn, missing imports, and normal red-green TDD failures unless they reveal a reusable lesson or recur.

## Capture Workflow

```text
before planning substantial work
  -> does docs/experience/ exist?
     -> yes: read README and matching patterns only
     -> no: continue without creating experience docs

after notable issue or session end
  -> collect issue candidates from user feedback, tool errors, tests, manual checks, and fixes
  -> for each candidate: is there a lesson that should change future planning, implementation, or validation?
     -> no: do not write project memory
     -> yes: search existing patterns/incidents for the same class
        -> write one short incident
        -> update an existing pattern, or create one when promotion rules are met
        -> update operating principles only for rare cross-cutting rules
```

## What To Write

Keep project experience inside the project repo, usually under `docs/experience/`. Do not store project lessons inside this skill.

When `docs/experience/` is missing and a real lesson must be recorded, initialize only the files needed for that capture from `references/REFERENCE.md`. Do not create empty incident or pattern files.

Minimum useful incident: symptom, context/area, confirmed root cause, detection gap, prevention, and promotion state.

## Frequency And Deduplication

Before writing a new pattern, search existing `docs/experience/patterns/` and related incidents.

- If a pattern already covers the class, append the new incident to `Related Incidents` instead of creating a duplicate pattern.
- Treat related incidents as occurrence evidence; avoid manually maintained counters that drift.
- If the same class appears twice, promote or update a pattern unless an existing pattern already covers it.
- A single severe hidden-source-of-truth bug may be promoted immediately.

## Validation Standard

Every captured lesson should state what future agents must verify differently. Prefer consumer-facing checks over internal-only checks, such as validating rendered artifacts, raw stored representations, real consumer paths, and repeated run/retry behavior where relevant.

## Project Setup And AGENTS.md

Do not modify `AGENTS.md` by default. Only add project-level instructions when the user explicitly asks to enable experience capture for that repo.

Suggested `AGENTS.md` section when explicitly enabled:

```markdown
## Experience Capture

Before planning substantial work, if `docs/experience/README.md` exists, scan it and read matching pattern files only.

After a user-found bug, non-trivial agent-discovered bug, validation miss, renderer mismatch, or repeated issue, use the `experience-capture` skill to record one short incident. Promote or update patterns only when the lesson changes future planning, implementation, or validation.
```

## Style Rules

- Prefer one precise incident over a vague long summary.
- Include the detection gap and future validation standard.
- Do not overfit to page numbers, fixtures, filenames, or one-off data unless they are the root cause.
- Do not add severity, owners, due dates, or long timelines unless the project already uses that ceremony.
- Do not record secrets, private tokens, unnecessary personal data, or irrelevant logs.
- Mention the capture briefly after writing it; do not interrupt normal work for low-value notes.

See `references/REFERENCE.md` for repository templates, incident templates, pattern templates, and concrete examples.
