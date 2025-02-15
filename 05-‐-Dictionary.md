This page aims to explain the `queso::Dictionary` class. The objects `Settings` and `ModelInfo` are both `queso::Dictionary` instances. In Python, the `queso::Dictionary` has the following getter functions.

> **_Function_** &nbsp; operator[ KeyName ] <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `queso::Dictionary`

***

> **_Function_** &nbsp; GetList[ KeyName ] <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `List<queso::Dictionary>`

***

> **_Function_** &nbsp; IsSet[ KeyName ] <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `bool` <br>
> **_Brief_** &nbsp; Returns true if value is set.

***

> **_Function_** &nbsp; GetDoubleVector( KeyName ) <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `ArrayOf3Doubles`

***

> **_Function_** &nbsp; GetIntVector( KeyName ) <br>
> **_Argument_** &nbsp; KeyName  [`string`] <br>
> **_ReturnType_** &nbsp; `ArrayOf3Int`

***

> **_Function_** &nbsp; GetDouble( KeyName ) <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `double`

***

> **_Function_** &nbsp; GetBool( KeyName ) <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `bool`

***

> **_Function_** &nbsp; GetInt( KeyName ) <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `int`

***

> **_Function_** &nbsp; GetString( KeyName ) <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `string`

***

> **_Function_** &nbsp; GetIntegrationMethod( KeyName ) <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `queso::IntegrationMethodEnum`

***

> **_Function_** &nbsp; GetGridType( KeyName ) <br>
> **_Argument_** &nbsp; KeyName [`string`] <br>
> **_ReturnType_** &nbsp; `queso::GridTypeEnum`

