![UI](https://github.com/MathewSachin/Captura/blob/Resources/ScreenShots/UI.png)
> `[SETTING]` implies that the Setting is Saved and persists between instances.
> `[CAPTURE]` implies that the Setting is Available even when Capture is in Progress.

##BackStage - File Menu
-----------------------------------------------------------------------------------
####Dashboard
![Dashboard ScreenShot](https://github.com/MathewSachin/Captura/blob/Resources/ScreenShots/Dashboard.png)  
Manage Input and Output Providers
* Refresh [CAPTURE] - Refreshes the Encoders, Audio Devices and Open Windows.
* Video Source Window - The Window which is Captured.  
    * [Desktop] - Capture the entire Screen
    * [No Video] - Use for Audio Alone Captures. This Generates a `.wav` file.
* Audio Capture Devices - Specify the Audio Device for Capture. 
    * Use [No Sound] for Video Alone Capture.
    * Loopback Devices are marked by `(Loopback)`.
* Video Encoder - Select the Encoder used to encode the Video

####Recent
![Recent ScreenShot](https://github.com/MathewSachin/Captura/blob/Resources/ScreenShots/Recent.png)
* Output Folder - Open the Output Folder
* View the files Captured in the Current Session.

####Close - Exit the App

##Tabs
-----------------------------------------------------------------------------------
###Home
![Home ScreenShot](https://github.com/MathewSachin/Captura/blob/Resources/ScreenShots/Home.png)
* Minimise 
    * On Capture Start [SETTING] - App Minimizes to Taskbar on Capture Start. Useful if you don't want Captura to be recorded.
    * To SystemTray - App Minimizes to SystemTray instead of TaskBar
* Start Delay - Specify the time in milliseconds after which the Capture actually Starts.
* Capture Duration - Specify the time in seconds after which the Capture automatically Stops.
* Audio
    * Encode - Apply Lame Mp3 Encoding on the Captured Audio.
    * Stereo - Capture Stereo. Else Capture Mono.
    * Quality - Set the Ecoded Audio Quality.

##ScreenShot
![ScreenShot Tab](https://github.com/MathewSachin/Captura/blob/Resources/ScreenShots/ScreenShot.png)
* SaveTo: Clipboard or Disk - Specify where ScreenShots are Saved. The OutputPath TextBox above Status is the Disk Path.
* File Format - Specify the FileFormat in which the ScreenShot is saved. Use Png to preserve Transparency
* Use DWM - Uncheck to Prevent Use of DWM in Capturing Specific Windows. DWM Enables to Capture a Window Totally Alone with its Border and Shadows while retaining Transparency.
* Do Resize - Resize the Captured Window
    * Width: Resize to Width
    * Height: Resize to Height

##Video
![Video ScreenShot](https://github.com/MathewSachin/Captura/blob/Resources/ScreenShots/Video.png)
* Frame Rate - Set the number of Frames to be Captured per Second. The Number actually Captured is limited by the System Performance. Don't set this value too high.
* Quality - A value between 1 and 100 specifying the Video Quality. Optimally: 70.
* IncludeCursor [CAPTURE] [SETTING] - Specify whether to include the Mouse Cursor in the ScreenCast
* RegionSelector [CAPTURE] - Shows a Transparent Window which can be used to Capture an arbitrary region. Can be set from `Window` Tab
* BackgroundColor - The Background color in ScreenShots and Video during Specific Window Capture. Use `No Color` for Transparent Background.
* Capture Mouse Clicks - Capture Mouse Clicks as Circles in the Video
* Capture Keystrokes - Capture Keystrokes, shown of TopLeft corner of Screen