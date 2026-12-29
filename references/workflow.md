# Stage-gated design engineering workflow

The process is a dependency graph, not a checklist that can pass on appearances. Carry the project brief, parameter register, model identifiers, diagnostic views, verification status, and unresolved items forward. Small reversible corrections inside the approved direction return to the build stage; do not repeat intake. A major new direction, new system or changed core constraint returns to S0/S1.

| Stage | Inputs | Work and required outputs | Exit / confirmation gate |
|---|---|---|---|
| S0 — Parse | Intent images, prompt, sketches, reference CAD/materials, known constraints and approved versions | Source/scope manifest; explicit evidence, derivable quantitative rules with methods, flexible exceptions, unknowns and conflicts | Inputs and uncertainties are mapped; ask only materially unresolved decisions, with options. |
| S1 — Confirm the brief | S0 map and initial candidate parameters | Scoped brief: goal, form hierarchy, current rules/targets or trial status, functional constraints, exceptions, acceptance views, detail target, sequence | **Designer confirms** direction and exception choices before committed build. Until then, only independent reversible analysis/preparation. |
| S2 — Build actual CAD | Confirmed brief; source geometry/components; parameter registry and previous verified baseline | Versioned reversible candidate, measured geometry where available, object/interface identity, preservation and change scope; D3 detail target, provisional unknowns marked | Actual source-linked candidate exists and known constraints are checked; hold unresolved critical interfaces, not unrelated useful work. |
| S3 — Diagnose in renders | S2 candidate, baseline, documented views and material/light intent | Actual same-camera/lighting A/B and overall, critical native-resolution close-up or section; pixel-scale observations tied to features and geometry/material | Images genuinely match candidate; record visual defects, not a declaration of physical validity. |
| S4 — Measure & review | S2 geometry, S3 diagnostics, approved criteria and actual supplier/physical evidence | Readback, scoped engineering checks, comparison with rules, evidence and method limits, reviewer verdict and corrective proposals | Distinguish **passed / failed / HOLD / unverified**. Designer reviews aesthetic/requirement outcomes; never convert unknowns or sampled tests into a fake pass. Failed or corrected item returns to S2; major direction change returns to S0/S1. |
| S5 — Record and learn | S4 decisions, measurements, exact versions and open issues | Scope-specific registry update, evidence/decision ledger, dated version and change rationale, handoff, next batch or final acceptance | Confirmed requirement and verified outcome remain distinct. Designer acceptance finishes current scope; unresolved work is clearly handed off. A new reusable method is promoted/versioned only where supported. |

## Invariants

- Confirm direction **once per material scope**, not per routine reversible edit. Explicit changed project constraints trigger the affected gates, not automatic reapproval of unrelated work.
- Uncalibrated ratios/parameters are candidates or trials. Keep physical evidence, engineering tolerance and visual quality distinct.
- The quality floor stays fixed (D3 functional detail target and native-resolution pixel-level render QA); the project's aesthetic and quantitative variables remain configurable.
- Do not mistake images, model layer names, measurements of inputs, bounding boxes or a sample pass for checked output geometry or proved hardware performance. Keep unsupported decisions HOLD or unverified and report the scope of work accepted.
- Record exact stage inputs/outputs, decisions, relevant parameter IDs, generated model version, checks and unresolved issues. This makes every loop reviewable instead of silently replacing the prior baseline.

Use [intent intake](intake.md), [quantitative design](quantitative-design.md), [model-render diagnostics](model-render-loop.md), [engineering gates](engineering-gates.md) and [continuous iteration](iteration.md). Templates live in [assets](../assets/).