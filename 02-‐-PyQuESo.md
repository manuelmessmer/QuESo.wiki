## Background grid

QuESos' integration points are associated to a specific background grid.

```
                            *--------*--------*--------*--------* <-- upper_bound_xyz
                           /        /        /        /        /|
                          *--------*--------*--------*--------* |
                         /        /        /        /        /  |
                        *--------*--------*--------*--------*   |
                       /        /        /        /        /    |
                      *--------*--------*--------*--------*     |
                     /        /        /        /        /      |
                    *--------*--------*--------*--------*       |
                    |        |        |        |        |      /*
   y   x            *--------*--------*--------*--------*     * 
   | /              |        |        |        |        |    /  
   |/               *--------*--------*--------*--------*   *   
   |----z           |        |        |        |        |  /     
                    *--------*--------*--------*--------* *       
                    |        |        |        |        |/        
lower_bound_xyz --> *--------*--------*--------*--------*  
```


> **_Explanation_** <br>
Generally, the background grid is defined by `lower_bound_xyz`, `upper_bound_xyz`, and `number_of_elements`. Thereby, `lower_bound_xyz` and `upper_bound_xyz` define the bounding box (the extreme points) of the background grid in physical space. Based on `number_of_elements` the 'bounding box' is then split uniformly into `number_of_elements[0]` in x-direction, `number_of_elements[1]` in y-direction, and `number_of_elements[2]` in z-direction. If QuESos' integration points shall be used in a third-party software, e.g., finite element solver, the same background grid must be used as computational mesh. In the above `example number_of_elements : [4, 4, 4]` holds.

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
> If `write_output_to_file : true`, the computed results, e.g., integration points, are written to a file and stored in `output_directory_name`. QuESo also provides useful information about the created model. This information can be found in `ModelInfo.json`, which is also stored in `output_directory_name`.
>
> **_See_** <br>
[Settings](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings) for information on the respective QuESo settings. <br>
[ModelInfo](https://github.com/manuelmessmer/QuESo/wiki/04-%E2%80%90-Model-Info) for information on the model info.


## Retrieve the integration points 
The computed integration points can directly be accessed within the python script. Two different methods are described below.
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
> Note that the integration points are given in the parametric space of the background element. Therefore, they can be directly used in any finite element solver.
>
> **_See_** <br>
> The specific parametric space can be defined in [`lower_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#lower_bound_uvw) and [`upper_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#upper_bound_uvw).

### Local method
However, the integration points can also be accessed on element level. This provides a direct connection between integration points and the associated element.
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
> `lower_bound_xyz` and `upper_bound_xyz` provide the information about the location and size of the current element. QuESo also assignes a unique `element.ID()` to each element. Picturing the entire grid, the element in the lower corner (located at the smallest x,y,z-values) is considered the first element (`element_id : 1`). From there QuESo orders the elements subsequently moving first along the x-axis, then the y-axis, and last the z-axis. 


>
> **_See_** <br>
> The specific parametric space can be defined in [`lower_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#lower_bound_uvw) and [`upper_bound_uvw`](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#upper_bound_uvw).


### How to retrieve control points and knot vectors:
Ensure `grid_type` in `QuESoSettings.json` is set to `"grid_type": "b_spline_grid"`.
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
