You can specify all available Settings in the `QuESoSettings.json` input file. 

# `general_settings`
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Sub-dictionary containing all general settings. <br>
> _DataType_ &nbsp; `queso::Dictionary`

***

**`echo_level`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
The higher the `echo_level`, the more information is printed to the console. <br>
> _DataType_ &nbsp; `int` <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `1`

***

**`input_filename`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Geometry to be processed. <br>
> _DataType_ &nbsp; STL file.

***

**`write_output_to_file`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
If `write_output_to_file : true` all computed results, e.g., integration points, will be written to file. <br>
> _DataType_ &nbsp; `bool` <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `true`

***

**`output_directory_name`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Directory where all computed results, e.g., integration points, will be stored. Only relevant if `write_output_to_file : true`. <br>
> _DataType_ &nbsp; `string` <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `queso_output/` <br>
<br>

# `background_grid_settings`
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Sub-dictionary containing all settings related to the background grid, which may serve as a computational mesh in a subsequent finite element &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
analysis. <br>
> _DataType_ &nbsp; `queso::Dictionary`

***

**`grid_type`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Define the discretization type of the used background grid. <br>
> _DataType_ &nbsp; `string`<br>
> _Options_ &nbsp;&nbsp;&nbsp;&nbsp; [`b_spline_grid`, `hexahedral_fe_mesh`] <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `b_spline_grid` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
QuESo supports classical hexahedral finite element meshes, but also higher-continuous discretizations spanned by uniform B-Splines.

***

**`lower_bound_xyz`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Lower bound of the background grid in physical space. <br>
> _DataType_ &nbsp; `ArrayOf3Doubles` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
The background grid must contain the entire STL file.

***

**`upper_bound_xyz`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Upper bound of the background grid in physical space. <br>
> _DataType_ &nbsp; `ArrayOf3Doubles` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
The background grid must contain the entire STL file.

***

**`lower_bound_uvw`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Lower bound of the background grid in parametric space. <br>
> _DataType_ &nbsp; `ArrayOf3Doubles` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
This parameter describes the parametric space of the background grid. If `grid_type : hexahedral_fe_mesh`, `lower_bound_uvw` defines the lower
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
bound of the finite elements' parametric space, which most likely is `lower_bound_uvw : [-1.0, -1.0, -1.0]`. If `grid_type : b_spline_mesh`,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
`lower_bound_uvw` defines the lower bound of the parameter space of the entire B-Spline patch. The B-Spline parametric space may also be chosen &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
to match the physical space, such that `lower_bound_xyz` and `lower_bound_uvw` are the same.

***

**`upper_bound_uvw`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Upper bound of the background grid in parametric space. <br>
> _DataType_ &nbsp; `ArrayOf3Doubles` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
This parameter describes the parametric space of the background grid. If `grid_type : hexahedral_fe_mesh`, `upper_bound_uvw` defines the upper
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
bound of the finite elements' parametric space, which most likely is `upper_bound_uvw : [1.0, 1.0, 1.0]`. If `grid_type : b_spline_mesh`,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
`upper_bound_uvw` defines the upper bound of the parameter space of the entire B-Spline patch. The B-Spline parametric space may also be chosen &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
to match the physical space, such that `upper_bound_xyz` and `upper_bound_uvw` are the same.

***

**`polynomial_order`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Polynomial degree of the shape functions associated to the background grid. <br>
> _DataType_ &nbsp; `ArrayOf3Ints` <br>

***

**`number_of_elements`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Number of elements in the background grid in each spatial direction. <br>
> _DataType_ &nbsp; `ArrayOf3Ints` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
> Based on `number_of_elements`, `lower_bound_uvw`, `upper_bound_uvw`, QuESo creates the respective background grid. 
<br>

# `trimmed_quadrature_rule_settings`
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Sub-dictionary containing all settings related to the quadrature rules used for cut/trimmed elements. <br>
> _DataType_ &nbsp; `queso::Dictionary`

***

**`moment_fitting_residual`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Maximum residual allowed for the moment fitting equations. <br>
> _DataType_ &nbsp; `double` <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `1e-10` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
> General-rule of-thumb: The smaller `moment_fitting_residual`, the more accurate the final quadrature rule. However, extremely small values 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
increase the burden on the algorithm. I recommend values between [1e-5, 1e-10] <br>

***

**`min_element_volume_ratio`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Minimum size for trimmed/cut elements. <br>
> _DataType_ &nbsp; `double` <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `1e-3` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
> QuESo will only consider elements with a `element_volume_ratio` larger than `min_element_volume_ratio`. The `element_volume_ratio` is the 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
actual volume of a cut/trimmed element with respect to its entire volume (if it was full). You can set `min_element_volume_ratio` to `0.0`. <br>

***

**`neglect_elements_if_stl_is_flawed`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Allows to neglect elements that contain a severly flawed part of the input STL. <br>
> _DataType_ &nbsp; `bool` <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `true` <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
> QuESo is designed to process flawed STLs robustly. Such STLs may contain overlaps, gaps, etc. Altough the overall result is not affected by &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
these flaws, the integration points in the vicinity of the flaws can be quite inaccurate and potentially lead to problems in a subsequent element &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
analysis. If `neglect_elements_if_stl_is_flawed : true`, QuESo will neglect all those elements, where the STL is so bad, that 
it is no possible to
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
derive an appropriate quadrarure rule from it. 

***

**`min_num_boundary_triangles`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Deprecated setting. Will be removed soon. <br>
> _DataType_ &nbsp; `double` <br>
> _Default_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `100` <br>
<br>

# `non_trimmed_quadrature_rule_settings`
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Sub-dictionary containing all settings related to the quadrature rules used for non_trimmed/full elements. <br>
> _DataType_ &nbsp; `queso::Dictionary`

***

**`integration_method`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Number of elements in the background grid in each spatial direction. <br>
> _DataType_ &nbsp; `string` <br>
> _Options_ &nbsp;&nbsp;&nbsp;&nbsp; [`gauss`, `gauss_reduced_1`, `gauss_reduced_2`, `ggq_optimal`, `ggq_reduced_1`, `ggq_reduced_2`] <br>
> _Detail_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
> GGQ rules are only applicable if `b_spline_grid : true`. These rules reduce the number of integration points by exploiting the continuity
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
properties of the B-Spline bases. As a result, `ggq_optimal` uses significanlty fewer points than standard `gauss`, while maintaining the same
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
accuracy. For more information, please see: [https://doi.org/10.1016/j.cma.2022.115584](https://doi.org/10.1016/j.cma.2022.115584).
<br>

# `conditions_settings_list`
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
List of sub-dictionary containing all condition settings. <br>
> _DataType_ &nbsp; `queso::List`

***

# `condition_settings`
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Sub-dictionary containing all settings associated to one condition. <br>
> _DataType_ &nbsp; `queso::Dictionary`

***

**`condition_id`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Id of condition. <br>
> _DataType_ &nbsp; `int` <br>


***

**`input_filename`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Geometry where the condition shall be imposed. <br>
> _DataType_ &nbsp; STL file. <br>

***

**`condition_type`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Placeholder that can be used by the user. <br>
> _DataType_ &nbsp; `string` <br>

***

**`modulus`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Placeholder that can be used by the user. <br>
> _DataType_ &nbsp; `double` <br>

***

**`direction`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Placeholder that can be used by the user. <br>
> _DataType_ &nbsp; `ArrayOf3Doubles` <br>

***

**`value`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Placeholder that can be used by the user. <br>
> _DataType_ &nbsp; `ArrayOf3Doubles` <br>

***

**`penalty_factor`**
> _Brief_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Placeholder that can be used by the user. <br>
> _DataType_ &nbsp; `double` <br>
