## onLogin
#### This function is called on login
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

## onRoomGameStart
#### This function is called on room game start
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

## onMatchGameStart
#### This function is called on match game start
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

## onNewRound
### This function will be called every time kyoku starts
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

## onConfirmNewRound
### This function will be called every time ron/tsumo/ryukyoku
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

## onPlayerLeaving
### This function will be called every time a player disconnects
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |
| seat |  int |   -  |

## onExecute
### This function will be called every time the AI returns a result
| Param Name | Param Type |       Desc      |
|    ----    |    ----    |       ----      |
|   result   | *lq.NotifyAIResult |    -    |
|    risk    |  []float64 |        -        |
|      r     |   float64  |        -        |
|      m     |   float64  |        -        |

## onLN
### Only tenhou
| Param Name | Param Type | Desc |
|    ----    |    ----    | ---- |
|   values   |   ...int   |   -  |

## onGameEnd
### This function will be called at the end of each match
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |

## onServerDisconnect
### Called when disconnecting from the server
| Param Name | Param Type | Desc |
| ---- | ---- | ---- |