# Engineering granularity and validation

| Level | Meaning | Minimum evidence |
|---|---|---|
| D0 | explicitly marked placeholder or gauge | role and status |
| D1 | package envelope | dimensions, reference, placement, uncertainty |
| D2 | functional decomposition | real distinct elements and meaningful interfaces |
| D3 | engineering CAD candidate | detailed actual geometry, source-compatible mechanical/electronic interfaces, local and assembly checks, manufacturability constraints and traceable assumptions |
| D4 | product verification | physical/vendor/testing evidence: assembly, tolerances, electrical, thermal, optical, durability or other relevant performance |

Target D3 for key components when engineering intent demands it. D4 requires evidence. Number of objects or rendering complexity is not a grade.

## System gates
- Aesthetics and geometry: actual contours, clean transitions, coherent visible edges and surface details; based on real source rather than arbitrary projection. Use scaled edge treatments and intended continuity; differentiate visual finish and manufacturing.
- Assembly: real housing walls, support parts, fasteners, positioning, adhesive, clearance, separability, service path, motion and assembly order; existing features should be discovered rather than duplicated.
- Electronics/interfaces: real vendor-backed or explicit concept package; substrate, terminals, pads, copper, insulation, shielding, connector seating and real cable strain; no fake wiring or claims of electrical continuity from geometrical touching.
- Optical/sensing when applicable: real optical axes, sampling/clear aperture/field of view, housing interface, lens/sensor layers and alignment; no claim of optical performance based on colored mesh.
- Power/thermal/mechanics: define material and load paths, heat flow toward intended sinks, safety and tolerances, energy and charging interfaces; use physical evidence rather than stacking fake components. Keep unsupported values as assumptions.
- Manufacturing and CMF: wall thickness, process, draft, tooling, adequate radii and allowable surface finishing, loads, quality validation. Surface details should represent meaningful geometry or specified material treatment and respect function.

## Evidence classes
A: supplier CAD/datasheet/physical measurement; B: observed reference/teardown; C: documented concept estimate. Distinguish source identity and validity from computational method: bounding-box separation, mesh/point/section sampling, exact BRep solids and physical tests. A sample pass is not global or continuous-motion clearance. For all major decisions give scope, method, sample coverage/uncertainty, unresolved cases, and reversible path.

## Deliverable
Versioned source-linked independent CAD, object identification, replacements/additions/HOLD, closed solids where intended, actual geometry readback, actual same-angle views and local sections, check for duplicates and motion as appropriate. Use assets/review-record.json as a starting point. Do not stop all useful work simply because one discipline awaits test data; isolate it and continue verified work.

## Universal detail and rendering quality floor (v0.2.2)
For all projects at engineering-design acceptance, target D3-level detail in relevant functional elements: genuine subcomponents, edge treatments and transitions, meaningful texture or assigned material finish, assemblies, interfaces and fastening/connection details supported by evidence. A missing source remains explicitly unknown, candidate or HOLD; do not fabricate elements or label placeholders as validated. At render review, inspect the native-resolution output at pixel scale (including close-ups of critical edges, seams, texture rhythm, highlights, fit and occlusion), compare against actual geometry/material assignment, and record the defect, relevant feature and correction. Actual geometry and physical evidence determine dimensions/tolerances and manufacturability. Pixel-scale inspection is a visual QA method, not an arbitrary tolerance or claim of fabrication precision. Designers retain control of form, curve, ratio and other project-dependent parameters.
