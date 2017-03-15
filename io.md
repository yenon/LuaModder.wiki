The io API can be used to create and receive KeyEvends. Keycodes can be found in the key->Keyboard and button->Mouse tables.

**`io.pressKey(keycode)`**

>Presses the key with the given keycode. Beware that it will NOT release said key again. (eg. `key.a`)

**`io.releaseKey(keycode)`**

>Releases the key with the given keycode

**`io.pressMouse(keycode[,x,y])`**

>Presses the specified mouse button (eg. `button.left`). You can specify the position if you want to.

**`io.releaseMouse(keycode[,x,y])`**

>Releases the specified mouse button again. You can specify the position if you want to.

**`io.moveAbsolute(x,y)`**

>Moves the cursor to the given position.

**`io.releaseMouse(x,y)`**

>Moves the cursor to the given position relative to the old mouse position.

**`scroll(amount[,vertical])`**

>Scrolls by given amount. If vertical is false, scrolls horizontally.

**`getMousePos()`**

>Does what it says, returns mouse coordinates in x,y form.

**`setMouseUpListener(button,function)`**
**`setMouseDownListener(button,function)`**
**`setKeyUpListener(key,function)`**
**`setKeyDownListener(key,function)`**

>Calls the given function whenether the specified key is pressed.