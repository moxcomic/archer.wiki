Get the current game page object

## Import
`github.com/moxcomic/pages`

```golang
func Inst() *Page
func (self *Page) Get(index int) *Page
func (self *Page) Reload()
func (self *Page) Mouse() *Mouse
func (self *Page) MustScreenshot(toFile string)
```
