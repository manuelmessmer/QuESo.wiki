# Settings

`QuESoSettings.json` defines global behavior, one or more embedded components,
and optional boundary condition surfaces.

```json
{
  "global_settings": {
    "echo_level": 1,
    "write_output_to_file": true,
    "output_directory_name": "queso_output"
  },
  "components": [
    {
      "component_name": "main",
      "input_filename": "data/geometry.stl",
      "background_grid_settings": {
        "grid_type": "b_spline_grid",
        "lower_bound_xyz": [-1.0, -1.0, -1.0],
        "upper_bound_xyz": [1.0, 1.0, 1.0],
        "lower_bound_uvw": [0.0, 0.0, 0.0],
        "upper_bound_uvw": [1.0, 1.0, 1.0],
        "polynomial_order": [2, 2, 2],
        "number_of_elements": [8, 8, 8]
      },
      "trimmed_quadrature_rule_settings": {},
      "non_trimmed_quadrature_rule_settings": {
        "integration_method": "Gauss"
      }
    }
  ],
  "conditions": []
}
```

> [!IMPORTANT]
> Relative input and output paths are resolved relative to
> `QuESoSettings.json`, not the current working directory.

## Global Settings

`global_settings` is optional. Its values are applied to every component.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `echo_level` | integer | `1` | Console output level. |
| `write_output_to_file` | boolean | `true` | Write elements, integration points, condition meshes, and component info. |
| `output_directory_name` | string | `"queso_output"` | Root output directory. |

Each component writes to:

```text
<output_directory_name>/<component_name>/
```

## Components

`components` is a required, non-empty array.

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `component_name` | string | Yes | Unique identifier matching `[A-Za-z_][A-Za-z0-9_]*`. |
| `input_filename` | string | Yes | Component STL file. |
| `background_grid_settings` | object | Yes | Physical and parametric background grid. |
| `trimmed_quadrature_rule_settings` | object | No | Quadrature settings for trimmed cells. |
| `non_trimmed_quadrature_rule_settings` | object | No | Quadrature settings for full cells. |

### Sharing a Grid

Components can share a background-grid definition:

```json
{
  "component_name": "ComponentB",
  "input_filename": "data/component_b.stl",
  "background_grid_settings": {
    "from_other_component": "ComponentA"
  }
}
```

The alias object must contain only `from_other_component`. Chained aliases and
self-aliases are rejected.

## Background Grid Settings

All values are required unless the component uses `from_other_component`.

| Key | Type | Description |
| --- | --- | --- |
| `grid_type` | string | `b_spline_grid` or `hexahedral_fe_grid`. |
| `lower_bound_xyz` | three numbers | Lower physical grid bound. |
| `upper_bound_xyz` | three numbers | Upper physical grid bound. |
| `lower_bound_uvw` | three numbers | Lower parametric bound. |
| `upper_bound_uvw` | three numbers | Upper parametric bound. |
| `polynomial_order` | three integers | Polynomial order in each direction. |
| `number_of_elements` | three integers | Cell count in each direction. |

See [Background Grid](Background-Grid) for the relation between physical
and parametric bounds.

## Trimmed Quadrature Settings

These settings control moment fitting in cells intersected by the component
boundary.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `moment_fitting_residual` | number | `1e-10` | Target relative residual for point elimination. |
| `min_element_volume_ratio` | number | `1e-3` | Remove trimmed cells below this active-volume ratio. |
| `min_num_boundary_triangles` | integer | `100` | Minimum boundary discretization used during trimmed-domain construction. |
| `neglect_elements_if_stl_is_flawed` | boolean | `true` | Remove cells whose reconstructed boundary is too poor for reliable quadrature. |
| `activate_fictitious_domain_with_alpha` | number | Not set | Add fictitious-domain integration with the given weight scale. |

> [!TIP]
> Set `min_element_volume_ratio` to `0.0` when every non-empty trimmed cell must
> remain active.

## Full-Cell Quadrature Settings

`non_trimmed_quadrature_rule_settings.integration_method` selects the rule used
for full cells. The default is `Gauss`.

| Value | Description |
| --- | --- |
| `Gauss` | Full tensor-product Gauss rule. |
| `Gauss_Reduced1` | First reduced Gauss rule. |
| `Gauss_Reduced2` | Second reduced Gauss rule. |
| `GGQ_Optimal` | Optimal generalized Gaussian quadrature. |
| `GGQ_Reduced1` | First reduced GGQ rule. |
| `GGQ_Reduced2` | Second reduced GGQ rule. |

GGQ rules are intended for B-spline grids. They reduce the point count by using
the continuity of the B-spline basis. See
[Generalized Gaussian quadrature rules for multi-patch isogeometric analysis](https://doi.org/10.1016/j.cma.2022.115584).

## Conditions

`conditions` is an optional array. Condition IDs are positive integers and must
be unique across the complete settings file.

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `condition_id` | integer | Yes | Globally unique condition identifier. |
| `component_name` | string | Yes | Component that owns the condition. |
| `input_filename` | string | Yes | STL surface to clip against the component grid. |
| `condition_type` | string | No | Condition interpretation. |
| `modulus` | number | No | Load magnitude. |
| `direction` | three numbers | No | Load direction. |
| `value` | three numbers | No | Prescribed displacement. |
| `penalty_factor` | number | No | Penalty coefficient. |
| `coupling_partner` | string | No | Slave component name for coupling. |

These optional fields are passed through to the component condition settings.
They can be used by downstream applications or for application-specific data.
The Kratos interface applies the stricter requirements listed below.

### Kratos Condition Types

| Type | Required fields |
| --- | --- |
| `PenaltySupportCondition` | `value`, `penalty_factor` |
| `LagrangeSupportCondition` | `value` |
| `SurfaceLoadCondition` | `modulus`, `direction` |
| `PressureLoadCondition` | `modulus` |
| `CouplingPenaltyCondition` | `coupling_partner`, `penalty_factor` |

Coupling conditions are master-owned: `component_name` identifies the master
and `coupling_partner` identifies the slave. The partner must be a different
configured component.

## Coupled Example

The coupled cantilever uses two components, a shared grid, and one master-owned
coupling condition:

```json
{
  "components": [
    {
      "component_name": "left",
      "input_filename": "data/left.stl",
      "background_grid_settings": {
        "grid_type": "b_spline_grid",
        "lower_bound_xyz": [-1.5, -1.5, -1.0],
        "upper_bound_xyz": [1.5, 1.5, 11.0],
        "lower_bound_uvw": [-1.5, -1.5, -1.0],
        "upper_bound_uvw": [1.5, 1.5, 11.0],
        "polynomial_order": [2, 2, 2],
        "number_of_elements": [5, 5, 20]
      }
    },
    {
      "component_name": "right",
      "input_filename": "data/right.stl",
      "background_grid_settings": {
        "from_other_component": "left"
      }
    }
  ],
  "conditions": [
    {
      "condition_id": 10,
      "condition_type": "CouplingPenaltyCondition",
      "component_name": "left",
      "coupling_partner": "right",
      "input_filename": "data/interface.stl",
      "penalty_factor": 1e10
    }
  ]
}
```

### Related

- [Python API](Python-API)
- [Kratos Interface](Kratos-Interface)
- [Coupled cantilever settings](https://github.com/manuelmessmer/QuESo/blob/main/examples/kratos_analysis/cantilever_coupled/QuESoSettings.json)
