**Welcome to the TIBRA Wiki!**

## Installation (Linux)
Required packages:
```console
sudo apt-get install python3-dev gcc g++ cmake libboost-test-dev
```
Required Python modules:
```console
sudo pip3 install numpy scipy
```
Installation ([configure.sh](https://github.com/manuelmessmer/TIBRA/tree/main/configure.sh)):
```console
sh configure.sh
```
To run TIBRA make sure LD_LIBRARY_PATH and PYTHONPATH are pointing to your TIBRA folder:
```console
export PYTHONPATH=/path/to/TIBRA/
```
```console
export LD_LIBRARY_PATH=/path/to/TIBRA/libs/
```
## Installation (Windows)
Use branch: [windows_installation](https://github.com/manuelmessmer/TIBRA/tree/windows_installation). Will be available in main branch soon.

Required packages:
* [Download Visual Studio](https://visualstudio.microsoft.com/de/vs/community/) <br> Install the Desktop development with C++ workload with the Visual Studio Installer to acquire all necessary depencencies to compile C++ projects.
* [Download CMake](https://cmake.org/) <br> Once installing, please do not forget to mark the option: **Add CMake to the system PATH for all users**
* [Download Python](https://www.python.org/downloads/) <br> You will need at least Python 3.8 (recommended 3.8/3.9/3.10). **Do not use 3.11**.
* [Download Boost](https://www.boost.org/users/download/) <br> Extract the zip folder on your machine. 

Build unit_test_framework from the Boost library:
```consloe
cd \path\to\boost\
```
Execute
```console
 bootstrap.bat
```
and
```console
 b2 address-model=64 architecture=x86 --with-test link=shared --prefix=boost_install install
```
Required Python modules:
```console
pip install numpy scipy
```
Installation ([configure.bat](https://github.com/manuelmessmer/TIBRA/tree/main/configure.bat)):
```console
configure.bat
```        

Set Paths:
```
set PYTHONPATH=%PYTHONPATH%;C:/path/to/TIBRA
set PATH=%PATH%;C:/path/to/TIBRA/libs
```
If you want to run the CPP tests, you also need to set the PATH to the compiled unit_test_framework:
```
set PYTHONPATH=%PYTHONPATH%;C:/path/boost_1_81_0/boost_install/lib
```
## How-To
### How to run TIBRA from python:
TIBRA has an user-friendly python interface. The `TIBRA_main.py` for running a simulation contains the following lines:
```python
# Project imports
from TIBRA_PythonApplication.PyTIBRA import PyTIBRA

def main():
    pytibra = PyTIBRA("TIBRAParameters.json")
    pytibra.Run()

if __name__ == "__main__":
    main()
```
The user can specify all available parameters in the `TIBRAParameters.json` input file:
```json
{
    "general_settings"   : {
        "input_filename"  : "input_brep.stl",
        "echo_level"      : 1
    },
    "mesh_settings"     : {
        "lower_bound": [-1.5, -1.5, -1.0],
        "upper_bound": [1.5, 1.5, 11.0],
        "polynomial_order" : [2, 2, 2],
        "number_of_elements" : [5,5,20]
    },
    "trimmed_quadrature_rule_settings"     : {
        "moment_fitting_residual" : 1.0e-8,
        "min_num_boundary_triangles" : 500,
        "min_element_volume_ratio" : 1.0e-3
    },
    "non_trimmed_quadrature_rule_settings" : {
        "integration_method" : "GGQ_Optimal"
    }
}
```
* `input_filename`: STL file containing the B-Rep model to be analyzed. An STL file can be easily exported from any CAD software.
* `echo_level`: Console output level. The higher the `echo_level`, the more information is printed to your console.
* `lower_bound`: Lower bound of embedded domain (B-Spline volume). 
* `upper_bound`: Upper bound of embedded domain (B-Spline volume). 
* `polynomial_order`: Polynomial order of embedded domain (B-Spline volume). Can be chosen differently in each spatial direction.  
* `number_of_elements`: Number of elements / knot spans in each spatial direction.
* `moment_fitting_residual`: TIBRA solves the moment fitting equation (MFE) for each trimmed element. To achieve an efficient quadrature rule, the MFE is solved during the iterative process of a point elimination algorithm [1]. The algorithm is initialized with a large number of points (more points than we want to have in the final quadrature rule). In each iteration, 'bad' or insignificant integration points are removed from the predefined set. The process is stopped when the `moment_fitting_residual` is exceeded. The final quadrature rule will contain  n<=(p+1)^3 points per trimmed element.
* `min_num_boundary_triangles`: During the assembly of the MFE a reference solution is required, which is classically referred to as the constant terms of the moment fitting equation. TIBRA utilizes the divergence theorem to compute the constant terms for each trimmed domain [1]. This requires a closed surface parameterization of the trimmed domain. The refinement level of this surface mesh is defined by `min_num_boundary_triangles`.
* `min_element_volume_ratio`: TIBRA computes the volume of each trimmed element with respect to the volume of the non-trimmed element. Only elements that exceed `min_number_boundary_triangles` are considered as active elements.
* `integration_method`: Integration method for non-trimmed / full elements. TIBRA exploits the continuity properties of the B-Splines to reduce the number of required integration points. These special quadrature rules are referred to as Generalized Gaussian quadrature (GGQ) rules. TIBRA uses a novel decomposition algorithm to apply the GGQ rules to non-tensor product domains [1]. Also classical Gauss quadrature rules are supported. Available options are:
  * `Gauss`: Classical Gauss rule; n=(p+1)^3 points per element.
  * `Gauss_Reduced1`: 1st order reduced Gauss rule; n=(p)^3 points per element (No exact integration). 
  * `Gauss_Reduced2`: 2nd order reduced Gauss rule; n=(p-1)^3 points per element (No exact integration). 
  * `GGQ_Optimal`: Optimal GGQ rule. This rule provides an exact integration (same accuracy as with `Gauss`), but with fewer integration points.
  * `GGQ_Reduced1`: 1st order reduced GGQ rule. This rule does not provide an (theoretically) exact/ optimal integration. However, for elliptic problems with sufficiently smooth data, `GGQ_Reduced1` is shown to maintain optimal convergence rates (This is not he case for `Gauss_Reduced1`) with a further reduction of integration points, see: https://doi.org/10.1016/j.cma.2016.10.049.
  * `GGQ_Reduced2`: 2nd order reduced GGQ rule. `GGQ_Reduced2` seems to provide promising results for linear static examples. However, rank insufficient and/or singular mass matrices were observed in some examples [1]. 

The potential reduction of GGQ rules with respect to classical Gauss rules is shown in <strong>Fig. 1</strong>. Note that the respective numbers only take into account non-trimmed / full elements. The GGQ rules do not affect the number of quadrature points within trimmed elements. 
<p align="center">
<img height="500" src="https://github.com/manuelmessmer/TIBRA/blob/main/docs/reduction_integration_points.png">
<figcaption> <strong>Fig. 1</strong>: Reduction of integration points for a cube with uniform knot vectors.</figcaption>
</p>

### How to retrieve the integration points in python:
Get integration points in one list:
```python
# Project imports
from TIBRA_PythonApplication.PyTIBRA import PyTIBRA

def main():
    pytibra = PyTIBRA("TIBRAParameters.json")
    pytibra.Run()

    points = pytibra.GetIntegrationPoints()
    for point in points:
        u = point[0] # x-coordinate in parametric space of the B-Spline volume
        v = point[1] # y-coordinate in parametric space of the B-Spline volume
        w = point[2] # z-coordinate in parametric space of the B-Spline volume
        weight = point.GetWeight()

if __name__ == "__main__":
    main()
``` 
Get integration points per element:
```python
# Project imports
from TIBRA_PythonApplication.PyTIBRA import PyTIBRA

def main():
    pytibra = PyTIBRA("TIBRAParameters.json")
    pytibra.Run()

    elements = pytibra.GetElements()
    for element in elements:
        if element.IsTrimmed():
            points_in_trimmed_element = element.GetIntegrationPoints()
        else:
            points_in_non_trimmed_element = element.GetIntegrationPoints()

if __name__ == "__main__":
    main()
``` 
### How to retrieve control points and knot vectors
```python
# Project imports
from TIBRA_PythonApplication.PyTIBRA import PyTIBRA

def main():
    pytibra = PyTIBRA("TIBRAParameters.json")
    pytibra.Run()

    volume = pytibra.GetBSplineVolume()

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
TIBRA has a C++ and a Python unit test suite.
You can run the corresponding tests with the [run_tests](https://github.com/manuelmessmer/TIBRA/blob/main/run_tests) driver file:
```console
./run_tests [option]
```
Available [options]: `all`, `py` or `cpp`.

## References
- [1] Manuel Meßmer, Tobias Teschemacher, Lukas F. Leidinger, Roland Wüchner, Kai-Uwe Bletzinger, Efficient CAD-integrated isogeometric analysis of trimmed solids, Comput. Methods Appl. Mech. Engrg. 400 (2022) 115584, https://doi.org/10.1016/j.cma.2022.115584.
- [2] Manuel Meßmer, Lukas F. Leidiner, Stefan Hartmann, ..., Kai-Uwe Bletzinger, Isogeometric Analysis on Trimmed Solids: A B-Spline-Based Approach Focusing on Explicit Dynamics, 13th European LS-DYNA Conference, Ulm, Germany, 2021. [Meßmer et al. 2022](https://www.researchgate.net/publication/357053531_Isogeometric_Analysis_on_Trimmed_Solids_A_B-Spline-Based_Approach_Focusing_on_Explicit_Dynamics).
- [3] Manuel Meßmer, TIBRA, https://github.com/manuelmessmer/TIBRA.