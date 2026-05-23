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

Use existing project conventions if the repo already has a different docs layout.

Do not create this structure during planning just because it is absent. Initialize it only when recording a real lesson.

## README.md Template

```markdown
# Experience Index

Scan this file before planning substantial work. Read only matching pattern files.

| Task Signal | Read |
|---|---|
| chart, graph, embedded workbook, edit data source, PowerPoint | patterns/pptx-chart-writeback.md |
| image, screenshot, picture frame, media reuse | patterns/pptx-image-media.md |
| table, worksheet, cell range, spreadsheet, formula | patterns/spreadsheet-writeback.md |
| encoding, Chinese text, UTF-8, GBK, font, line break, filename | patterns/text-and-encoding.md |
| visual mismatch, manual QA, renderer, desktop app, preview | patterns/validation-and-rendering.md |
| cache, source of truth, generated package, recalculation | patterns/consumer-source-of-truth.md |
| async, retry, idempotency, duplicated write | patterns/retry-and-idempotency.md |
| dependency, environment, version mismatch, install failure | patterns/environment-and-dependencies.md |
```

## operating-principles.md Template

Keep this short. It is a high-level behavior guide, not a checklist archive.

```markdown
# Operating Principles

These rules apply across project areas:

- Verify the consumer's source of truth, not only the artifact/cache we edited.
- Treat user-found mismatches and repeated agent-discovered issues as incidents, even when tests passed.
- Promote incidents to patterns only when they change future planning, implementation, or validation.
```

## Incident Template

```markdown
# YYYY-MM-DD Short Title

## Symptom
What the user, test, tool, renderer, or agent observed.

## Context / Area
What task produced it and what area was affected. Link commands, files, plans, reports, or commits when useful.

## Root Cause
The smallest confirmed cause. Avoid guesses.

## Detection Gap
Why existing tests, review, or validation missed it.

## Prevention
What future agents should verify differently.

## Promotion
- Pattern updated: yes/no (`docs/experience/patterns/...` if yes)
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
- The issue passed automated checks but failed real user/tool/consumer validation.
- The issue changes what a plan, implementation, review, or test must include next time.
- The issue exposes a hidden source of truth, lifecycle step, cache, encoding, data type, or consumer behavior.
- The issue is expensive or embarrassing enough that one occurrence is enough.

Do not promote when:

- It is a local typo, import mistake, formatting issue, or one-line mechanical error with no broader lesson.
- The lesson cannot be generalized beyond the exact file.
- An existing pattern already covers it; update `Related Incidents` instead.
- The only reason is that the event just happened and feels important in the moment.

## Example: PPTX Chart Values Render As Zero

Incident:

```markdown
# 2026-05-23 PPTX Chart Values Render As Zero

## Symptom
Chart labels and categories updated, and PowerPoint's edit data sheet showed changed labels, but the rendered chart appeared flat or near zero.

## Context / Area
Generated PowerPoint chart writeback involving chart XML caches and the embedded workbook data source.

## Root Cause
Chart value cells in the embedded workbook were written as strings. PowerPoint recalculated the chart from the embedded workbook and did not treat those cells as numeric values.

## Detection Gap
Validation checked chart XML cache values but did not assert the embedded workbook cell types and raw values that PowerPoint uses when recalculating.

## Prevention
For chart writeback, validate both chart XML cache and embedded workbook raw cell representation. Numeric chart values must be numeric cells; percentages should be stored as decimal numbers when workbook styling expects percent formatting.

## Promotion
- Pattern updated: yes (`docs/experience/patterns/consumer-source-of-truth.md`)
- Operating principles updated: yes
```

Pattern:

```markdown
# Pattern: Validate The Consumer's Source Of Truth

## Applies When
Working with generated Office files, renderer outputs, caches, embedded data, desktop app recalculation, or files whose visible result is derived from an internal data source.

## Principle
Validate the data source the consumer will actually use, not only the XML/cache/object that was easiest to edit.

## Common Trap
Assuming that because an OOXML cache, label, or metadata field was updated, PowerPoint/Excel/Word will render from that cache unchanged.

## Better Approach
Identify the consumer's recalculation path and validate that source as well.

## Validation Standard
Completion requires a package-level check of the edited structure plus a consumer-source check of the data representation that will drive rendering.

## Related Incidents
- `docs/experience/incidents/2026-05-23-pptx-chart-values-render-as-zero.md`
```

## Example: Chinese Encoding Failure

Incident:

```markdown
# 2026-05-23 Chinese Text Encoding Was Misread

## Symptom
Chinese text appeared garbled or failed only after the generated file/log was opened by the target tool.

## Root Cause
The implementation assumed UTF-8 at one boundary while the producer or consumer used a different encoding or font/rendering path.

## Detection Gap
Validation checked that bytes existed or that tests passed, but did not validate decoded Chinese text in the real consumer path.

## Prevention
Validate decoded text, file encoding, and rendered output for Chinese content. Include representative Chinese text in regression tests when the task handles localized content.

## Promotion
- Pattern updated: yes (`docs/experience/patterns/text-and-encoding.md`)
- Operating principles updated: no
```
