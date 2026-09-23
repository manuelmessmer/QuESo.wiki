# Background Grid

QuESo embeds an STL triangle mesh in a regular three-dimensional background
grid. The grid can later serve as the computational mesh for an embedded
finite-element analysis.

```text
                            *--------*--------*--------*--------*  upper_bound_xyz
                           /        /        /        /        /|
                          *--------*--------*--------*--------* |
                         /        /        /        /        /  |
                        *--------*--------*--------*--------*   |
                       /        /        /        /        /    |
                      *--------*--------*--------*--------*     |
                     /        /        /        /        /      |
                    *--------*--------*--------*--------*       |
                    |        |        |        |        |      /
   y   x            *--------*--------*--------*--------*     *
   | /              |        |        |        |        |    /
   |/               *--------*--------*--------*--------*   *
   |----z           |        |        |        |        |  /
                    *--------*--------*--------*--------* *
                    |        |        |        |        |/
lower_bound_xyz --> *--------*--------*--------*--------*
```

## Physical Domain

`lower_bound_xyz` and `upper_bound_xyz` define the axis-aligned physical extent
of the grid. The grid must contain the complete component STL and all condition
STLs assigned to that component.

`number_of_elements` divides this box uniformly in the x, y, and z directions.
For example:

```json
{
  "lower_bound_xyz": [-1.5, -1.5, -1.0],
  "upper_bound_xyz": [1.5, 1.5, 11.0],
  "number_of_elements": [5, 5, 20]
}
```

## Parametric Domain

`lower_bound_uvw` and `upper_bound_uvw` define the parametric coordinates
associated with the physical grid.

- A B-spline grid uses one parametric domain for the complete patch.
- A hexahedral finite-element grid uses the configured parametric bounds for
  every cell, typically `[-1, -1, -1]` to `[1, 1, 1]`.

Volume integration points exposed by `element.integration_points` use this
parametric coordinate system.

## Cell Classification

After embedding, each grid cell is one of:

| State | Meaning |
| --- | --- |
| Full | Completely inside the component. |
| Trimmed | Intersects the component boundary. |
| Inactive | Outside the component or removed by configured volume filters. |

Only full and trimmed cells become active elements.

## Grid Types

| Value | Use |
| --- | --- |
| `b_spline_grid` | Uniform tensor-product B-spline background grid. |
| `hexahedral_fe_grid` | Uniform hexahedral finite-element grid. |

> [!IMPORTANT]
> A downstream solver must use the same physical and parametric grid definition
> as QuESo.

### Related

- [Settings](Settings)
- [Python API](Python-API)
