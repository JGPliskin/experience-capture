# Experience Capture

English | [中文](#中文说明)

`experience-capture` is an agent skill for turning real development mistakes into reusable project-local engineering memory.

It is designed for large coding sessions, user-found bugs, non-trivial validation misses, and cases where automated checks passed but real usage exposed a gap.

The skill is intentionally not a heavy postmortem framework. It treats incident notes as evidence and reusable patterns as the product.

## What It Does

```text
user-found bug / validation miss / meaningful session end
  -> capture the shortest useful incident
  -> promote only reusable lessons to patterns
  -> read matching patterns before future planning
```

## Why This Exists

This skill came from a real PPTX automation session where a generated PowerPoint chart passed package-level checks:

- chart labels changed
- PowerPoint's "Edit Data" sheet showed mock data
- automated chart XML cache validation passed

But manual QA showed the chart itself rendered as a flat line. The root cause was that embedded workbook value cells were written as strings, so PowerPoint recalculated the chart from the workbook and treated those values as non-numeric.

The lesson was not "remember this exact PPTX bug." The reusable pattern was:

> Validate the consumer's source of truth, not only the artifact or cache that was easiest to edit.

## Repository Structure

```text
experience-capture/
  SKILL.md              # Main skill instructions
  references/
    REFERENCE.md        # Templates, promotion rules, examples
README.md        # This bilingual overview
```

## Installation

### Manual Codex Install

Copy the skill directory into your Codex skills folder:

```powershell
Copy-Item -Recurse .\experience-capture "$env:USERPROFILE\.codex\skills\experience-capture"
```

### Skills CLI

If your agent environment supports the open skills ecosystem, this repository is structured so the skill can be referenced as:

```bash
npx skills add JGPliskin/experience-capture@experience-capture
```

## When To Use

Use this skill when:

- finishing a substantial development session with reusable lessons
- the user finds a bug after the agent claimed completion
- the user says remember, record, retrospective, "记住", "记录一下", "复盘", or "下次别再"
- the agent hits and resolves a non-trivial coding, tool, generation, or validation issue
- a non-trivial test failure reveals a wrong assumption
- automated checks pass but real-world/manual validation fails
- the user asks to record lessons, experience, retrospective, or a post-session summary
- planning work in a repo that already has `docs/experience/`

Do not use it for routine typos, missing imports, formatting churn, or expected red-green TDD failures unless they reveal a broader lesson.

## Project-Local Memory

The skill keeps lessons inside each project repo:

```text
docs/experience/
  README.md
  operating-principles.md
  incidents/
    YYYY-MM-DD-short-slug.md
  patterns/
    domain-or-risk.md
```

If `docs/experience/` does not exist, the skill does not create it during planning. It initializes only the files needed to record a real lesson.

## Core Rules

- Incident notes are evidence; reusable patterns are the product.
- Promote to a pattern only when a lesson changes future planning, implementation, or validation.
- Prefer patterns over detailed checklists or long postmortems.
- Do not add severity, owner, due-date, or action-item ceremony unless the project already uses that workflow.
- Do not modify `AGENTS.md` by default; only add project-level instructions when the user explicitly asks to enable the mechanism for that repo.

## Optional AGENTS.md Section

If you want a project to use this mechanism consistently, add a short section like this:

```markdown
## Experience Capture

Before planning substantial work, if `docs/experience/README.md` exists, scan it and read matching pattern files.

After a user-found bug, non-trivial validation miss, or large session with reusable lessons, use the `experience-capture` skill to record an incident and promote patterns only when they change future planning, implementation, or validation.
```

## Files

- [Skill instructions](experience-capture/SKILL.md)
- [Reference templates and examples](experience-capture/references/REFERENCE.md)

---

# 中文说明

[English](#experience-capture) | 中文

`experience-capture` 是一个 agent skill，用来把真实开发过程中的错误、验收问题和验证缺口，沉淀成项目本地可复用的工程经验。

它适合大 session 结束、用户验收发现 bug、非平凡测试失败、自动化测试通过但真实工具/人工验收失败等场景。

它不是重型复盘框架。它的核心判断是：

> incident 是证据，pattern 才是产品。

## 它解决什么

```text
用户发现 bug / 验证漏检 / 大 session 结束
  -> 记录最短但有用的 incident
  -> 只有可复用经验才 promotion 成 pattern
  -> 后续写 plan 前按任务信号读取相关 pattern
```

## 这个 skill 的来源

这个机制来自一次真实 PPTX 自动化开发问题：

- 图表标签更新了
- PowerPoint 的“编辑数据”里能看到 mock 数据
- 自动化校验也确认 chart XML cache 更新了

但人工验收发现图表本身几乎是一条直线。根因是 embedded workbook 的数值单元格被写成了字符串，PowerPoint 重新计算图表时没有把这些值当成数值。

这次事故真正值得沉淀的不是“记住某个 PPTX 文件的问题”，而是一个更通用的 pattern：

> 验证真实消费者会使用的 source of truth，而不只是验证我们最容易修改的 XML/cache。

## 仓库结构

```text
experience-capture/
  SKILL.md              # skill 主说明
  references/
    REFERENCE.md        # 模板、promotion 规则、示例
README.md        # 当前中英文说明
```

## 安装

### 手动安装到 Codex

把 skill 目录复制到 Codex skills 目录：

```powershell
Copy-Item -Recurse .\experience-capture "$env:USERPROFILE\.codex\skills\experience-capture"
```

### Skills CLI

如果你的 agent 环境支持 open skills ecosystem，可以按这个形式引用：

```bash
npx skills add JGPliskin/experience-capture@experience-capture
```

## 什么时候用

适合在这些情况下触发：

- 一个较大的开发 session 结束，并且有可复用经验
- 用户在 agent 声称完成后发现 bug
- 用户说记住、记录一下、复盘、下次别再，或类似表达
- agent 自己在写代码、调用工具、生成文件或验证时解决了非平凡问题
- 非平凡测试失败暴露了错误假设
- 自动化测试通过，但真实工具/人工验收失败
- 用户要求记录经验、复盘、教训、session 总结
- 写 plan 前发现项目里已经有 `docs/experience/`

不适合记录普通 typo、漏 import、格式化问题、正常 TDD 红灯，除非它们暴露了更通用的 pattern。

## 项目本地经验库

经验写在每个项目自己的 repo 里：

```text
docs/experience/
  README.md
  operating-principles.md
  incidents/
    YYYY-MM-DD-short-slug.md
  patterns/
    domain-or-risk.md
```

如果 `docs/experience/` 不存在，skill 不会在 planning 阶段为了机制而空建目录。只有真的要记录一条经验时，才初始化必要文件。

## 核心规则

- Incident 是证据，pattern 才是产品。
- 只有会改变未来 plan、实现或验证方式的经验，才 promotion 成 pattern。
- 优先沉淀 pattern，不做细碎 checklist 或长篇 postmortem。
- 不默认添加 severity、owner、due date、action items，除非项目本身已经使用这套流程。
- 默认不修改 `AGENTS.md`；只有用户明确要求给某个项目启用经验机制时，才加项目级说明。

## 可选 AGENTS.md 段落

如果希望某个项目稳定启用这个机制，可以添加：

```markdown
## Experience Capture

Before planning substantial work, if `docs/experience/README.md` exists, scan it and read matching pattern files.

After a user-found bug, non-trivial validation miss, or large session with reusable lessons, use the `experience-capture` skill to record an incident and promote patterns only when they change future planning, implementation, or validation.
```

## 文件链接

- [Skill 主说明](experience-capture/SKILL.md)
- [模板和示例](experience-capture/references/REFERENCE.md)
