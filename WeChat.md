This library is used to send WeChat message.

## Import
`github.com/moxcomic/Archer/wechat`

```golang
func Inst() *WeChat
func (self *WeChat) SendMasterText(text string)
func (self *WeChat) SendMasterImages(img io.Reader)
```