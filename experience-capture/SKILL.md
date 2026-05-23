---
name: experience-capture
description: Capture and reuse engineering lessons from substantial coding sessions, user-found bugs, non-trivial test failures, regressions, and validation gaps. Use when finishing a large development session, when the user asks to record lessons/experience/retrospective, after a user catches a defect, or before planning work in a repo that already has docs/experience.
---

# Experience Capture

Turn real project mistakes into reusable local memory. Incident notes are evidence; reusable patterns are the product.

## Quick Start

At the end of a substantial development session, or after a user-found bug:

1. Check whether the repo has `docs/experience/`.
2. If missing and a lesson is worth preserving, create the structure described in [REFERENCE.md](REFERENCE.md).
3. Write the shortest useful incident note for the concrete event.
4. Promote to a pattern only when the lesson changes future planning, implementation, or validation.
5. Keep operating principles rare, short, and high-level.

## When To Capture

Capture an incident when any of these happens:

- The user finds a bug after the agent claimed completion.
- A non-trivial test failure reveals a wrong assumption.
- The implementation passed automated checks but failed real-user or real-tool validation.
- A debugging session changes the understanding of the system.
- A rollback, workaround, or manual QA finding would help the next session.

Do not capture routine typos, missing imports, formatting churn, or expected red-green TDD failures unless they reveal a broader pattern.

Do not write a postmortem just because a session was large. Capture only if there is a lesson that should change future behavior.

## Before Planning

When starting substantial work in a repo that has `docs/experience/`:

1. Read `docs/experience/README.md`.
2. Read only pattern files whose task signals match the current work.
3. Do not read every incident by default.
4. If a bug resembles a past incident, search `docs/experience/incidents/`.

If `docs/experience/` does not exist, continue normally. Do not create it during planning just to satisfy this skill.

## Project Setup

Do not modify `AGENTS.md` by default. Only add project-level instructions when the user explicitly asks to enable experience capture for that repo.

If the user enables it, suggest a short `AGENTS.md` section:

```markdown
## Experience Capture

Before planning substantial work, if `docs/experience/README.md` exists, scan it and read matching pattern files.

After a user-found bug, non-trivial validation miss, or large session with reusable lessons, use the `experience-capture` skill to record an incident and promote patterns only when they change future planning, implementation, or validation.
```

When capturing a real lesson and `docs/experience/` is missing, initialize only the needed files from [REFERENCE.md](REFERENCE.md). Do not create empty incident or pattern files.

## Capture Workflow

```text
event or session end
  -> did this reveal a lesson that should change future behavior?
     -> no: mention nothing or summarize briefly
     -> yes: write the shortest useful incident
        -> should it affect future plans/tests/reviews?
           -> yes: update pattern
           -> no: leave as incident only
        -> is the rule broadly useful across task types?
           -> yes: update operating principles with one high-level rule
```

## File Roles

| File type | Purpose | Granularity |
|---|---|---|
| `incidents/*.md` | Evidence for a concrete event | Specific |
| `patterns/*.md` | Reusable engineering lesson that changes future behavior | Generalized |
| `operating-principles.md` | Rare high-level rules for planning/finishing work | Very general |
| `README.md` | Index mapping task signals to patterns | Routing only |

## Style Rules

- Prefer one precise incident over a vague long summary.
- Prefer patterns over detailed checklists or long postmortems.
- Do not overfit to page numbers, fixtures, file names, or one-off data unless the incident itself requires them.
- Include the detection gap: why tests or review missed it.
- Include prevention in terms of future validation standards.
- Do not add owners, severity, due dates, or action-item ceremony unless the project already uses that workflow.
- Keep project experience inside the project repo, not inside this skill.

See [REFERENCE.md](REFERENCE.md) for templates and promotion rules.
