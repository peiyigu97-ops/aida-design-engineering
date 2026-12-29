---
name: aida-design-engineering
description: Translate industrial-design intent and render feedback into measurable, reusable CAD and rendering requirements. Use when modeling, refining, rendering or reviewing industrial products, mechanical components, consumer hardware or design systems; supports quantitative geometry, engineering granularity, and versioned learning.
metadata:
  short-description: Design intent compiler and model-render-feedback workflow
---

# Aida Design Engineering · v0.2.3

This is a progressively learned design workflow, not one fixed aesthetics preset. Human design judgment becomes explicit geometry, constraints, functional granularity and evidence. Render feedback is the next input to modeling.

## Load and execute
- Read [stage-gated workflow](references/workflow.md) as the governing stage map: inputs, outputs and confirmation gates; follow the specialized references for stage-specific techniques.
- Read [quantitative design](references/quantitative-design.md) when translating a visual or structural request into measurable parameters.
- Read [model-render feedback loop](references/model-render-loop.md) before modeling, rendering, or revising an industrial design.
- Read [engineering gates](references/engineering-gates.md) for component detail, assembly, physical function, and manufacturing claims.
- Use [iteration](references/iteration.md) when preserving feedback or handing work between agents/apps. Use the templates in assets to record evidence and version project-local design tokens.

## Workflow (S0–S5)
1. **S0 Capture intent:** exact requirement, why, visual reference, approved source version and scope. Distinguish aesthetic intent, engineering constraint, and unresolved assumption. If information is missing, start feasible reversible work; ask only about decisions materially affecting the result.
2. **S1 Translate and confirm:** turn subjective feedback into a measurable parameter, measurable relationship, functional interface or quality gate. Choose the measurement and units; normalize by a meaningful local characteristic size where appropriate. Do not invent a universal constant.
3. **S2 Execute:** build actual reversible CAD using source geometry and real component evidence, preserving approved features and compatibility. Deliver functional detail rather than decorative complexity.
4. **S3 Observe:** render the actual model under diagnostic lighting at consistent viewpoints; use highlight flow, silhouette, section and material distinction to discover problems. Compare A/B with the same camera.
5. **S4 Measure and verify:** read actual output geometry, check local/whole assembly, report what is exact, measured, sampled and unverified. A renderer is not proof of working electronics, optics, strength, tolerances or heat.
6. **S5 Learn:** update the project profile and rule registry immediately after a new measurable requirement or confirmed correction. Mark unvalidated values as trial/HOLD. Increment/review the Skill version when the general reusable workflow changes. Preserve previous revisions and state why each rule exists.

For every modeling/rendering batch, record skill version, relevant rule IDs, actual model outputs and acceptance status. Apply the skill rather than merely quote it. A single editor should integrate native CAD; parallel agents may independently research/validate. Avoid repeated planning without a tangible outcome and avoid fake certainty.

## First gate: design intent intake (v0.2.1)
At project kickoff or a major design direction change, follow [design intent intake](references/intake.md) and use assets/intent-brief.json. Parse images/prompt/source materials before asking questions; classify explicit and derivable rules, flexible exceptions, and unknown/conflicting requirements. Confirm the overall intent/quantitative brief and exceptions with the designer **before committed modeling**. Within already-confirmed scope, proceed with small reversible modeling iterations without unnecessary repeated authorization. Incorporate later review feedback as versioned rules.

## Fixed quality floor (v0.2.2)
Across every project, maintain an ultra-high detail standard: target D3-level functional decomposition and actual CAD geometry for relevant components and interfaces, including real subcomponents, intentionally designed edge transitions, meaningful texture and assembly. D0–D2 can be used for honestly marked early-stage or unsupported candidates, not passed off as finished. Inspect diagnostic renders at native resolution and pixel scale, compare the rendered features against actual geometry/materials, and correct discrepancies before acceptance. Pixel-level visual inspection is not a numerical tolerance, fabrication capability, or proof of physical function. Form, curve family, proportions, offsets, texture parameters and other visual/engineering quantities remain project-scoped and configurable; never invent unsupported subcomponents or precision simply to satisfy a detail target.
