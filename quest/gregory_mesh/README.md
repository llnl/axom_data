<!-- SPDX-License-Identifier: (BSD-3-Clause) -->

# GregoryMesh Blueprint examples

These are single domain, three dimensional Conduit Blueprint surface meshes with
explicit coordinates. Most meshes have one unstructured topology named `surface`;
`multiple_surfaces.yaml` has two named topologies sharing one coordinate set.
The closed meshes use outward facing facets and shared vertex indices.

| File | Vertices | Surfaces | Triangles | Quadrilaterals | Closed |
| --- | ---: | ---: | ---: | ---: | --- |
| `triangles.yaml` | 4 | 1 | 2 | 0 | No |
| `quadrilaterals.yaml` | 6 | 1 | 0 | 2 | No |
| `mixed.yaml` | 9 | 1 | 2 | 3 | No |
| `multiple_surfaces.yaml` | 9 | 2 | 2 | 3 | No |
| `tetrahedron.yaml` | 4 | 1 | 4 | 0 | Yes |
| `cube.yaml` | 8 | 1 | 0 | 6 | Yes |
| `sphere.yaml` | 42 | 1 | 80 | 0 | Yes |

`mixed.yaml` bends a connected patch out of the plane. `multiple_surfaces.yaml`
uses the same facets, divided between `southern_strip` and `northern_strip`.
`sphere.yaml` is a unit icosphere made by subdividing each face of an
icosahedron once and projecting its vertices onto the unit sphere.

Run the Quest example with any file in this directory:

```sh
quest_gregory_mesh_ex --input /path/to/axom/data/quest/gregory_mesh/multiple_surfaces.yaml --output-vtk multiple_surfaces.vtk
```

The VTK cell fields `surface_id` and `facet_id` identify the source topology
and facet, respectively.
