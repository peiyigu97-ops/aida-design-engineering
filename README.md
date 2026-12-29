# Aida Design Engineering

**Design intent compiler: a continuously evolving model → render → measure → refine workflow for industrial design and engineering CAD.**

AI modeling tools do not automatically know how a designer sees a product. This skill translates the designer’s visual decisions into measurable design tokens, engineering requirements, CAD tasks, diagnostic renders, and acceptance checks. It learns from actual iterations instead of imposing a fixed aesthetic.

## What it does
- **Scale-aware detail:** define proportions for local features rather than using a universal millimeter value.
- **Expandable design tokens:** roundover ratios, nested-curve curvature/variation, contour offset and spacing, texture rhythm, or other project-specific quantities.
- **Render-driven modeling:** use light, highlight flow, silhouettes, material and sections to diagnose model geometry, then refine verified CAD.
- **Engineering granularity:** D0–D4, from marked placeholder to physical testing; distinguish engineering candidates from production proof.
- **Fixed detail quality:** target D3-level real functional subcomponents, edge/texture and assembly detail; inspect native-resolution renders at pixel scale against actual CAD/materials. Keep project form, curves, ratios and visual parameters flexible. Pixel inspection is not manufacturing precision or a substitute for measured engineering evidence.
- **Evolving workflow:** translate user feedback, version new requirements, preserve evidence and compare actual variants.

```text
Design images + prompt + source
  → extract rules / exceptions / unresolved choices
  → confirm design brief
  → parameter / constraint / quality gate
  → actual CAD candidate
  → diagnostic rendering (same camera and light)
  → measurement & engineering verification
  → designer acceptance
  → update parameter registry and skill version ↺
```

The [stage-gated workflow](references/workflow.md) identifies the inputs, required outputs and confirmation gate for every stage, plus iteration routes. A major design direction change returns to intake; routine agreed corrections do not require repeated approval.

## Use with Codex / Claude Code
Install the skill folder in your own agent's supported skill directory. For Codex, clone into your personal skills directory (when using its default location):
```bash
git clone https://github.com/peiyigu97-ops/aida-design-engineering.git ~/.codex/skills/aida-design-engineering
```
Then use `$aida-design-engineering` for product modeling, rendering and review. For Claude Code or another compatible agent, follow that tool's skill/instruction import conventions and point it to the same entrypoint. In each project keep approved dimensions and private evidence in a separate local project profile, and require the skill for model and render work.

## Example: nested curves
Instead of asking for a "more elegant curve", define the relevant source contour, sample normalized arclength, compare curvature `κ·D` and curvature-gradient `D²·dκ/ds`, quantify the required change, generate actual CAD variants, then render them consistently. Calibrate a project-specific range from the designer's accepted form. The registry stores the rule, source, acceptance criteria and exceptions.

## Repository contents
- SKILL.md: workflow entry point
- references/: quantitative design, render feedback, engineering checks and continuous iteration
- assets/: editable parameter registry and review record

Version 0.2.3. General public release; project-specific CAD, measurements, confidential design references, personal research and private file paths are not in this repository. This is a design workflow, not a guarantee of manufacturing validation.

## 中文
面向工业设计的可成长工作流：把审美判断转译为可量化、可测量、可验证的设计规范。圆角只是起点；曲率、嵌套、间距、视觉节奏都可平行成为模块。渲染不是收尾，而是发现问题并反推真实模型精度的一环。每次新的量化要求与验收反馈，都经过登记、试验、确认和版本化更新。

### Starting a project
Parse the supplied intent images, prompt and materials. Extract explicit and quantifiable rules, separately record flexible exceptions and ask only unresolved questions. Confirm the overall design direction and parameter brief before committed modeling, then use the render-feedback cycle to grow the rules. The included intent-brief template makes the process repeatable.