This library is used to perform actions in the game.

## Import
`tenhouclient "github.com/moxcomic/engine/tenhou_client"`

## Inst
### Get a new tenhou action object, any use of this library must first create the object.
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

> ## GOK
> ### Automatic call
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## ActionYuYue
> ### Join the matchmaking queue
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   RoomID   |    int     |   -  |
> |  RoomType  |    int     | always `0` in matching queue |

> ## ActionReJoin
> ### Automatic call
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## ActionCancelYuYue
> ### Cancel the matching queue that has joined
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## Lobby
> ### Join the private room
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   RoomID   |    int     |   -  |

> ## ConfirmNewRound
> ### `OK` at the end of each round
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## Bye
> ### Automatic call
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## ActionDiscard
> ### Discard mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |
> |  Tsumogiri |    bool    |   -  |
> |  IsRiichi  |    bool    | Tell if `self` is in riichi state |

> ## ActionReach
> ### Riichi Action
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## ActionChi
> ### Chii mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Tile0    |   string   |   -  |
> |   Tile1    |   string   |   -  |

> ## ActionPon
> ### Pon mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |   Tile0    |   string   |   -  |
> |   Tile1    |   string   |   -  |

> ## ActionMinkan
> ### Daimingkan mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |

> ## ActionKakan
> ### Kakan mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |

> ## ActionAnkan
> ### Ankan mahjong tiles
> | Param Name | Param Type | Desc |
> |    ----    |    ----    | ---- |
> |    Tile    |   string   |   -  |

> ## ActionRyuukyoku
> ### Ryuukyoku by Kyuushu kyuuhai
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## ActionTsumo
> ### Win by Tsumo
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ## ActionRon
> ### Win by Ron
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |

> ### ActionCancel
> ### Cancel `chii, pon, ankan, kakan, ron, tsumo` actions
> | Param Name | Param Type | Desc |
> | ---- | ---- | ---- |