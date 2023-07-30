## Archer callback function

| Function Name | Params | Return | Desc |
|       ----        |  ----  |  ----  | ---- |
|      onLogin      |  null  |  null  | This function is called on login |
|     onNewRound    |  null  |  null  | This function will be called every time kyoku starts |
| onConfirmNewRound |  null  |  null  | This function will be called every time ron/tsumo/ryukyoku |
|  onPlayerLeaving  |  seat: int  |  null  | This function will be called every time a player disconnects |
|     onExecute     |  result: *lq.NotifyAIResult, risk: []float64, r: float64, m: float64 | null | This function will be called every time the AI returns a result |
|        onLN       |  values: ...int  |  null  | only tenhou |
|     onGameEnd     |  null  |  null  | This function will be called at the end of each match |