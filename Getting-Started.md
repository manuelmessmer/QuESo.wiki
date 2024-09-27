
## How-To
This page may contain deprecated information. I will update it soon.
### How to run QuESo from Python:
QuESo has a user-friendly Python interface. The `QuESo_main.py` for running a simulation contains the following lines:
```python
# Project imports
from QuESo_PythonApplication.PyQuESo import PyQuESo

def main():
    pyqueso = PyQuESo("QuESoSettings.json")
    pyqueso.Run()

if __name__ == "__main__":
    main()
```
You can specify all available Settings in the `QuESoSettings.json` input file, e.g.:
```json
{
    "general_settings"   : {
        "input_filename"  : "input_brep.stl",
        "output_directory_name": "queso_output",
        "write_output_to_file": true,
        "echo_level"      : 1
    },
    "background_grid_settings"     : {
        "grid_type" : "b_spline_grid",
        "lower_bound_xyz": [-1.5, -1.5, -1.0],
        "upper_bound_xyz": [1.5, 1.5, 11.0],
        "lower_bound_uvw": [-1.5, -1.5, -1.0],
        "upper_bound_uvw": [1.5, 1.5, 11.0],
        "polynomial_order" : [2, 2, 2],
        "number_of_elements" : [5,5,20]
    },
    "trimmed_quadrature_rule_settings"     : {
        "moment_fitting_residual" : 1.0e-8,
        "min_element_volume_ratio" : 1.0e-3,
        "neglect_elements_if_stl_is_flawed" : true
    },
    "non_trimmed_quadrature_rule_settings" : {
        "integration_method" : "GGQ_Optimal"
    }
}
```
* `input_filename`: STL file containing the B-Rep model to be analyzed. An STL file can be easily exported from any CAD software.
* `output_directory_name`: Directory for output files.
* `write_output_to_file`: Output files are only stored if `write_output_to_file : true`.
* `echo_level`: Console output level. The higher the `echo_level`, the more information is printed to your console.

* `grid_type`: Flag to construct quadrature rules for standard hexahedral finite element discretizations or trivariate B-Spline patches. Options: `b_spline_grid` or `hexahedral_fe_grid`.
* `lower_bound_xyz`: Lower bound of background mesh. 
* `upper_bound_xyz`: Upper bound of background mesh. 
* `lower_bound_uvw`: Lower bound of parametric space. 
* `upper_bound_uvw`: Upper bound of parametric space. 

   * If `grid_type: b_spline_grid`, `lower_bound_uvw` and `upper_bound_uvw` define the extreme points of the knot spans. It is recommended to set `lower_bound_uvw = lower_bound_xyz` and `upper_bound_uvw = upper_bound_xyz`. 
   * If `grid_type: hexahedral_fe_grid`, `lower_bound_uvw` and `upper_bound_uvw` define the integration space of the hexahedral element, most likely `[[-1, -1, -1], [1, 1, 1]]`.
* `polynomial_order`: Polynomial order of the basis functions. They can be chosen differently in each spatial direction.  
* `number_of_elements`: Number of elements/knot spans in each spatial direction.
* `moment_fitting_residual`: QuESo solves the moment fitting equation (MFE) for each cut element. To achieve an efficient quadrature rule, the MFE is solved during the iterative process of a point elimination algorithm [1]. The algorithm is initialized with a large number of points (more points than we want to have in the final quadrature rule). In each iteration, 'bad' or insignificant integration points are removed from the predefined set. The process is stopped when the `moment_fitting_residual` is exceeded. The final quadrature rule will contain  $n \leq (p+1)^3$ points per cut element.
* `min_element_volume_ratio`: QuESo computes the volume of each cut element with respect to the volume of the non-cut element. Only elements that exceed `min_element_volume_ratio` are considered as active elements.
* `neglect_elements_if_stl_is_flawed`: QuESo identifies potential flaws in the input STL. If `neglect_elements_if_stl_is_flawed : true`, all elements that cut a severely flawed section of the input STL are neglected.
* `integration_method`: Integration method for non-cut/full elements. QuESo can exploit the continuity properties of the B-Splines to reduce the number of required integration points. These special quadrature rules are referred to as Generalized Gaussian Quadrature (GGQ) rules. QuESo uses a novel decomposition algorithm to apply the GGQ rules to non-tensor product domains [1]. Also, classical Gauss quadrature rules are supported. Note that GGQ rules may only be used for B-Spline background meshes. Available options are:
  * `Gauss`: Classical Gauss rule; $n=(p+1)^3$ points per element.
  * `Gauss_Reduced1`: 1st order reduced Gauss rule; $n=(p)^3$ points per element (No exact integration). 
  * `Gauss_Reduced2`: 2nd order reduced Gauss rule; $n=(p-1)^3$ points per element (No exact integration). 
  * `GGQ_Optimal`: Optimal GGQ rule (Only for B-Spline meshes). This rule provides an exact integration (same accuracy as with `Gauss`), but with fewer integration points.
  * `GGQ_Reduced1`: 1st order reduced GGQ rule (Only for B-Spline meshes). This rule does not provide a (theoretically) exact/optimal integration. However, for elliptic problems with sufficiently smooth data, `GGQ_Reduced1` is shown to maintain optimal convergence rates (This is not the case for `Gauss_Reduced1`) with a further reduction of integration points; see: https://doi.org/10.1016/j.cma.2016.10.049.
  * `GGQ_Reduced2`: 2nd order reduced GGQ rule (Only for B-Spline meshes). `GGQ_Reduced2` seems to provide promising results for linear static examples. However, rank insufficient and/or singular mass matrices were observed in some examples [1]. 

The potential reduction of GGQ rules with respect to classical Gauss rules is shown in <strong>Fig. 1</strong>. Note that the respective numbers only take into account non-trimmed / full elements. The GGQ rules do not affect the number of quadrature points within trimmed elements. 
<p align="center">
<img height="500" src="https://github.com/manuelmessmer/QuESo/blob/main/docs/reduction_integration_points.png">
<figcaption> <strong>Fig. 1</strong>: Reduction of integration points for a cube with uniform knot vectors.</figcaption>
</p>

### How to retrieve the integration points in Python:
Get integration points in one list:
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
Get integration points per element:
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
        if element.IsTrimmed():
            points_in_trimmed_element = element.GetIntegrationPoints()
        else:
            points_in_non_trimmed_element = element.GetIntegrationPoints()

if __name__ == "__main__":
    main()
``` 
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
### How to run unit tests
QuESo has a C++ and a Python unit test suite.
You can run the corresponding tests with the following driver files.

Linux ([run_tests](https://github.com/manuelmessmer/QuESo/blob/main/run_tests)):
```console
./run_tests [option]
```
Windows ([run_tests.cmd](https://github.com/manuelmessmer/QuESo/blob/main/run_tests.cmd)):
```console
run_tests.cmd [option]
```
Available [options]: `py` or `cpp`.

There is also a large test using nearly 5000 STLs of the [Thingi10K database](https://ten-thousand-models.appspot.com/). To run the test, you must download the corresponding files first. 

Linux ([run_tests](https://github.com/manuelmessmer/QuESo/blob/main/run_tests)):
```console
./run_tests thingi10k /path/to/downloaded/thingi10k/STLs
```

Windows ([run_tests.cmd](https://github.com/manuelmessmer/QuESo/blob/main/run_tests.cmd)):
```console
run_tests.cmd thingi10k /path/to/downloaded/thingi10k/STLs
```

## References
- [1] Manuel Meßmer, Tobias Teschemacher, Lukas F. Leidinger, Roland Wüchner, Kai-Uwe Bletzinger, Efficient CAD-integrated isogeometric analysis of trimmed solids, Comput. Methods Appl. Mech. Engrg. 400 (2022) 115584, https://doi.org/10.1016/j.cma.2022.115584.
- [2] Manuel Meßmer, Lukas F. Leidiner, Stefan Hartmann, ..., Kai-Uwe Bletzinger, Isogeometric Analysis on Trimmed Solids: A B-Spline-Based Approach Focusing on Explicit Dynamics, 13th European LS-DYNA Conference, Ulm, Germany, 2021. [Meßmer et al. 2022](https://www.researchgate.net/publication/357053531_Isogeometric_Analysis_on_Trimmed_Solids_A_B-Spline-Based_Approach_Focusing_on_Explicit_Dynamics).
- [3] Manuel Meßmer, QuESo, https://github.com/manuelmessmer/QuESo.