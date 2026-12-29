# Design intent intake / 设计意图解析与设计基准确认

This stage runs at the start of a new project, when introducing a new system or major visual direction, or when the designer explicitly changes core constraints. Do not force full reapproval on small reversible revisions within an already confirmed direction.

## 1. Read and extract before asking
Read the actual provided intent images, sketches, annotated images, prompt, reference CAD, written requirements, and relevant confirmed project records. Separate each input's scope and source. Observe silhouettes, proportions, hierarchy of forms, curves, curvature transitions, material/lighting intent, functional interfaces, manufacturing constraints and engineering detail expectations. A visual reference provides design intent, not exact dimensions by itself; use actual CAD/source or explicit scale for quantitative measurement.

Classify each finding:
- Explicit: user directly specified and current.
- Derivable: can be quantified or inferred with a clear method, e.g. R/D for families of edges, normalized curvature along nested curves, repeat patterns.
- Exception: flexible surfaces, unique/transitional parts, functional holes or component interfaces that do not follow the dominant rule; record separately, not forced into a ratio.
- Unknown/conflicting: missing scale or data, unclear choice, or requirement/source conflict. Ask only these genuinely open decision points, give concrete options and consequences; do not ask the designer to repeat facts already supplied.

## 2. Confirm the brief before committed build
Produce a compact structured intent map: goals/function, hierarchy and references, explicit anchor shapes, parameter tokens with source/method/status, flexible exceptions and alternative interpretations, acceptance views, engineering level, initial modeling sequence. Show a quick reference/markup comparison or reversible test if useful for resolving uncertainty. Present measurable and qualitative requirements to the designer, confirm the overall design direction and exception choices. Do not start committed design geometry dependent on unresolved major decisions before confirmation. Only do clearly independent reversible analysis/preparation or optional comparison while waiting.

## 3. Model → render → review
After overall confirmation, execute actual CAD in meaningful batches and use the model-render loop. Inspections feed targeted changes rather than restarting discovery. Route new corrections:
- New quantitative target: immediately record in parameter registry and version the relevant workflow/rule, status as trial or confirmed according to evidence.
- New aesthetic observation: translate into a measurable feature/criterion if possible and compare real A/B; ask only where subjective choice genuinely matters.
- New functional/manufacturing issue: identify real source/interface and verify proposed repair.
- A confirmed project-specific exception does not become a universal constant. Keep source, rationale, scope and prior version.
