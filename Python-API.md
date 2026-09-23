# Python API

The `pyqueso` package loads settings, creates embedded components, and exposes
the generated elements, conditions, quadrature, and component information.

## Create a Model

```python
from pyqueso import Model


model = Model("QuESoSettings.json")
print(model.component_names)
model.create()
```

`Model` validates the public JSON structure during construction. `create()`
builds every configured component.

> [!NOTE]
> `Model.create()` may be called once. Accessing generated elements, conditions,
> or component info before creation raises `RuntimeError`.

> [!IMPORTANT]
> Paths in `QuESoSettings.json` are resolved relative to the settings file.

## Select a Component

All generated results are selected by `component_name`:

```python
for component_name in model.component_names:
    settings = model.settings(component_name)
    elements = model.elements(component_name)
    conditions = model.conditions(component_name)
    info = model.component_info(component_name)
```

`component_names` preserves the order from `QuESoSettings.json`.
`settings(component_name)` is available before and after `create()` and returns
the normalized Python settings dictionary, including resolved paths and applied
global settings.

## Component Info

```python
info = model.component_info(component_name="main")

total_points = info["quadrature_info"].get_int("tot_num_points")
represented_volume = info["quadrature_info"].get_double("represented_volume")
active_elements = info["background_grid_info"].get_int("num_active_elements")

print(total_points, represented_volume, active_elements)
```

See [Component Info](Component-Info) for all fields.

## Elements and Volume Integration Points

`elements(component_name)` returns a lazy read-only range of active elements.

```python
for element in model.elements(component_name="main"):
    print(element.id, element.is_trimmed)
    print(element.lower_bound_xyz, element.upper_bound_xyz)
    print(element.lower_bound_uvw, element.upper_bound_uvw)

    for point in element.integration_points:
        u = point.x
        v = point.y
        w = point.z
        weight = point.weight
```

Volume integration-point coordinates are parametric coordinates.

| Element property | Description |
| --- | --- |
| `id` | One-based grid element identifier. |
| `is_trimmed` | Whether the active cell intersects the component boundary. |
| `lower_bound_xyz`, `upper_bound_xyz` | Global cell bounds. |
| `lower_bound_uvw`, `upper_bound_uvw` | Parametric cell bounds. |
| `integration_points` | Read-only parametric integration points. |

## Conditions and Boundary Integration Points

Conditions contain clipped surface segments. Each segment belongs to one
background-grid cell.

```python
for condition in model.conditions(component_name="main"):
    condition_id = condition.settings.get_int("condition_id")
    print(condition_id, condition.num_segments)

    for segment in condition.segments:
        if not segment.is_in_active_element:
            continue

        for triangle in segment.triangle_mesh.triangles():
            print(triangle.area())
            print(triangle.center())
            print(triangle.aspect_ratio())

            for point in triangle.integration_points_global(method=1):
                x = point.x
                y = point.y
                z = point.z
                weight = point.weight
                normal = point.normal
```

| Condition property | Description |
| --- | --- |
| `settings` | Read-only normalized condition dictionary. |
| `segments` | Read-only range of clipped surface segments. |
| `num_segments` | Number of segments. |

| Segment property | Description |
| --- | --- |
| `triangle_mesh` | Triangle mesh clipped to one parent cell. |
| `is_in_active_element` | Whether the parent cell became an active element. |

> [!TIP]
> Analysis interfaces should normally skip condition segments whose parent cell is
> inactive.

## B-Spline Volume

`b_spline_volume()` constructs a SciPy-based helper from one component's grid
settings. Model creation is not required.

```python
model = Model("QuESoSettings.json")
volume = model.b_spline_volume(
    component_name="main",
    knot_vector_type="open_knot_vector",
)

print(volume.polynomial_order)
print(volume.num_control_points_u)
print(volume.num_control_points_v)
print(volume.num_control_points_w)

control_points = volume.control_points
control_points_matrix = volume.control_points_matrix
knots_u = volume.knots_u
knots_v = volume.knots_v
knots_w = volume.knots_w
```

Supported knot-vector types:

- `open_knot_vector`
- `non_open_knot_vector`

## Errors

| Situation | Exception |
| --- | --- |
| Invalid or unknown public setting | `ValueError` |
| Unknown component name | `KeyError` |
| Result access before `create()` | `RuntimeError` |
| Second call to `create()` | `RuntimeError` |
| Missing or unreadable settings file | `OSError` |
| Invalid JSON | `json.JSONDecodeError` |

## Examples

- [Stanford bunny](https://github.com/manuelmessmer/QuESo/tree/main/examples/stanford_bunny)
- [Steering knuckle](https://github.com/manuelmessmer/QuESo/tree/main/examples/steering_knuckle)

### Related

- [Settings](Settings)
- [Dictionary](Dictionary)
- [Kratos Interface](Kratos-Interface)
