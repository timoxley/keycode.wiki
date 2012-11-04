# keydown/keyup vs. keypress

### `keydown` and `keyup` events
`event.keyCode` and `event.which` properties of keydown and keyup events correspond to keyboard codes.

### `keypress`:
`event.keyCode` and `event.which` properties of keydown and keyup events correspond to ASCII codes. This means non display characters will not be fired on `keypress`. For this reason, you should not use the `keycode` library with `keypress` events.

### Example: pressing the 'a' key

```js

document.addEventListener('keydown', function(e) {
  // e.keyCode is 65
  console.log("Key Down", keycode(e.keyCode)) // => 'a' keycode correctly identifies letter 
})

document.addEventListener('keypress', function(e) {
  // e.keyCode is 97 ???
  console.log("Key Press ", keycode(e.keyCode)) // => 'Numpad 1'. keycode has no idea what its doing, lol.
})

```
