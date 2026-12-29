# Aida Design Engineering

![Aida Design Engineering — Design Intent Compiler, with a schematic contour study](docs/media/hero.svg)

**A reusable, evidence-driven design workflow for industrial design and engineering CAD.**  
把设计意图转译成量化规范，再用真实模型、诊断渲染和工程证据持续校准。

Aida Design Engineering is an Agent Skill for **Codex and Claude Code**. It captures a designer's intent from references, text and source files; makes rules measurable; commits to a confirmed brief; and iterates on real CAD rather than polishing a disconnected image. It evolves with feedback instead of imposing a fixed aesthetic.

[Quick start](#quick-start) · [Workflow](#workflow) · [Quantitative design](#quantitative-design) · [Quality and evidence](#quality-and-evidence) · [中文说明](#中文说明)

`v0.2.3` · Agent Skill · Markdown + JSON · General workflow, no project CAD

## Fixed quality, flexible design

| Fixed quality floor | Flexible project decisions |
| --- | --- |
| High-detail functional geometry, with D3 engineering CAD as the target for relevant components and interfaces | Product form, silhouette and design language |
| Meaningful edge treatments, genuine subcomponents, texture and assembly details | Curve families, proportion systems, R/D, gaps and pattern rhythms |
| Diagnostic native-resolution render inspection at pixel scale, matched to actual geometry and material assignments | Materials, finish, light/camera intent, project-specific tolerances and part constraints |
| Traceable checks, method limits, unresolved evidence and acceptance status | Calibrated numerical targets, trial values and explicit exceptions |

The level of visual care stays consistent; geometry and quantitative rules are calibrated for the current product. Neither more objects nor extra decorative detail is a quality score.

## What it helps with

- Industrial products and smart hardware: translate functional and visual intentions into a model-ready design brief.
- Mechanical component and enclosure refinement: use source-compatible interfaces, edge treatments and assembly logic.
- Form and surface studies: compare curvature, nested contours, transitions, spacing and repeated details using explicit measurements.
- CAD hand-off and review: keep source versions, candidate geometry, validation scope, unresolved risks and next steps visible.
- Rendering and CMF iteration: diagnose geometry under consistent light and camera conditions instead of treating the render as the final step.

## Quick start

Install the complete folder, keeping `SKILL.md`, `references/` and `assets/` together. For typical user-level installations:

**Codex**

```bash
git clone https://github.com/peiyigu97-ops/aida-design-engineering.git ~/.codex/skills/aida-design-engineering
```

Start a fresh Codex session and use `$aida-design-engineering` explicitly. If your Codex installation uses another skills root, use that location.

**Claude Code**

```bash
git clone https://github.com/peiyigu97-ops/aida-design-engineering.git ~/.claude/skills/aida-design-engineering
```

Alternatively, copy the full folder into your configured Claude Code skill directory. Ask Claude to use `aida-design-engineering`; follow the invocation/discovery conventions of your installed version. No installation script or CAD software is included.

Example prompt:

```text
Use aida-design-engineering for this product refinement.
Read my intent images, source CAD and requirements first.
Map the measurable design rules, functional constraints and exceptions.
Ask only unresolved material questions. Confirm the design brief before
committed modeling, then compare real CAD variants with matched diagnostic
renders and report the actual verification scope.
```

The skill describes an agent workflow. Actual geometry and rendering require the appropriate connected CAD/render tools, source model access and permissions.

## A real render-feedback example

![Earlier native joint render versus a detail-directed visual iteration, with changes to highlights and frost](docs/media/render-iteration.jpg)

This archived example illustrates why rendering belongs in the iteration loop. The later image refines the visual treatment of the joint, internal layering and brushed/frosted highlights. It was composited with AI assistance over a native render, using the same CAD mesh transforms; it is **not a controlled before/after experiment, evidence of changed geometry, or proof of manufacturing feasibility**. Only resized comparison images are included, not project source geometry or private measurements.

下一步须将渲染中发现的问题定位到真实几何或材质，再回到 CAD 检查及工程验证；视觉改善并不代表样件结构精度或物理性能已改善。

## Workflow

![Six-stage process showing inputs, outputs, designer confirmation and correction routes](docs/media/workflow.svg)

| Stage | Required output | Gate |
| --- | --- | --- |
| S0 · Parse | Intent map: observations, rule candidates, exceptions and conflicts | Ask only unresolved material decisions |
| S1 · Confirm | Measurable scoped brief and acceptance views | **Designer confirms before committed modeling** |
| S2 · Build | Actual, versioned reversible CAD candidate | Known constraints checked; unknowns marked |
| S3 · Diagnose | Matched A/B diagnostic renders, local detail and defect observations | Match the actual model; pixel-scale review |
| S4 · Verify | Geometry readback, scoped engineering checks and evidence-rated verdict | **Designer reviews**; pass/fail/HOLD/unverified kept distinct |
| S5 · Learn | Scoped registry update, decision record, version and handoff | Acceptance finishes current scope; correction returns to S2 |

A changed major design direction returns to S0/S1. Small reversible improvements within the approved brief do not restart approvals. The [governing workflow module](references/workflow.md) states the input, output and exit test for every stage.

## Quantitative design

![Four scale-aware measurement families: roundover ratio, normalized curvature, contour gap and texture pitch](docs/media/quantitative-tokens.svg)

Define a characteristic local length `D`, a feature family and a repeatable measurement. Use ratios and normalized relationships where this improves consistency; retain physical constraints with their real units.

For example, a request for a smoother nested curve should establish the reference contour, normalized arc length, curvature `κD` and normalized gradient `D² dκ/ds`; generate actual reversible CAD alternatives and compare them under matched rendering conditions. A number is not a rule until its project scope, measurement method, status and exceptions are explicit.

Each parameter can be a candidate, trial, confirmed, superseded or HOLD. Store it in the [parameter registry](assets/parameter-registry.json). The figures above are explanatory schematics, **not real project CAD, measured results or manufacturing drawings**.

## Quality and evidence

| Level | Meaning |
| --- | --- |
| D0 | Explicitly marked placeholder or gauge |
| D1 | Sourced package envelope, placement and uncertainty |
| D2 | Functional decomposition and meaningful interfaces |
| D3 | Detailed actual engineering CAD candidate, relevant local and assembly checks |
| D4 | Product verification supported by supplier, physical or performance testing |

At engineering-design acceptance, target D3 high-detail geometry in relevant functional elements and use native-resolution, pixel-scale rendering review against the actual model. Unsupported evidence stays HOLD or unverified. D4 is not inferred from a beautiful render, geometry object count, bounding box or sampled clearance. Pixel-scale inspection detects visual issues; it does not establish arbitrary manufacturing precision or physical performance.

Review records separate source evidence, geometry readback, exact checks versus sampling, and unverified electrical, optical, thermal and manufacturing claims. The [engineering gates](references/engineering-gates.md) define these boundaries.

## Repository guide

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Skill entry point and fixed method requirements |
| [references/workflow.md](references/workflow.md) | S0–S5 stage map with inputs, outputs and review gates |
| [references/intake.md](references/intake.md) | Parse design references and confirm a scoped brief |
| [references/quantitative-design.md](references/quantitative-design.md) | Extendable measurable design tokens |
| [references/model-render-loop.md](references/model-render-loop.md) | Actual model and matched diagnostic rendering loop |
| [references/engineering-gates.md](references/engineering-gates.md) | Quality levels, real component detail and evidence limitations |
| [references/iteration.md](references/iteration.md) | Versioning, feedback, handoff and improvement |
| [assets/intent-brief.json](assets/intent-brief.json) | Intake and confirmation template |
| [assets/parameter-registry.json](assets/parameter-registry.json) | Project-scoped quantitative rules |
| [assets/review-record.json](assets/review-record.json) | Model/render verification and decision record |

## 中文说明

Aida Design Engineering 是一套不断迭代的工业设计工程规范。它不预设统一的产品风格，也不把某个项目的比例硬套到其他设计。

- **设计意图先行：** 解析实际意向图、文字需求和源模型，分层梳理可量化规则、功能约束与特殊例外。只就真正不清楚且影响结果的决策提问。
- **明确确认门：** 确认整体方向、量化 brief 和例外之后再进入正式建模。常规迭代回到 S2，不反复询问已确认的事项。
- **固定质量底线与灵活参数：** 始终重视真实高精度细节、功能子件、边缘纹理与装配，进行原生分辨率像素级渲染查验；具体形态、曲率和比例仍由当前设计决定。
- **证据闭环：** 同角度诊断渲染，回读真实几何，明确工程检查范围与未验证项；把确认的新要求、试行值及修改证据登记到本地参数表。像素级视觉审查不等于制造公差或物理性能证明。

版本 v0.2.3。仓库为通用设计工程方法、空白模板及经过本人授权的独立渲染对照图，不含项目私有 CAD、未公开设计量化数据、个人研究或本地路径。渲染器和 CAD 工具并未由此技能安装，实际工程效果需要源模型与独立验证。许可信息未指定。