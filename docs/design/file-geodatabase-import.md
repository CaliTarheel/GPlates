# Design: Direct File Geodatabase vector import
Status: proposal only; no implementation.

## Problem and user evidence
On 7 December 2026, Bruce Eglington reported that converting ArcGIS Pro 3.2+ geodatabases to Shapefile can fail because of 64-bit OBJECTIDs. The reply notes existing GeoPackage/GeoJSON reading, no direct FileGDB support, and an external GDAL conversion workaround. [Forum discussion](https://discourse.gplates.org/t/does-gplates-plan-to-support-geodatabases/3300).
Avoid requiring an intermediate conversion and make any field or identifier loss explicit. [GDAL OpenFileGDB documentation](https://gdal.org/en/stable/drivers/vector/openfilegdb.html) documents directory datasets, multilayer access, GDAL 3.9 Integer64 support and GDAL 3.10+ caveats for sparse 64-bit OBJECTIDs. [Earlier export report](https://discourse.gplates.org/t/trimmed-attribute-table-column-when-exporting/3238) reinforces the need for attribute fidelity but describes a separate defect.

## Proposed UX
File > Open Feature Collection offers a File Geodatabase folder selector (including native .gdb directories). Inspect available vector feature classes, geometry types, CRS and approximate counts; select one or more spatial layers. Each selected layer loads as a separately identifiable collection with source dataset/layer provenance and existing property mapping controls. Report unsupported fields, geometries, CRS failures and identifier fidelity warnings before committing loaded collections. Do not silently import only the first layer. Save edited data as a new supported collection; original database remains untouched. If the driver is unavailable, explain why and suggest converting the desired layer to GeoPackage.

## Scope and non-goals
Read-only local FileGDB vector import initially, capability-gated to the bundled GDAL version. Ordinary geometry and representable attributes only; explicitly identify unsupported geometry types and field domains. No FileGDB write/update, enterprise geodatabase connections, raster support, relationship/domain editing, arbitrary GDAL driver enumeration, or promise of universal lossless conversion. GeoPackage reconstruction export is related but separate. Do not claim GPML can store every native field type without verification.

## Acceptance criteria
- Import a multi-layer ArcGIS 10+ .gdb directory without changing its contents; choose individual layers or several, with duplicate layer names distinguishable.
- Test points, lines, polygons (including holes and multipart), projected CRS, null fields, Unicode names, and nonspatial layers. Preserve existing GPlates coordinate conventions; report unsupported curves or explicitly approved linearization.
- Test ordinary Integer64 values above 2^31 and values near/beyond 2^53. Preserve exact identity as a lossless supported representation (e.g. decimal string with explicit source type) or report inability to preserve it; never silently cast to 32-bit or double. Distinguish GDAL FID, OBJECTID and GPlates feature ID. Reject or flag nonfaithful sparse OBJECTIDs; do not manufacture original identifiers from GDAL fallback IDs.
- No driver, invalid folder, unreadable layer, cancelled selection or failed CRS transformation produces actionable diagnostics and no unintended partial load. Keep existing file formats unaffected.
- Project reopen resolves dataset and layer or requests relinking; do not replace source on Save. Verify fixtures against independently read GDAL data.

## Likely components and implementation approach
Audit current FeatureCollectionFileFormatRegistry, OGR vector reader/property mapping, Qt open-file/collection manager, and project/session serialization; exact class names and paths to confirm on current main. First reproduce using published GPlates 2.5 and current upstream, then prototype driver capability detection and dataset/layer enumeration through existing GDAL APIs. Reuse geometry and CRS conversion; design exact integer/identity representation before enabling import. Add synthetic fixture tests and packaged-build tests across OSes. Do not add a second OGR stack.

## Risks and open questions
GDAL versions differ by platform; sparse 64-bit OBJECTID support is incomplete even when available. How does current GPML represent arbitrary 64-bit attributes without loss? How should a read-only layer be serialized in a project? How should curved features and feature dataset hierarchies be presented? Can an import be transactional across multiple selected layers? Large databases need cancellable enumeration and loading. Source format restrictions must be visible rather than implied away.

## Related work
Fork #68 merges collections; #77 covers reconstructed-export attribute fidelity; upstream #94 fixes OGR I/O issues and notes first-layer-only reading. These are complementary, not direct FileGDB import implementations. Check upstream direction before coding; close or narrow if native support lands.
