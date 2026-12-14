# Design: Explicit virtual geomagnetic pole visibility policy
Status: proposal only; no implementation.

## Problem and evidence
On 6 December 2026, Bruce Eglington reported that explicit GPML begin/end ages override the existing VGP visibility options, forcing omission of feature ages to use those controls. The request is for always-visible, symmetric age window, or specified begin/end modes. [Forum report](https://discourse.gplates.org/t/issue-with-visible-time-range-for-vgp/3299). The observed behavior has not yet been reproduced against current main.

## Proposed UX
In the reconstruction layer's existing VGP visibility controls, provide three explicit policies: Always (subject to reconstructability and other global/layer visibility settings); Average age ± N Ma; Feature begin/end (GPML validTime). Explain what happens when a selected policy cannot evaluate a missing or invalid age. Show an optional reason or count for unavailable poles. Do not remove or rewrite scientific validTime or averageAge properties. Distinguish visual filtering from scientific existence and reconstruction validity. For the first two modes, users must know whether poles outside their stored validTime can actually be reconstructed; never silently use an identity rotation when no valid circuit exists. If necessary, offer a clearly marked visualization-only policy after scientific review.

## Scope and non-goals
Per-layer VGP visual policy, including pole/site and uncertainty glyph consistency. Retain existing geometry/error ellipse calculations and scientific metadata. No bulk validTime editing, arbitrary feature lifetime overrides, changes to rotations, exported scientific validity, or a generic rendering overhaul. Do not change global reconstruction behavior for non-VGP features.

## Acceptance criteria
- Reproduce the reported interaction with a synthetic VGP having averageAge 100 Ma, begin 110 Ma, end 90 Ma, and a layer window ±20 Ma; compare a feature without explicit validTime. Test times 79, 80, 90, 100, 110, 120, 121 Ma with a valid rotation circuit.
- Feature begin/end mode includes 90–110 Ma inclusive, regardless of the average-age window. Age-window mode includes 80–120 Ma inclusive, where scientifically reconstructable; always mode is not implicitly narrowed by explicit validTime if the approved visualization-only reconstruction semantics permit it. If reconstruction outside validTime is not valid, provide an explicit unavailable reason and obtain upstream agreement before enabling this override.
- Missing average age, negative/nonfinite window, missing/malformed validTime, distant past/future endpoints and rotation gaps have explicit documented behavior; no guessed ages or rotations. Validate older-to-younger ordering.
- Site, pole and ellipse/circle change coherently; unrelated feature types and existing global visibility controls stay unchanged.
- Switching modes is reversible and leaves GPML, dirty flags and scientific export semantics unchanged. Legacy projects retain their effective behavior on load (migration/default policy to agree upstream); new policies are persisted where layer parameters are supported.
- Test layer redraw, reopening projects, two layers with different policies, exact time boundaries and missing rotation coverage.

## Likely components and implementation approach
GPlates 2.5 source identifies ReconstructVisualLayerParams and ReconstructionGeometryRenderer::visit(reconstructed_virtual_geomagnetic_pole_type) with an age-based show_vgp predicate. [Public source reference](https://fossies.org/dox/gplates_2.5.0_src/ReconstructionGeometryRenderer_8cc_source.html). Confirm current upstream and locate corresponding Qt layer options, VGP reconstruction method/feature eligibility and project serialization. Trace where validTime filters candidates before render; a renderer-only change may not suffice. Establish a read-only policy decision with explicit availability reasons, then design a VGP-specific path only if scientifically justified. Unit-test truth table and integration-test actual rendering with identity AND nonidentity valid rotations; do not change common model eligibility rules.

## Risks and open questions
Should Always mean always render even outside feature validTime, or always within scientifically valid reconstruction? What is the intended reference frame of an out-of-lifetime VGP? Is a visualization-only override sufficient and how to mark it? Should an absent validTime mean unrestricted in that mode? How to migrate existing project settings without changing legacy results? Rendering and export must not imply different scientific validity without labeling. Obtain upstream/paleomagnetist review before implementing.

## Related work
Fork #64 proposes editing validTime on features, which is intentionally not this solution; #76 concerns property colouring. Upstream #15 concerns settings persistence generally; #94 mentions .vgp file I/O, not this rendering policy. No duplicate design found in available fork/upstream PR/issue searches.
