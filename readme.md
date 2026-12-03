# Grid Assistant

**From mesh to solver-ready CGNS.**

A free CGNS viewer that inspects your mesh, fixes what is wrong and hands the
solver a clean CGNS file.

![Grid Assistant](docs/media/main-window.png)

The person who builds a mesh is often not the person who uses it. With a mesh
from someone else, or an old file pulled from an archive, you cannot tell which
tool made it or how its boundary conditions were named until you open it. Grid
Assistant is the checkpoint right before the solver: open the mesh, check
quality metrics and boundary patches, rename and merge BCs, transform
coordinates or replicate periodic passages, and export a single CGNS file. It
runs offline.


## Use Cases

- **Format conversion** — read what a mesh generator produced and write it back
  out as CGNS
- **Boundary condition cleanup** — rename boundary patches, and merge scattered
  BC markers into one by name, pattern or type
- **Periodic duplication** — copy a single turbomachinery passage around the
  circumference to build a full annulus, or weld a half model about its
  symmetry plane into a full one
- **Quality checking** — aspect ratio, skewness, scaled Jacobian and other
  standard metrics, before the analysis
- **Geometry inspection** — cut a section on any plane to see the inside
- **Coordinate transforms** — align the mesh by rotation, translation, scaling,
  mirroring or an arbitrary 4x4 matrix

## Features

- Color-coded 3D view of boundary conditions, sections and zone connectivity
- Slice / cut planes (smooth or crinkle-cut) to inspect the interior
- Mesh quality metrics with histograms, per file or per zone, with chart/stats
  copy and export
- Mesh Check & Repair, with a negative-volume orientation fix
- Mesh adaptation (tetra/prism refinement from a solution field, 2D and 3D)
- Extrude a 2D mesh or a boundary into a new volume mesh
- Merge Files, and zone interfaces (matching or non-conformal)
- Transform tools: rotate, translate, scale, mirror, transform matrix,
  turbomachinery periodic copy
- Cleanup tools: merge boundary conditions, weld coincident nodes, fix
  degenerate elements
- Ruler for node-to-node distance, and screenshot capture
- Ribbon UI with dockable panels (tree, log, quality) you can rearrange

## Supported Formats

| | Formats |
|---|---|
| **Read** | CGNS, SU2, Gmsh (`.msh`), Nastran (`.bdf`/`.nas`/`.fem`), Abaqus (`.inp`), AFLR UGRID (`.ugrid`) |
| **Write** | CGNS (HDF5 or ADF) |

CGNS is currently the only export format. Meshes from other commercial codes
cannot currently be read — if you need them supported,
[contact us](https://www.clew.tech/en/contact/inquiry).

## Download

Download the latest release from the [Releases](../../releases) page.

## Documentation

- [User Manual (English)](docs/user-guide.en.md)
- [User Manual (Korean)](docs/user-guide.ko.md)

## System Requirements

- Windows 10 or later, or Linux (Ubuntu 22.04+ recommended)
- OpenGL 3.3 compatible GPU

## License

**Freeware** — free for both personal and commercial use, as-is, without
warranty. See
[LICENSE.txt](LICENSE.txt) and [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt)
for the third-party components (Qt 6, Qt Advanced Docking System and MMG are
LGPL; all are linked as replaceable shared libraries).

Grid Assistant sends anonymous usage statistics on each run (app version,
license type, OS/hardware family — no file, mesh or case data). This can be
disabled from Settings > Privacy.

Copyright (c) CLEW, Inc. All rights reserved.
