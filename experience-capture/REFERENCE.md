# Experience Capture Reference

## Repository Layout

Create this inside the project repo when the first useful lesson appears:

```text
docs/experience/
  README.md
  operating-principles.md
  incidents/
    YYYY-MM-DD-short-slug.md
  patterns/
    domain-or-risk.md
```

Use existing project conventions if they already have a different docs layout.

Do not create this structure during planning just because it is absent. Initialize it only when recording a real lesson.

## Optional AGENTS.md Section

Only add this when the user explicitly asks to enable experience capture for the project:

```markdown
## Experience Capture

Before planning substantial work, if `docs/experience/README.md` exists, scan it and read matching pattern files.

After a user-found bug, non-trivial validation miss, or large session with reusable lessons, use the `experience-capture` skill to record an incident and promote patterns only when they change future planning, implementation, or validation.
```

## README.md Template

```markdown
# Experience Index

Scan this file before planning substantial work. Read only matching pattern files.

| Task Signal | Read |
|---|---|
| chart, graph, embedded workbook, edit data source | patterns/pptx-chart-writeback.md |
| image, screenshot, picture frame, media reuse | patterns/pptx-image-media.md |
| table, worksheet, cell range, spreadsheet | patterns/spreadsheet-writeback.md |
| encoding, Chinese text, font, line break | patterns/text-and-encoding.md |
| visual mismatch, manual QA, renderer | patterns/validation-and-rendering.md |
```

## operating-principles.md Template

Keep this extremely short. It is a high-level behavior guide, not a checklist or postmortem archive.

```markdown
# Operating Principles

These rules apply across project areas:

- Verify the consumer's source of truth, not only the artifact we edited.
- Treat user-found mismatches as incidents, even when tests passed.
- Promote incidents to patterns only when they change future planning, implementation, or validation.
```

## Incident Template

```markdown
# YYYY-MM-DD Short Title

## Symptom
What the user, test, or tool observed.

## Context / Area
What task produced it and what area was affected. Link commits, plans, reports, or commands when useful.

## Root Cause
The smallest confirmed cause. Avoid guesses.

## Detection Gap
Why existing tests, review, or validation missed it.

## Prevention
What future agents should verify differently.

## Promotion
- Pattern updated: yes/no
- Operating principles updated: yes/no
```

## Pattern Template

```markdown
# Pattern: Short Reusable Lesson

## Applies When
Signals that should make an agent read this pattern.

## Principle
The generalized lesson.

## Common Trap
The wrong assumption or tempting shortcut.

## Better Approach
The preferred design, implementation, or validation strategy.

## Validation Standard
What must be proven before completion.

## Related Incidents
- `docs/experience/incidents/YYYY-MM-DD-short-slug.md`
```

## Promotion Rules

Promote an incident to a pattern when at least one is true:

- The same class of issue appears twice.
- The issue passed automated checks but failed real user/tool validation.
- The issue changes what a plan or test must include next time.
- The issue exposes a hidden source of truth, lifecycle step, or consumer behavior.
- The issue is expensive or embarrassing enough that one occurrence is enough.

Do not promote when:

- It is a local typo, import mistake, or one-line mechanical error.
- The lesson cannot be generalized beyond the exact file.
- The project already has a pattern covering it.
- The only reason is that the event just happened and feels important in the moment.

## What Not To Copy From Heavy Postmortems

Avoid SRE-style ceremony unless the project already needs it:

- No severity field by default.
- No owner or due date table by default.
- No long timeline unless ordering is the root cause.
- No action-item list unless the user explicitly wants project-management output.

The goal is not a complete incident report. The goal is a small piece of memory that changes the next agent's behavior.

## Example: PPTX Chart Values Render As Zero

Incident:

```markdown
# 2026-05-23 PPTX Chart Values Render As Zero

## Symptom
Chart labels and categories updated, and PowerPoint's edit data sheet showed mock data, but the rendered chart appeared flat or near zero.

## Root Cause
Chart value cells in the embedded workbook were written as strings. PowerPoint recalculated the chart from the embedded workbook and did not treat those string cells as numeric values.

## Detection Gap
Validation checked chart XML cache values but did not assert the embedded workbook cell types that PowerPoint uses when recalculating.

## Prevention
For chart writeback, validate both the chart XML cache and the embedded workbook raw cell representation. Numeric values must be numeric cells; percentages should be written as decimal values when the workbook style expects percent formatting.
```

Pattern:

```markdown
# Pattern: Validate The Consumer's Source Of Truth

## Applies When
Working with generated office files, renderer outputs, caches, embedded data, or files that a desktop app may recalculate.

## Principle
Validate the data source the consumer will actually use, not only the XML/cache/object that was easiest to edit.

## Common Trap
Assuming that because an OOXML cache was updated, PowerPoint/Excel/Word will render from that cache unchanged.

## Better Approach
Identify the consumer's recalculation path and validate that source as well.

## Validation Standard
Completion requires an automated package-level check plus real consumer validation when available.
```
