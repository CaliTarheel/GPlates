# Design: portable Linux desktop distribution

## Problem statement and user evidence
GPlates desktop installation on Linux can fail when distro upgrades replace libraries required by an older DEB. Building from source or managing a container creates a barrier for scientists and worldbuilders who simply need to launch the application.

- https://discourse.gplates.org/t/release-gplates-as-snap-or-flatpak-for-linux/696 — June 2023 dependency failure; renewed request 31 July 2026; maintainer announced a Docker desktop image 24 September 2026.
- https://discourse.gplates.org/t/compilation-error-with-boost-1-77/452 — recurring dependencies discussion and renewed portable packaging request in July 2026.
- https://discourse.gplates.org/t/instaling-gplates-using-docker/3274 — 4 August 2026 report of Kubuntu 26.04 unable to satisfy Ubuntu 24.04 GPlates 2.5 package dependencies; container workaround.
- https://www.gplates.org/download/ and https://github.com/GPlates/GPlates/blob/main/BUILD-Linux.md — existing DEB and source/conda distribution routes.

## Proposed UX and functionality
Provide one optional versioned Linux desktop package with a maintained runtime, application-menu launch, normal local project opening, reconstruction and export without manual application-library resolution. Evaluate Flatpak first for desktop integration and maintained runtime; compare AppImage or portable archive if graphics, filesystem access or maintenance constraints make Flatpak unsuitable. Keep DEB, source and Docker routes. Explain permissions, supported distributions, known rendering limitations and diagnostics.

## Scope
Initial x86-64 pilot from current Qt6 upstream release infrastructure, one format, Ubuntu 24.04/26.04 and a non-Debian distribution such as Fedora. Support explicitly selected project and data folders, settings persistence and updates. Evaluate ARM64 separately.

## Non-goals
No new reconstruction algorithms, no requirement to switch existing installations, no simultaneous maintenance of every packaging format, no proprietary GPU-driver bundling, no weakening host security, no changes to pyGPlates wheels/conda packaging, and no claim that a package alone fixes Wayland or viewport defects.

## Acceptance criteria
- A clean supported desktop installs and launches the application from its menu without compiling, downgrading host libraries or manually resolving application dependencies.
- A documented smoke-test project opens GPML and rotations, reconstructs at two times, loads a georeferenced raster, displays globe and map projections, saves and exports to an explicitly granted folder, and reopens correctly.
- Test X11 and Wayland on representative Intel/AMD and NVIDIA graphics where available; report unsupported combinations and tested fallbacks. Include resizing and projection switching.
- Embedded Python draw styles, GDAL/PROJ data/plugins, Qt/Qwt and geodata work using the intended runtime. Check for unintended host library resolution.
- User-selected files remain accessible; settings persist through updates; missing access produces actionable errors. Avoid broad filesystem or network permissions merely for convenience.
- CI builds an identifiable artifact from an exact source revision, verifies runtime dependencies and runs available smoke tests; publish checksums, license notices and dependency provenance. Define rollback and security-update ownership before wider release.

## Likely affected components
CMake install layout, Qt6 conda dependency definitions, desktop entry and icon metadata, embedded Python/NumPy, GDAL/PROJ resources, OpenGL/GLEW context setup, release/version metadata, and GitHub Actions. Existing macOS/Windows standalone installs and Docker desktop image are references, not assumptions of compatibility.

## Suggested implementation approach
Inventory runtime dependencies and create a minimal proof of concept against upstream main. Choose a maintained compatible runtime, stage the CMake install, audit library resolution, test narrow project-folder permissions or file portals, and exercise rendering and export. Separate package defects from application defects. Add CI smoke tests and documented physical desktop validation. Submit packaging and CI implementation only after format and ownership review.

## Risks and open questions
Which runtime provides compatible GDAL, Boost.Python, Qwt and Qt? Can embedded Python and user scripts remain supported? How do GPU drivers, Wayland/X11, high-DPI and file access interact with the runtime? Who owns publishing and security updates? Is a portable archive simpler to maintain? Reproduce on current Qt6 development builds before assuming old 2.5 failures persist.

## Related work and duplication boundary
Upstream https://github.com/GPlates/GPlates/pull/35 adds a desktop entry and should be reused rather than duplicated. Upstream https://github.com/GPlates/GPlates/issues/10 concerns Wayland rendering; fork https://github.com/CaliTarheel/GPlates/pull/73 concerns viewport clipping. Existing Docker desktop distribution remains complementary; pyGPlates binary packages do not distribute the desktop GUI. This proposal is documentation only.
