# Dictionary

QuESo uses `pyqueso.Dictionary` for validated C++ settings and generated
component information. A dictionary has typed values, nested dictionaries, and
lists of dictionaries.

## Read Values

```python
info = model.component_info(component_name="main")
quadrature = info["quadrature_info"]

num_points = quadrature.get_int("tot_num_points")
volume = quadrature.get_double("represented_volume")
```

| API | Return value |
| --- | --- |
| `dictionary[key]` | Nested `Dictionary`. |
| `dictionary.get_list(key)` | `DictionaryList`. |
| `dictionary.is_set(key)` | Whether a value is set. |
| `dictionary.get_double_vector(key)` | Three floating-point values. |
| `dictionary.get_int_vector(key)` | Three integer values. |
| `dictionary.get_double(key)` | `float`. |
| `dictionary.get_bool(key)` | `bool`. |
| `dictionary.get_int(key)` | Non-negative integer. |
| `dictionary.get_string(key)` | `str`. |
| `dictionary.get_integration_method(key)` | `pyqueso.IntegrationMethod`. |
| `dictionary.get_grid_type(key)` | `pyqueso.GridType`. |

Invalid keys or getter types raise an exception. Use the getter matching the
registered key type.

## Iterate Over Dictionary Lists

```python
conditions = info.get_list("conditions_infos_list")

for condition_info in conditions:
    condition_id = condition_info.get_int("condition_id")
    surface_area = condition_info.get_double("surf_area")
```

`DictionaryList` supports `len()`, indexing, and iteration.

### Related

- [Python API](Python-API)
- [Component Info](Component-Info)
- [Settings](Settings)
