# Kratos Interface

`pyqueso.kratos_interface.Analysis` creates a QuESo model, transfers its
quadrature and conditions to Kratos, and runs a structural mechanics analysis.

## Requirements

The interface requires [Kratos Multiphysics](https://github.com/KratosMultiphysics/Kratos)
with:

- `IgaApplication`
- `StructuralMechanicsApplication`
- `LinearSolversApplication`

Add both QuESo and Kratos to `PYTHONPATH` before running an analysis.

> [!WARNING]
> `CouplingPenaltyCondition` requires
> `KratosMultiphysics.CouplingGeometry`, which is not yet part of Kratos master.
> Use [manuelmessmer/Kratos](https://github.com/manuelmessmer/Kratos) for coupled
> analyses.

## Run an Analysis

```python
from pathlib import Path

from pyqueso.kratos_interface import Analysis


directory = Path(__file__).parent
analysis = Analysis(
    queso_settings_path=directory / "QuESoSettings.json",
    analysis_settings_path=directory / "AnalysisSettings.json",
    kratos_parameters_path=directory / "KratosParameters.json",
)
analysis.run()
```

The three inputs have separate responsibilities:

| File | Responsibility |
| --- | --- |
| `QuESoSettings.json` | Components, grids, quadrature, and condition surfaces. |
| `AnalysisSettings.json` | Map QuESo components to Kratos NURBS geometries, model parts, element types, and properties. |
| `KratosParameters.json` | Solver, materials, processes, time stepping, and linear solver settings. |


After the run, you have access to the following properties:

```python
queso_model = analysis.queso_model
kratos_model = analysis.kratos_model
stage = analysis.kratos_analysis_stage
```

## Analysis Settings

`AnalysisSettings.json` contains one `model_parts` array. Every model part must
share the same root.

```json
{
  "model_parts": [
    {
      "name": "Structure",
      "geometries": [
        {
          "name": "CantileverVolume",
          "queso_components": [
            {
              "component_name": "cantilever",
              "element_settings": {
                "property_id": 1,
                "element_type": "UpdatedLagrangianElement3D8N"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

| Key | Description |
| --- | --- |
| `model_parts[].name` | Kratos model-part path, for example `Structure` or `Structure.Solid`. |
| `geometries[].name` | Unique Kratos NURBS volume name. |
| `queso_components[].component_name` | Component from `QuESoSettings.json`. |
| `element_settings.property_id` | Positive Kratos property ID. |
| `element_settings.element_type` | Kratos element name. Defaults to `UpdatedLagrangianElement3D8N`. |

Every QuESo component must be assigned exactly once. Components assigned to one
geometry must use identical background-grid settings. Coupled components must
belong to distinct analysis geometries.

## Model-Part Layout

For the `AnalysisSettings.json` example above, the interface
creates:

- `Structure.cantilever`: QuESo-created elements and conditions owned by
  `cantilever`.
- `EmbeddedModelPart_cantilever`: a visualization model part built from the
  source STL.

The NURBS volume is stored by the geometry name from `AnalysisSettings.json`:

```python
root = analysis.kratos_model.GetModelPart("Structure")
cantilever = root.GetSubModelPart("cantilever")
volume = root.GetGeometry("CantileverVolume")
```

## Conditions

The Kratos interface supports:

| QuESo condition | Kratos behavior |
| --- | --- |
| `PenaltySupportCondition` | Weak displacement support with `PENALTY_FACTOR`. |
| `LagrangeSupportCondition` | Weak support with vector Lagrange multipliers. |
| `SurfaceLoadCondition` | Area-distributed load in a configured direction. |
| `PressureLoadCondition` | Pressure in the negative oriented surface-normal direction. |
| `CouplingPenaltyCondition` | Weak penalty coupling between two NURBS volumes. |

Only segments with an active parent element are transferred to Kratos.

### Coupling

A coupling condition belongs to the master component:

```json
{
  "condition_id": 10,
  "condition_type": "CouplingPenaltyCondition",
  "component_name": "left",
  "coupling_partner": "right",
  "input_filename": "data/interface.stl",
  "penalty_factor": 1e10
}
```

The interface maps each active master interface triangle to both NURBS volumes.
The slave triangle winding is reversed before the coupling geometry is created.

## Output

QuESo output is controlled by `global_settings.write_output_to_file`. Kratos
embedded-geometry output is injected automatically and written to:

```text
kratos_output/<component_name>/EmbeddedModelPart_<component_name>_0_0.vtk
```

Material paths in `KratosParameters.json` are resolved relative to that file.

## Examples

- [Single cantilever](https://github.com/manuelmessmer/QuESo/tree/main/examples/kratos_analysis/cantilever)
- [Coupled cantilever](https://github.com/manuelmessmer/QuESo/tree/main/examples/kratos_analysis/cantilever_coupled)

### Related

- [Settings](Settings)
- [Python API](Python-API)
- [Testing](Testing)
