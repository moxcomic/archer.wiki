```golang
func onLogin()
func onRoomGameStart()
func onMatchGameStart()
func onNewRound()
func onConfirmNewRound()
func onPlayerLeaving(seat int)
func onExecute(result *lq.NotifyAIResult, risk []float64, r, m float64)
func onLN(values ...int)
func onGameEnd()
func onServerDisconnect()
func onWeChatMessage(value string)
func onDiscordMessage(value string)
```