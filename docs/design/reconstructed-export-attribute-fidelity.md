# Design: Preserve source attributes in reconstructed geometry exports

Status: proposal only; no application changes. Reproduce against current upstream before implementing.

## Problem and evidence
A GPlates 2.5 / Windows 10 user reported on 9–14 April 2026 that six of 39 input attribute columns disappeared from reconstructed geometry exports, including geological region, microfacies and depositional environment. The source GeoPackage showed the attributes in GPlates; GeoJSON, Shapefile and OGR-GMT exports, and a pyGPlates reconstruction/export attempt, reportedly lost fields. A smaller 25-column dataset worked. Saving via Manage Feature Collections preserved attributes but wrote unreconstructed geometry, which is not a substitute. The user supplied the original privately to a maintainer; it is not available here.
Source: https://discourse.gplates.org/t/trimmed-attribute-table-column-when-exporting/3238
The public discussion does not establish the root cause or a current-branch reproduction. Do not assume a fixed column cap or a GDAL-only bug. Recent upstream file I/O fixes (#94, #135) address other export failures but do not describe this specific field-loss case.
Related: https://github.com/GPlates/GPlates/pull/94 and https://github.com/GPlates/GPlates/pull/135.

## Proposed UX
- In Export > Reconstructed Geometries, retain all eligible source attributes by default, consistent with existing export semantics, plus the requested reconstruction metadata.
- Before writing, derive a field plan per actual output layer/file: source field, intended output name, type, nullability, and generated metadata provenance. Show a compact summary of preserved, renamed, converted or unsupported fields, with expandable details; no modal interruption for lossless exports.
- If a format cannot faithfully represent an attribute, explain why and offer the choice to change format/settings, cancel, or explicitly accept loss. A collision between a source field and generated reconstruction metadata must never silently replace the source field. Names shortened by a driver must remain distinct, and the mapping must be available in the export report.
- Surface unexpected writer/schema failures as errors or explicit partial-output status with the affected file and field; do not show unqualified success. For unattended/batch export and pyGPlates, expose actionable diagnostics using the existing error/reporting conventions rather than a GUI prompt.
- Do not mutate input collections, attributes or reconstruction time.

## Scope
Reconstructed rigid-feature vector exports through supported OGR drivers and the corresponding pyGPlates exporter; source attribute schema and values, not a new geometry engine. Start with GeoJSON, Shapefile and OGR GMT as reported. Verify exact available format list on current main. Extend only to other exporters sharing the same path where tests justify it.

## Non-goals
No new GDAL drivers, new scientific attribute definitions, arbitrary schema editor, changes to plate assignment/rotation or coordinate mathematics, wholesale project export redesign, or promises of lossless conversion into inherently limited formats. No changes to ordinary Feature Collection Save except shared fixes proven necessary.

## Acceptance criteria
1. A generated, redistributable fixture with 39+ ordered source fields (including last six sentinel fields, numeric/string/null values and long names) is reconstructed at 5 Ma under a nonidentity rotation. On a lossless supported driver, each eligible feature retains every representable source value and the output geometry is still reconstructed.
2. Verify 25, 39 and 80 fields; heterogeneous feature schemas, multiple input collections, separate and combined output, and several rotation/input filenames. Check attributes by feature identity rather than output row order; ensure null/missing states are not confused. Check actual output with an independent reader and compare field mappings and representative values.
3. Exercise generated metadata/source-name collisions, driver name shortening, duplicate names after normalization, unsupported field types and width/precision limits. No silent overwrite or omission; report the exact mapping or reason. Explicitly accepted lossy export is labeled as such.
4. Same fixtures run through desktop and pyGPlates where equivalent settings are available. No regression for simple existing exports, time/anchor metadata, geometry splitting, dateline behavior or existing no-geometry handling.
5. A failed field creation or write is observable and identifies the affected output; unrelated existing files and source data are not removed. A failed export cannot be mistaken for a complete one.
6. If the original symptom cannot be reproduced on current main, document tested versions and fixtures; narrow or close this proposal rather than introduce speculative code.

## Likely affected components
Shared reconstructed geometry export / OGR writer in src/file-io; attribute mapping and key-value dictionary extraction; GUI reconstructed-geometry export strategy/configuration and status reporting; pyGPlates reconstruction/export API and exception translation; unit and integration tests. Exact classes and driver behaviors to be confirmed by tracing current main.

## Implementation approach
1. Establish failing synthetic fixture and compare ordinary saves with reconstructed export, inspect schema before and after metadata augmentation, and record GDAL field creation return codes and actual field definitions. Compare single- and multi-source modes. Request anonymized repro only if synthetic data is insufficient.
2. Trace attribute enumeration, schema union, generated fields and positional/name mapping; fix the smallest confirmed loss path, not a guessed cap. Preserve source values by stable field identity and avoid assuming driver field indices match requested indices.
3. Introduce a shared field-plan/result diagnostic only if necessary; validate driver-normalized schema before feature writes where feasible, map names/indices explicitly, check actual write status and propagate errors. Test current upstream behavior after #94/#135.
4. Add GUI preview/summary and noninteractive diagnostics around that shared plan; avoid requiring an expensive full-feature scan on every animation frame. Document format constraints and reproducible tests.

## Risks and open questions
Different drivers may coerce names/types/widths or infer schemas; preserve compatibility with existing exported names where possible and make intentional changes explicit. Large time series could make full schema validation costly. Generated reconstruction-file metadata may vary across time or collections. Some formats have multiple geometry-type files; validate each independently. Decide whether to fail or permit explicitly accepted partial export in scripting without breaking callers; avoid deleting a valid prior result on failed writes. Whether missing attributes are caused by source order, schema collision, driver behavior or export logic is unresolved. Coordinate with upstream maintainer who received the private sample.

## Duplicate check
Reviewed open and closed fork/upstream PR and issue searches for export, attributes, columns and truncation. Fork #40 plans export timestamps/manifests rather than field fidelity, #68 combines collections, #76 validates styling; upstream #94 and #135 repair other file/export errors. None reviewed establishes a fix for this specific symptom. This proposal is conditional on a current reproducible failure or independently useful loss reporting; no implementation code.
