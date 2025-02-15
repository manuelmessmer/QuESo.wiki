## Background grid

QuESo generates integration points for evaluating integrals over complex geometries, which may be provided in STL format. The integration points are associated with a specific background grid that can be used as a computational mesh in a subsequent finite element analysis.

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
   |----z           |   ## Background grid

QuESo generates integration points for evaluating integrals over complex geometries, which may be provided in STL format. The integration points are associated with a specific background grid that can be used as a computational mesh in a subsequent finite element analysis.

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
Generally, the physical extent (size) of the background grid is defined by `lower_bound_xyz` and `upper_bound_xyz`, as shown above. Based on `number_of_elements` the 'bounding box' is split uniformly into `number_of_elements[0]` in x-direction, `number_of_elements[1]` in y-direction, and `number_of_elements[2]` in z-direction. If QuESos' integration points shall be used in a third-party software, e.g., finite element solver, the same background grid must be used as computational mesh. In the above example `number_of_elements : [4, 4, 4]` are used. <br>
> **_See_** <br>
[background_grid_settings](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#background_grid_settings) for more information. The respective page also discusses `lower_bound_uvw`, `upper_bound_uvw`, and `polynomial_order`.     |        |        |        |  /     
                    *--------*--------*--------*--------* *       
                    |        |        |        |        |/        
lower_bound_xyz --> *--------*--------*--------*--------*  
```
> **_Explanation_** <br>
Generally, the physical extent (size) of the background grid is defined by `lower_bound_xyz` and `upper_bound_xyz`, as shown above. Based on `number_of_elements` the 'bounding box' is split uniformly into `number_of_elements[0]` in x-direction, `number_of_elements[1]` in y-direction, and `number_of_elements[2]` in z-direction. If QuESos' integration points shall be used in a third-party software, e.g., finite element solver, the same background grid must be used as computational mesh. In the above example `number_of_elements : [4, 4, 4]` are used. <br>
> **_See_** <br>
[background_grid_settings](https://github.com/manuelmessmer/QuESo/wiki/03-%E2%80%90-Settings#background_grid_settings) for more information. The respective page also discusses `lower_bound_uvw`, `upper_bound_uvw`, and `polynomial_order`.