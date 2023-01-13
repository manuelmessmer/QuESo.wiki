**Welcome to the TIBRA wiki!**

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

## How-To
### How to run TIBRA from python:
TIBRA has an user-friendly python interface. The `TIBRA_main.py` to run a simulation contains the following few lines: 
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
        "min_number_boundary_triangles" : 500,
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