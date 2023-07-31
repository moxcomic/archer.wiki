## Archer Scripts
- [x] Support Golang
- [x] Support Javascript

## Attention
package name must be `main`

example `auto.go`:
```go
package main

func onLogin() {

}
```
example `auto.js`:
```js
// The js doesn't need to be imported, it can be used directly
// For example: const hand = gamestate.Inst().HandTile()
const main = {
  onLogin: () => {

  }
};
```