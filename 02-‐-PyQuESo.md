## Hello World

PyQuESo is a user-friendly interface that allows you to run QuESo directly from Python. The `QuESo_main.py` file for running a simulation contains the following lines. 

```python
# Project imports
from QuESo_PythonApplication.PyQuESo import PyQuESo

def main():
    pyqueso = PyQuESo("QuESoSettings.json")
    pyqueso.Run()

if __name__ == "__main__":
    main()
```

> **_Explanation_** <br>
> The user can define all available settings for the background grid, quadrature rules, etc., in `QuESoSettings.json`. 
> If `write_output_to_file : true`, the computed results, e.g., integration points, are written to a file and stored in `output_directory_name`. QuESo also provides useful information about the created model. This information can be found in `ModelInfo.json`, which is also stored in `output_directory_name`.
>
> **_See_** <br>
[QuESoSettings.json](https://github.com/manuelmessmer/QuESo/blob/main/examples/steering_knuckle/QuESoSettings.json) for an example `QuESoSettings.json` file. <br>
[Settings](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings) for information on the respective QuESo settings. <br>
[ModelInfo](https://github.com/manuelmessmer/QuESo/wiki/04-%E2%80%90-Model-Info) for information on the model info.

## Get ModelInfo
The `ModelInfo` (`queso::Dictionary` instance) can also be accessed directly in Python.
```python
# Project imports
from QuESo_PythonApplication.PyQuESo import PyQuESo

def main():
    pyqueso = PyQuESo("QuESoSettings.json")
    pyqueso.Run()

    model_info = pyqueso.GetModelInfo()
    tot_num_points = model_info["quadrature_info"].GetInt("tot_num_points")
    print(model_info)

if __name__ == "__main__":
    main()
```
> **_See_** <br>
[ModelInfo](https://github.com/manuelmessmer/QuESo/wiki/04-%E2%80%90-Model-Info) for all information stored in ModelInfo. <br>
[Dictionary](https://github.com/manuelmessmer/QuESo/wiki/05-%E2%80%90-Dictionary) to learn how to access this information in Python.

## Get integration points 
There are two different methods to retrieve the computed integration points in Python.
### Global method
First, we will collect all integration points in one _global_ list.
```python
# Project imports
from QuESo_PythonApplication.PyQuESo import PyQuESo

def main():
    pyqueso = PyQuESo("QuESoSettings.json")
    pyqueso.Run()

    points = pyqueso.GetIntegrationPoints()
    for point in points:
        u = point[0] # x-coordinate in parametric space of background element.
        v = point[1] # y-coordinate in parametric space of background element.
        w = point[2] # z-coordinate in parametric space of background element.
        weight = point.Weight()

if __name__ == "__main__":
    main()
``` 
> **_Explanation_** <br>
> Note that the integration points are given in the parametric space of the background element. 
>
> **_See_** <br>
> The specific parametric space can be defined using [`lower_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#lower_bound_uvw) and [`upper_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#upper_bound_uvw).

### Local method
The integration points can also be accessed at element level. 
```python
# Project imports
from QuESo_PythonApplication.PyQuESo import PyQuESo

def main():
    pyqueso = PyQuESo("QuESoSettings.json")
    pyqueso.Run()

    elements = pyqueso.GetElements()
    for element in elements:
        lower_bound_xyz = element.LowerBoundXYZ()
        upper_bound_xyz = element.UpperBoundXYZ()
        element_id = element.ID()
        is_trimmed = element.IsTrimmed()
        points = element.GetIntegrationPoints()
        for point in points:
            u = point[0] # x-coordinate in parametric space of background element.
            v = point[1] # y-coordinate in parametric space of background element.
            w = point[2] # z-coordinate in parametric space of background element.
            weight = point.Weight()

if __name__ == "__main__":
    main()
``` 
> **_Explanation_** <br>
> `lower_bound_xyz` and `upper_bound_xyz` provide information about the location and size of the current element. QuESo assigns each element
a unique `element.ID()`. Picturing the entire grid, the element in the bottom corner (located at the smallest x,y,z-values) is considered the first element (`element_id : 1`). From there, QuESo arranges the elements in sequence, first along the x-axis, then the y-axis and finally the z-axis. `element.IsTrimmed()` returns `true`, if the element is cut/trimmed (intersects with the embedded boundary).
>
> **_See_** <br>
> The specific parametric space can be defined in [`lower_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#lower_bound_uvw) and [`upper_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#upper_bound_uvw).

## Get conditions 
QuESo also supports boundary conditions, e.g. to facilitate the application of Dirichlet or Neumann conditions. The conditions can also be specified in `QuESoSettings.json`.

```python
# Project imports
from QuESo_PythonApplication.PyQuESo import PyQuESo

def main():
    pyqueso = PyQuESo("QuESoSettings.json")
    pyqueso.Run()

    for condition in pyqueso.GetConditions():
        condition_settings = condition.GetSettings()
        condition_id = condition_settings.GetInt("condition_id")
        for condition_segment in condition.GetSegments():
            triangle_mesh_segment = condition_segment.GetTriangleMesh()
            num_triangles = triangle_mesh_segment.NumOfTriangles()
            for tri_id in range(num_triangles):
                integration_method = 0
                global_points = triangle_mesh_segment.GetIntegrationPointsGlobal(tri_id, integration_method)
                for point in global_points:
                    u = point[0]
                    v = point[1]
                    w = point[2]
                    weight = point.Weight()
                    normal = point.Normal()

if __name__ == "__main__":
    main()
```
> **_Explanation_** <br>
> `QuESoSettings.json` also allows the definition of conditions, e.g., Neumann or Dirichlet boundary conditions. An example is given in [cantilever/QuESoSettings.json](https://github.com/manuelmessmer/QuESo/blob/main/examples/cantilever/QuESoSettings.json). In Python the `condition_settings` can be accessed via `condition.GetSettings()`. The `condition_settings` must contain a `condition_id` and an `input_filename`. The `input_filename` must refer to an STL model that represents the geometry for which the boundary conditions are to apply. QuESo divides this boundary into smaller pieces that do not cross the boundaries of the elements in the background grid. From these segments, the user can retrieve the integration points to impose essential boundary conditions. The higher `integration_method`, the more points are generated per triangle. 
>
> 
> **_See_** <br>
> [ConditionSettings](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#condition_settings) for all information that can be stored in `condition_settings`.
>
> **_Future Plans_** <br>
> Add an option to obtain integration points directly in parametric space. 
> Add an option to check if current segment is within active domain (inside an active element).

## Get BSpline mesh
If `grid_type : b_spline_grid`, the respective BSpline mesh can be obtained from PyQuESo.

```python
# Project imports
from QuESo_PythonApplication.PyQuESo import PyQuESo

def main():
    pyqueso = PyQuESo("QuESoSettings.json")
    pyqueso.Run()

    volume = pyqueso.GetBSplineVolume("open_knot_vector")

    n_cps_u = volume.NumberControlPointsInU() # Control points in x-direction
    n_cps_v = volume.NumberControlPointsInV() # Control points in y-direction
    n_cps_w = volume.NumberControlPointsInW() # Control points in z-direction

    # Get Control points in one consecutive list (first x-dir, then y-dir, then z-dir)
    cps_list = volume.ControlPoints()
    # The cps in cps_list can be accessed as following:
    for cp in cps_list:
        [x, y, z] = cp

    # Control points in 3d matrix
    cps_matrix = volume.ControlPointsMatrix()
    # The cps in cps_matrix can be accessed as following:
    for i_w in range(n_cps_w):
        for i_v in range(n_cps_v):
            for i_u in range(n_cps_u):
                [x, y, z] = cps_matrix[i_u, i_v, i_w]

    # Get knot vectors
    knots_u = volume.KnotsU() # Knot vector in x-direction
    knots_v = volume.KnotsV() # Knot vector in y-direction
    knots_w = volume.KnotsW() # Knot vector in z-direction

if __name__ == "__main__":
    main()
```
> **_See_** <br>
> [background_grid_settings](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#background_grid_settings) for more information.