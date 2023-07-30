In scripts, the entire object will be released at the end of each call, so this method must be used for persistent storage, or you can use your own method, such as saving to a file, etc.

## Import
`github.com/moxcomic/Archer/variable`

## Inst
### Get Variable object, any use of this library must first create the object.
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

> ## GetVar
> ### get the original object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |
> #### returns
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Value1   |    any     |   -  |

> ## GetBool
> ### get the bool value of object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |
> #### returns
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Value1   |    bool    |   -  |

> ## GetString
> ### get the string value of object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |
> #### returns
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Value1   |   string   |   -  |

> ## GetInt
> ### get the int value of object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |
> #### returns
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Value1   |    int     |   -  |

> ## GetFloat64
> ### get the float64 value of object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |
> #### returns
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Value1   |   float64  |   -  |

> ## GetByte
> ### get the byte value of object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |
> #### returns
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Value1   |   []byte   |   -  |

> ## SetVar
> ### set the value of object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |
> |    Value   |    any     |   -  |

> ## DeleteVar
> ### delete the value of object
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Name    |   string   |   -  |