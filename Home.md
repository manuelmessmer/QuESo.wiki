# QuESo Wiki

QuESo creates analysis-ready embedded finite-element models from STL triangle
meshes. It classifies a regular background grid, computes volume quadrature for
active cells, and clips boundary condition surfaces to the grid.

## Start Here

| Page | Contents |
| --- | --- |
| [Installation](Installation) | Build QuESo and configure the Python import path. |
| [Background Grid](Background-Grid) | Physical and parametric grid concepts. |
| [Settings](Settings) | Configure components, quadrature, and conditions. |
| [Python API](Python-API) | Create models and inspect generated data with `pyqueso`. |
| [Kratos Interface](Kratos-Interface) | Run structural analyses with Kratos. |
| [Component Info](Component-Info) | Inspect geometry, grid, quadrature, and timing results. |
| [Dictionary](Dictionary) | Work with `pyqueso.Dictionary`. |
| [Testing](Testing) | Run C++, Python, example, and Kratos tests. |

## Examples

- [Stanford bunny](https://github.com/manuelmessmer/QuESo/tree/main/examples/stanford_bunny): basic model creation.
- [Steering knuckle](https://github.com/manuelmessmer/QuESo/tree/main/examples/steering_knuckle): larger embedded geometry.
- [Kratos cantilever](https://github.com/manuelmessmer/QuESo/tree/main/examples/kratos_analysis/cantilever): single-component structural analysis.
- [Coupled Kratos cantilever](https://github.com/manuelmessmer/QuESo/tree/main/examples/kratos_analysis/cantilever_coupled): weak coupling between two components.
