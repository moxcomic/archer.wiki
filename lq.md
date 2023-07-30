## Import
`github.com/moxcomic/lq`

## AIResult
### Params
| Params Name | Params Type | Desc |
|     ----    |     ----    | ---- |
|     Type    |    uint32   |   -  |
|     Tile    |    string   |   -  |
|     Moqie   |     bool    |   -  |
| Combination |   []string  |   -  |
|    Score    |   float64   |   -  |

### Type
|  Type Name  | Type Value | Desc |
|    ----     |    ----    | ---- |
|   Discard   |      1     |   -  |
|     Chi     |      2     |   -  |
|     Pon     |      3     |   -  |
|    Ankan    |      4     |   -  |
|    Minkan   |      5     |   -  |
|    Kakan    |      6     |   -  |
|    Riichi   |      7     |   -  |
| Ron & Tsumo |      9     |   -  |
|  Ryuukyoku  |     10     |   -  |
|    Cancel   |    321     |   -  |

## NotifyAIResult
| Params Name | Params Type | Desc |
|     ----    |     ----    | ---- |
|    Result   | []*lq.AIResult |  -  |
|   Shanten   |     int     |   -  |
|     Rrrr    |     int     |   -  |
|     Mmmm    |     int     |   -  |