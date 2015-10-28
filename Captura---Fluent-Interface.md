> `[SETTING]` implies that the Setting is Saved and persists between instances.
> `[CAPTURE]` implies that the Setting is Available even when Capture is in Progress.

##BackStage - File Menu
-----------------------------------------------------------------------------------
* Last - View the last Captured file. Enabled only when you have Captured something.
* About - Just a note about the Author
* Exit - Exit the App

##Tabs
-----------------------------------------------------------------------------------

###Home
* Minimise On Capture Start [SETTING]
* Refresh [CAPTURE] - Refreshes the Encoders, AudioDevices and Open Windows.
* Start Delay - Specify the time in milliseconds after which the Capture actually Starts.
* Capture Duration - Specify the time in seconds after which the Capture automatically Stops.
* RegionSelector [CAPTURE] - Shows a Transparent Window which can be used to Capture an arbitrary region. Can be set from `Window` Tab
* BackgroundColor - The Background color in ScreenShots and Video during Specific Window Capture. Use `No Color` for Transparent Background.

##ScreenShot
* SaveTo: Clipboard or Disk - Specify where ScreenShots are Saved. The OutputPath TextBox above Status is the Disk Path.

##Window
Specify the Window to Capture. [CAPTURE]  
[Desktop] - Capture the entire Screen
[No Video] - Use for Audio Alone Captures. This Generates a `.wav` file.

##Audio
* Devices - Specify the Audio Device for Capture. Use [No Sound] for Video Alone Capture. Loopback Devices are marked by `(Loopback)`.
* Encode - Apply Lame Mp3 Encoding on the Captured Audio.
* Stereo - Capture Stereo. Else Capture Mono.
* Slider (Audio Quality) - Set the Ecoded Audio Quality.

##Video
* Frame Rate - Set the number of Frames to be Captured per Second. The Number actually Captured is limited by the System Performance. Don't set this value too high.
* Quality - A value between 1 and 100 specifying the Video Quality. Optimally: 70.
* IncludeCursor [CAPTURE] [SETTING] - Specify whether to include the Mouse Cursor in the ScreenCast
* Encoder - Select the Encoder used to encode the Video