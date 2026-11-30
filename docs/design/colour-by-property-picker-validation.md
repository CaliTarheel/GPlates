# Design: Discoverable, validated ColorByProperty styling

Status: design only; no application code. Reproduce against current upstream before implementing.

## Problem and user evidence

- [April 22, 2026: ColorByProperty draw style not applying colours](https://discourse.gplates.org/t/colorbyproperty-draw-style-not-applying-colours-to-shapefile-layer-in-gplates-2-5-0/3244). A user entered the visible shapefile attribute ID, but the style expects the internal path gpml:shapefileAttributes:ID. The configuration preview indicated selection without explaining why the geometry did not change colour.
- [May–June 2026: ColorByProperty with angularRadius, decimals?](https://discourse.gplates.org/t/colorbyproperty-with-angularradius-decimals/3258). A maintainer identified apparent integer truncation of gpml:angularRadius while ordinary XsDouble properties behaved correctly; the user had 10,593 features and wanted to avoid external transformations. This is a reported symptom, not a verified current-main root cause.
- [June–July 2021: ColourByProperty Help](https://discourse.gplates.org/t/colourbyproperty-help/334). A user could not distinguish a property/palette problem from an apparent reload/state problem. Range validation was suggested. Reinstalling ultimately restored operation, so this is supporting UX evidence, not proof of the same bug.

A valid style should be selectable without knowing GPML serialization names, and invalid or partial coverage should be distinguishable from legitimate colours.

## Proposed UX

In the existing Draw Style / ColorByProperty configuration, provide an editable property chooser scoped to the selected layer. Separate native GPML scalar properties and imported attributes; display human-readable names and unambiguous canonical paths. Show value type and unit where known. Retain an advanced manual path field and existing configuration format, including custom styles. For All Layers, identify the source layer and show mixed coverage rather than silently guessing.

When a property and palette are selected, show a bounded preview of actual resolved values, their range or categories, and sampled coverage: valid, missing/null, nonnumeric/unsupported, outside palette range, or unmatched category. Indicate when counts are sampled rather than exhaustive. Display palette mode and parse errors separately. A real zero must never be mistaken for a missing value. Preview must use the same typed resolution and palette mapping as rendering; do not infer data values from colours. Preserve existing explicit background/foreground/no-data palette semantics. Do not block a deliberate partial-coverage style.

For the reported measure precision problem, first reproduce with angularRadius values 0.05, 0.5, 0.99, 1.0, 3.5, and 7.5 degrees; verify the numeric value at each extraction and palette boundary. If current main still loses fractions, use a typed floating-point path, preserving units and precision rather than parsing an integer or formatting a display string. If fixed upstream, keep only the regression case and picker/diagnostics.

## Scope

Desktop built-in ColorByProperty style, property enumeration, configuration feedback, typed numeric resolution and tests. Read-only with respect to feature and collection data. Support existing single-valued scalar properties and imported attributes; unsupported or ambiguous multi-valued properties are labelled, not arbitrarily collapsed.

## Non-goals

No new GPML properties, no editing source attributes, no replacement of CPT syntax or palette renderer, no automatic rescaling/clamping, no general expression language, no new pyGPlates API, no flowline or raster-specific styling, no overhaul of custom Python style configuration.

## Acceptance criteria

1. A loaded shapefile with ID, including zero and null, lists ID as an imported attribute and resolves the correct canonical path without manual typing. An identically named native property is distinguishable.
2. Existing persisted/manual paths retain their behavior and survive a configuration round trip; invalid paths have an actionable message.
3. A GPML small-circle fixture with fractional angularRadius values reaches the continuous palette without unintended truncation. A palette beginning at 0.5 correctly distinguishes values below the domain from 0.5 and above. XsDouble and integer behavior remain unchanged.
4. Continuous and categorical CPT fixtures distinguish missing, unsupported, out-of-range and unmatched values while respecting existing palette rules. A malformed palette gives a separate diagnostic.
5. Switching layers or reloading a collection/palette invalidates stale previews. Sampling is bounded, cancellation or deferred refresh avoids UI stalls, and no data are modified.
6. Regression checks cover mixed feature types, nulls, duplicate display names, unsupported multivalued values, and legacy configurations. Verify 2D/3D consistency and Qt-supported platforms.

## Likely affected components

Draw Style dialog and style parameter editor (Qt), built-in Python ColorByProperty implementation and embedded property access bridge, typed GPML measure/property and imported attribute lookup, CPT reader/mapping and style tests. Confirm exact files against current main after upstream rendering refactors; do not reintroduce removed deferred ColourProxy paths.

## Suggested implementation approach

Reproduce both 2026 reports on a clean upstream build. Trace measure extraction separately from palette parsing. Introduce a shared read-only property descriptor/value resolver that returns typed values and explicit validity statuses, reusing existing property enumeration where possible. Keep canonical keys in serialized settings and show display labels only in the UI. Use bounded, revision-aware layer sampling to compute coverage and previews; invalidate on source/palette/time changes where the existing style evaluates time-dependent data. Implement picker and diagnostics separately from any numerical bug fix, then add fixtures and manual smoke tests.

## Risks and open questions

- How much of the current embedded Python style parameter API can expose layer-aware choices without changing third-party scripts?
- Does current upstream already resolve measure precision after the pyGPlates 1.1 property work? The desktop embedded bridge is not necessarily the same API; test both where relevant.
- Units, time-dependent or multi-valued values, null handling and categorical key conversions must remain explicit. No silent unit conversion or integer coercion.
- Very large feature collections and repeated Python calls can make exhaustive statistics expensive; use labelled bounded sampling and avoid per-render-frame scans.
- Existing custom styles and saved configurations must not change behavior unexpectedly. Provide a fallback manual entry.

## Related work and duplication check

CaliTarheel #2 (and upstream #34) implements a separate Absolute Age style, #53 places circular geometries, #75 designs flowline colour modes, and #74 designs raster sampling. None supplies a layer-aware ColorByProperty selector/validation. Checked fork open/closed PR inventory, upstream and fork issue searches and public PR/commit searches for ColorByProperty, angularRadius, measure and draw style. No direct equivalent surfaced; upstream PR search visibility is imperfect, so confirm during review. Keep this a design-only companion to the forum reports, not a claim that the precision bug is still present in main.
