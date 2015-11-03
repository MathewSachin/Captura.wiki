* `Fluent` renders the Ribbon interface
* `globalmousekeyhooks` Registers Mouse and Keyboard Hooks  
* `Screenshots` are taken through `Gdi32.dll` wrapped by `ManagedWin32`
* `Cursor` captured through `User32.dll`  
* Cursor is merged on Screenshot using `System.Drawing.Graphics`  
* `KeyStrokes` and `Clicks` are Drawn over the ScreenShot  
* ScreenShots are fed into `SharpAvi`
* Audio from `Microphone` or `Loopback` is provided by `NAudio`.  
* SharpAvi encodes the frames into an `Avi` Video using the provided Encoder 
* `Lame` encodes audio in `Mp3` Format