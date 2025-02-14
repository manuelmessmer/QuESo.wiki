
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