A library that records all game information

## Import
`github.com/moxcomic/Archer/gamestate`

## Attention
`Always arrange in order of Self👇, Shimocha👉, Toimen👆, Kamicha👈`

## Inst
### Get game state object, any use of this library must first create the object.
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

> ## Chang
> ### Current wind
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |   Values   |    int     |   -   |   -  |

> ## Ben
> ### ----
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |   Values   |    int     |   -   |   -  |

> ## Ju
> ### Kyoku
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |   Values   |    int     |   -   |   -  |

> ## DiscardTile
> ### All player discard tiles
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |   Values   | [][]string |   -   |   -  |

> ## Riichi
> ### All player Riichi state
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |   Values   |  [][]bool  |   -   |   -  |

> ## IsCan
> ### `Only Mahjong Soul`, Determine whether an action can be performed
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Type    |    int     |   -   |   -  |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |    bool    |   -   |   -  |

> ## IsOperation
> ### `Only Mahjong Soul`, Determine whether an action can be performed
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Type    |   uint32   |   -   |   -  |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |    bool    |   -   |   -  |

> ## SetUseMouse
> ### Locked mouse
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |    bool    |   -   |   -  |

> ## HandTile
> ### Get `self` hand tiles
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |  []string  |   -   |   -  |

> ## OperationCombination
> ### Get `self` operation combination list by `Type`
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Type    |   uint32   |    -  |   -  |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |  []string  |   -   |   -  |

> ## LeftTileCount
> ### Get left tile count
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |    int     |   -   |   -  |

> ## CanIppatsu
> ### Is there a player capable of "ippatsu"?
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |   []bool   |   -   |   -  |

> ## GlobalLeftTile
> ### Discard all players in order
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |  []string  |   -   |   -  |

> ## RiichiAt
> ### Sequential riichi index of all players (in GlobalLeftTile)
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> #### returns
> | Param Name | Param Type | Value | Desc |
> |    ----    |    ----    |  ---- | ---- |
> |    Value   |    []int   |   -   |   -  |