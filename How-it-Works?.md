* `Fluent` renders the Ribbon interface
* `globalmousekeyhooks` Registers Mouse and Keyboard Hooks  
* `Screenshots` are taken through `Gdi32.dll` wrapped by `ManagedWin32`
* `Cursor` captured through `User32.dll`  
* Cursor is merged on Screenshot using `System.Drawing.Graphics`  
* `KeyStrokes` and `Clicks` are Drawn over the ScreenShot  
* Audio from `Microphone` or `Loopback` is provided by `NAudio`.  
* Encoding
    * `SharpAvi` encodes the frames into an `Avi` Video using the provided Encoder
    * `GifWriter` writes the frames into a `Gif`
* `Lame` encodes audio in `Mp3` Format