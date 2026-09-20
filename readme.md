# Grid Assistant

A desktop GUI for inspecting, cleaning up and converting CFD/FEA meshes.
**"Any format in, CGNS out."**

![Grid Assistant](docs/screenshot.png)

Grid Assistant does not generate meshes — it is the checkpoint a mesh passes
through *before* it reaches the solver: open what someone else (or another
tool) produced, verify it, fix what's wrong with the boundary conditions or
naming, and export the CGNS file your solver actually wants.

## Features

- Color-coded 3D view of boundary conditions, sections and zone connectivity
- Slice / cut planes (smooth or crinkle-cut) to inspect the interior
- Mesh quality metrics with histograms, per file or per zone
- Transform tools: rotate, translate, scale, mirror, transform matrix,
  turbomachinery periodic copy
- Cleanup tools: merge boundary conditions, weld coincident nodes, fix
  degenerate elements
- Ribbon UI with dockable panels (tree, log, quality) you can rearrange

## Supported Formats

| | Formats |
|---|---|
| **Read** | CGNS, SU2, Gmsh (`.msh`), Nastran (`.bdf`/`.nas`/`.fem`), Abaqus (`.inp`) |
| **Write** | CGNS, Nastran, Abaqus |

## Download

Download the latest release from the [Releases](../../releases) page.

## Documentation

- [User Manual (Korean)](docs/user-guide.ko.md) — an English manual is not
  available yet; if you need one, please open an issue.

## System Requirements

- Windows 10 or later, or Linux (Ubuntu 22.04+ recommended)
- OpenGL 3.3 compatible GPU

## License

**Freeware** — free to use as-is, without warranty. See
[LICENSE.txt](LICENSE.txt) and [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt)
for the third-party components (Qt 6 and Qt Advanced Docking System are
LGPL; both are linked as replaceable shared libraries).

Grid Assistant sends anonymous usage statistics on each run (app version,
license type, OS/hardware family — no file, mesh or case data). This can be
disabled from Settings > Privacy.

Copyright (c) CLEW, Inc. All rights reserved.
