# Component Info

QuESo records geometry, grid, quadrature, condition, and timing information for
each component during `Model.create()`.

Access it in Python:

```python
info = model.component_info(component_name="main")
print(info)
```

When file output is enabled, the same data is written to:

```text
<output_directory_name>/<component_name>/component_info.json
```

## Embedded Geometry

`embedded_geometry_info` describes the component STL.

| Key | Type | Description |
| --- | --- | --- |
| `is_closed` | boolean | Whether QuESo's mesh-quality estimate identifies the STL as closed. |
| `volume` | number | Signed physical volume represented by the STL. |

> [!NOTE]
> `is_closed` is a QuESo internal geometric quality estimate. It does not certify that the STL
> is suitable for every downstream analysis.

## Quadrature

`quadrature_info` summarizes all active-element volume integration points.

| Key | Type | Description |
| --- | --- | --- |
| `represented_volume` | number | Physical volume represented by the integration weights. |
| `percentage_of_geometry_volume` | number | Represented volume as a percentage of the STL volume. |
| `tot_num_points` | integer | Total number of volume integration points. |
| `num_of_points_per_full_element` | number | Average point count in full cells. |
| `num_of_points_per_trimmed_element` | number | Average point count in trimmed cells. |

```python
quadrature = info["quadrature_info"]
print(quadrature.get_int("tot_num_points"))
print(quadrature.get_double("represented_volume"))
```

## Background Grid

`background_grid_info` reports cell classification counts.

| Key | Type | Description |
| --- | --- | --- |
| `num_active_elements` | integer | Full and trimmed active cells. |
| `num_trimmed_elements` | integer | Active cells intersected by the component boundary. |
| `num_full_elements` | integer | Active cells completely inside the component. |
| `num_inactive_elements` | integer | Outside or filtered cells. |

The identity

```text
num_active_elements = num_trimmed_elements + num_full_elements
```

holds for every component.

## Conditions

`conditions_infos_list` contains one dictionary for every configured condition
owned by the component.

| Key | Type | Description |
| --- | --- | --- |
| `condition_id` | integer | Configured condition ID. |
| `surf_area` | number | Surface area of the condition input STL. |
| `perc_surf_area_in_active_domain` | number | Percentage assigned to active parent elements. |

```python
for condition_info in info.get_list("conditions_infos_list"):
    print(condition_info.get_int("condition_id"))
    print(condition_info.get_double("surf_area"))
```

## Timings

`elapsed_time_info` contains wall-clock measurements in seconds.

| Path | Description |
| --- | --- |
| `total` | Total measured component creation time. |
| `volume_time_info.total` | Volume embedding and quadrature. |
| `volume_time_info.classification_of_elements` | Cell classification. |
| `volume_time_info.computation_of_intersections` | Trimmed-domain construction. |
| `volume_time_info.solution_of_moment_fitting_eqs` | Moment-fitting solves. |
| `volume_time_info.construction_of_ggq_rules` | GGQ assembly. |
| `conditions_time_info.total` | Condition clipping. |
| `write_files_time_info.total` | File output. |

Timing values are diagnostic and depend on the machine, build type, thread
count, and file system.

## Output Files

When `write_output_to_file` is `true`, each component directory contains:

| File | Contents |
| --- | --- |
| `elements.vtk` | Active background-grid elements. |
| `integration_points.vtk` | Volume integration points. |
| `condition_id_<id>.stl` | Clipped condition segments. |
| `component_info.json` | Component information described on this page. |

### Related

- [Python API](Python-API)
- [Dictionary](Dictionary)
- [Settings](Settings)
