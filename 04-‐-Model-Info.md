The model info is created during every run of QuESo. Internally, the data is stored in a `queso::Dictionary` instance. If `write_output_to_file : true`, the model info is stored in a file called `ModelInfo.json`, which is located in `output_directory_name`.

# `embedded_geometry_info`
> **_Brief_** &nbsp; Sub-dictionary containing all information about the embedded geometry (input STL). <br>
> **_DataType_** &nbsp; `queso::Dictionary`

***

## `is_closed`
> **_Brief_** &nbsp;
`is_closed : true` indicates that no gaps, overlaps, etc., in the input STL are detected. <br>
> **_DataType_** &nbsp; `bool` <br>

***

## `volume`
> **_Brief_** &nbsp;
Physical volume of the embedded geometry (input STL). <br>
> **_DataType_** &nbsp; `double` <br>

***

# `quadrature_info`
> **_Brief_** &nbsp; Sub-dictionary containing all information about the computed quadrature rules. <br>
> **_DataType_** &nbsp; `queso::Dictionary`

***

## `represented_volume`
> **_Brief_** &nbsp;
Volume represented by the computed integration points. <br>
> **_DataType_** &nbsp; `double` <br>

***

## `percentage_of_geometry_volume`
> **_Brief_** &nbsp;
Percentage of the volume represented by the computed integration points with respect to the volume defined by the input STL. <br>
> **_DataType_** &nbsp; `double` <br>

***

## `tot_num_points`
> **_Brief_** &nbsp;
Total number of integration points. <br>
> **_DataType_** &nbsp; `int` <br>

***

## `num_of_points_per_full_element`
> **_Brief_** &nbsp;
Average number of integration points contained within one non_trimmed/full element. <br>
> **_DataType_** &nbsp; `double` <br>

***

## `num_of_points_per_trimmed_element`
> **_Brief_** &nbsp;
Average number of integration points contained within one cut/trimmed element. <br>
> **_DataType_** &nbsp; `double` <br>

***

# `background_grid_info`
> **_Brief_** &nbsp; Sub-dictionary containing all information about the computed background grid (input STL). <br>
> **_DataType_** &nbsp; `queso::Dictionary`

***

## `num_active_elements`
> **_Brief_** &nbsp;
Number of active elements in the background grid. <br>
> **_DataType_** &nbsp; `int` <br>

***

## `num_trimmed_elements`
> **_Brief_** &nbsp;
Number of trimmed elements in the background grid. <br>
> **_DataType_** &nbsp; `int` <br>

***

## `num_full_elements`
> **_Brief_** &nbsp;
Number of non_trimmed/full elements in the background grid. <br>
> **_DataType_** &nbsp; `int` <br>

***

## `num_inactive_elements`
> **_Brief_** &nbsp;
Number of inactive elements in the background grid. <br>
> **_DataType_** &nbsp; `int` <br>

***



