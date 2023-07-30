This library is used to perform actions in the game.

## Import
`github.com/moxcomic/Archer/actions`

## Attention
Only can use it on `built-in` mode

## NewMajsoulActions
### Create a new mahjong soul action object, any use of this library must first create the object.
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

> ## Join
> ### Join the matchmaking queue
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   RoomID   |    int     |   -  |
> |  RoomType  |    int     | always `0` |

> ## ReJoin
> ### Temporarily unused
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## CancelJoin
> ### Cancel the matching queue that has joined
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## Confirm
> ### Temporarily unused
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## BackToHome
> ### Used at the end of a match to return to the main page
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## Discard
> ### Discard mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |
> |  Tsumogiri |    bool    |   -  |

> ## Riichi
> ### Riichi and Discard mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |
> |  Tsumogiri |    bool    |   -  |

> ## Chii
> ### Chii mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Tile0    |   string   |   -  |
> |   Tile1    |   string   |   -  |

> ## Pon
> ### Pon mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Tile0    |   string   |   -  |
> |   Tile1    |   string   |   -  |

> ## Daimingkan
> ### Daimingkan mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |

> ## Kakan
> ### Kakan mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |

> ## Ankan
> ### Ankan mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |

> ## Ryuukyoku
> ### Ryuukyoku by Kyuushu kyuuhai
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## Tsumo
> ### Win by Tsumo
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## Ron
> ### Win by Ron
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## Cancel
> ### Cancel `chii, pon, ankan, kakan, ron, tsumo` actions
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## ComeBack
> ### Click the `I'm back` button after disconnecting
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |