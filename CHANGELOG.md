# Changelog

## [0.11.3] - 2026-12-01

- Improved UI styling and mesh quality charts.

## [0.10.3] - 2026-10-15

- **Extrude**: sweep a 2D mesh, or a boundary, into a new volume mesh.
- **Add Slice** places the cut plane with a gizmo in the 3D view.
- Fixed tree/list checkboxes sometimes rendering blank.
- Smaller UI fixes and improvements.

## [0.9.1] - 2026-10-02

- **Mesh adaptation** (Adapt Mesh): refines a tetra/prism hybrid mesh from a
  solution file, in 2D and 3D, with a preview before committing to a run.
- **Merge Files** and **zone interfaces** (matching or non-conformal), from
  the tree's right-click menu.
- **Extract Surface Mesh**, and Mesh Check & Repair can now fix
  negative-volume (inverted) cells and shows its progress on large meshes.
- Reads AFLR UGRID (`.ugrid`) files.
- Properties shows what a mesh is made of (element types by share of total).
- Zooming in no longer makes the mesh disappear.
- Right-click the Quality chart or Statistics to copy or save it.
- Linux: added a `.deb` package with a self-contained bundle.
- Many dialog-sizing and smaller UI fixes.

## [0.7.2] - 2026-09-17

Initial public release.

- Color-coded 3D view of boundary conditions, sections and zone connectivity
- Slice / cut planes (smooth or crinkle-cut), targetable per file or zone
- Mesh quality metrics with histograms, computed on demand in the background
- Transform tools: rotate, translate, scale, mirror (with weld), transform
  matrix, turbomachinery periodic copy, turbo rotation
- Cleanup tools: merge boundary conditions, fix degenerate elements
- Ruler and screenshot capture
- Reads CGNS, SU2, Gmsh, Nastran and Abaqus; writes CGNS
- Windows and Linux builds
